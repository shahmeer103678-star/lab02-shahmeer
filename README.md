# lab02-shahmeer
**Lab 02: Transactions, Blocks, and Integrity Validation**

**Name:** Shahmeer Sameer
**Roll No:** 132251130
**Semester:** 8
**Subject:** Introduction to Blockchain

---

## What this lab shows

In this lab, a simple (toy) blockchain is built in Python. Two accounts start with balances Alice = 100 and Bob = 10. Two transactions are submitted: Alice sends 60 to Bob, and then Bob sends 50 to Alice. Before a transaction is accepted, the program checks that the sender has enough balance. Both transactions pass, giving the final balances Alice = 90 and Bob = 20.

The accepted transactions are grouped into Block 1, which stores the hash of the genesis block in its `previous_hash` field. Each block's hash is calculated with SHA-256. In the tamper test, an amount in Block 1 is changed from 60 to 999 after the hash was saved. When the chain is validated again, the recalculated hash no longer matches, so the change is detected. In other words, a hash chain makes tampering visible, but a hash alone does not prove who approved a transaction (that needs a digital signature).

---

## Files

- `solution.py`: source code (checks transactions, builds the blocks, validates the chain, and runs the tamper test)
- `Screenshots`: terminal output of the commands

---

## Commands

```bash
python3 -m py_compile solution.py
python3 solution.py
python3 solution.py --tamper
```

- `python3 -m py_compile solution.py`: checks the syntax without running the program
- `python3 solution.py`: normal run
- `python3 solution.py --tamper`: changes an amount in Block 1 and validates again

---

## Output

**Normal run:** both transactions are accepted, the balances are printed as `{'Alice': 90, 'Bob': 20}`, the chain shows two blocks (height 0 and 1), and validation prints `(True, 'hash links correct')`, followed by `PASS: transaction admission and tamper evidence demonstrated.`

**Tamper run:** the same output as above, followed by `VALID AFTER TAMPER: (False, 'block 1 content changed')`.

---

## Viva Questions and Answers

**Q1. What is the difference between a submitted and a confirmed transaction?**
A submitted transaction is only a request. A confirmed transaction has passed validation and is included in an accepted block.

**Q2. Why do we keep `previous_hash`?**
It links each block to the one before it. If an old block is changed, its hash changes, so the next block's `previous_hash` no longer matches and the break is detected.

**Q3. Does a hash prove that the sender approved the transfer?**
No. A hash proves integrity only (the data was not changed). Authorization needs a digital signature.

**Q4. What happened in the tamper test?**
The amount was changed from 60 to 999 after the hash was saved. The recalculated hash did not match the saved one, so `validate()` returned `False, block 1 content changed`.

**Q5. What is SHA-256?**
A one-way hash function that produces a 256-bit fingerprint, shown as 64 hex characters.

**Q6. What is the genesis block?**
The first block in the chain. Its `previous_hash` is 64 zeros because no block comes before it.

**Q7. Why was the amount changed from 25 to 60?**
With 25, Bob would have only 35 and his 50-unit transfer would be rejected. With 60, Bob has 70, so both transactions are accepted.

**Q8. What does `assert` do?**
It stops the program with an `AssertionError` if a condition is false.

**Q9. What are the limitations of this code?**
It is a toy model. It has no digital signatures, no nonce checking, and no consensus.

**Q10. Why are `sort_keys=True` and `separators` used?**
They keep the JSON text identical for the same data (same key order, no extra spaces), so the same data always gives the same hash.

**Q11. Why is the `hash` field excluded before hashing?**
A hash cannot include itself. The hash is calculated from the block body first and then stored in the block.

**Q12. What if an attacker changes the amount and recalculates the block's hash?**
In this code, the last block would still pass its own check. Any later block would fail because its `previous_hash` would no longer match. Real blockchains also use consensus and many copies across nodes.

**Q13. What is a nonce?**
In real systems, a nonce prevents replay attacks (the same transaction being run twice). Here it is only data and is not checked.

**Q14. What is the difference between hashing and encryption?**
Encryption can be reversed with a key. A hash is one-way.

**Q15. Why is the genesis block skipped in the `previous_hash` check?**
Because it has no previous block.

**Q16. What is a Merkle tree?**
A tree of transaction hashes combined in pairs into one root hash. It lets you verify one transaction without checking the whole block. This lab hashes the whole block body instead.

**Q17. What is the avalanche effect?**
A tiny change in the input changes the hash completely. Tamper detection depends on this.
