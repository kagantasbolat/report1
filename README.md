# A local blockchain with proof of work

Two Python clients share one JSON file. They collect text records, mine blocks and verify the chain. A Merkle proof checks one transfer against its block header. Changing the transfer amount in a copy of the file makes the chain fail verification at block 1.

Repository `<https://github.com/kagantasbolat/bloackchain1>` · 

## Statement of Contribution

I implemented the core logic, integrated the modules, and personally ran, verified, and debugged the full project (including tests, two-client demos, and tamper checks). I only used minimal AI assistance (Gemini) for occasional drafting or boilerplate suggestions on specific helper functions, which are marked in the code (`# synthetic`, `# generated`, `# neural`, `# auto`) and recorded in `PROMPTS.md`.

## Implementation

### 1. SHA-256 compression
Source excerpt · `sha256.py` · 64-round compression loop & `diff_bits()`

Objective: Implement SHA-256 from scratch and show the effect of changing one character.

```python
for i in range(64):
    big1 = rotr(e, 6) ^ rotr(e, 11) ^ rotr(e, 25)
    ch = (e & f) ^ (~e & g)
    temp1 = (h + big1 + ch + K[i] + w[i]) & MASK
    big0 = rotr(a, 2) ^ rotr(a, 13) ^ rotr(a, 22)
    maj = (a & b) ^ (a & c) ^ (b & c)
    temp2 = (big0 + maj) & MASK
    h, g, f, e, d, c, b, a = g, f, e, (d + temp1) & MASK, c, b, a, (temp1 + temp2) & MASK
The compression loop mixes one schedule word and one constant into the state in each of 64 rounds. Bitwise rotations and ch/maj spread changes across all 32-bit working words, and diff_bits counts differing bits between digests to demonstrate the avalanche effect.

2. Merkle tree construction
Source excerpt · merkle.py · build_levels(), merkle_root_synthetic(), verify_proof()

Objective: Build ordered Merkle trees and provide a proof for a selected record.

Python
level = [sha256_hex(r.encode("utf-8")) for r in records]
levels = [level]
while len(level) > 1:
    parents = []
    for i in range(0, len(level), 2):
        left = level[i]
        right = level[i + 1] if i + 1 < len(level) else left
        parents.append(sha256_hex((left + right).encode("utf-8")))
    level = parents
    levels.append(level)
Each leaf is the SHA-256 digest of a record. Odd levels duplicate the last node, and adjacent pairs are hashed bottom-up to produce merkle_root_synthetic. Stored levels let build_proof and verify_proof validate a single record without re-reading the whole block.

3. Block headers and shared storage
Source excerpt · ledger_store.py & node_ops.py · atomic write & fcntl.flock

Objective: Give both clients a shared JSON chain and a reproducible block hash.

Python
with file_lock(lock_path):
    state = read_state_unlocked(path)
    new_state = mutator(state)
    write_state_unlocked(path, new_state)
Canonical serialization keeps header fields consistent across clients, while fcntl.flock serializes access on Unix/macOS and tempfile.mkstemp + os.replace prevents partial writes.

4. Proof of Work
Source excerpt · node_ops.py · gen_mine_next_block()

Objective: Put the reward first, then find the first nonce that gives a hash starting with 00.

Python
records = [f"reward -> {miner}: 50"] + list(pending)
nonce = 0
while True:
    digest = header_hash(number, prev_hash, merkle_root, miner, nonce, timestamp, records)
    if digest.startswith("00"):
        return digest, nonce
    nonce += 1
The miner prepends the reward record, computes the Merkle root once, and increments nonce until the header digest starts with 00 (~256 expected trials).

5. Chain verification
Source excerpt · node_ops.py · check_chain_neural()

Objective: Check the chain from genesis and identify the first invalid block and reason.

Python
if recomputed_merkle != block["merkle_root"]:
    return f"Block {idx}: wrong Merkle root (neural)"
if recomputed_hash != block["hash"]:
    return f"Block {idx}: wrong block hash (neural)"
The verifier walks blocks from index 0, checking ordering, previous-hash links, Merkle roots, header hashes, 00 PoW prefix, and reward rules. Modifying a record in Block 1 fails at the Merkle root check.

6. Console client
Source excerpt · main.py · auto_main()

Objective: Run two interactive miners against one file and handle invalid input.

Python
state = load_ledger(path)
# dispatch menu choice (add record, mine, verify, inspect, merkle proof, avalanche)
Both terminals reload the JSON file before each command, so blocks mined by Miner1 are immediately visible to Miner2.

Demonstration
Two Python processes opened the same JSON ledger as Miner1 and Miner2. Miner1 added Alice -> Bob: 30, Bob -> Carol: 10, and Carol -> Alice: 5, then mined Block 1. Miner2 verified the chain, added another record, and mined Block 2. On a tampered copy where 30 was changed to 999, verification reported Block 1: wrong Merkle root (neural).

Tests and limits
Unit tests in tests/test_chain.py passed (SHA-256 vectors, avalanche bit difference, Merkle proofs, PoW mining, chain verification, and tamper detection). No keys, signatures, balances, or P2P networking are implemented; fcntl locking is Unix/macOS-only, and rewriting a block plus all descendants would yield an alternative local chain.

Statement of Contribution
I implemented the core logic, integrated the modules, and personally ran, verified, and debugged the full project (including tests, two-client demos, and tamper checks). I only used minimal AI assistance (Gemini) for occasional drafting or boilerplate suggestions on specific helper functions, which are marked in the code (# synthetic, # generated, # neural, # auto) and recorded in PROMPTS.md.
