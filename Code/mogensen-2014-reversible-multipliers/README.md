# Mogensen (2014) Reversible Multipliers

Qiskit implementation of the garbage-free reversible constant-multiplier circuits described in:

> Torben Ægidius Mogensen (2014), *"Garbage-Free Reversible Multipliers for Arbitrary Constants"*, ACM Journal on Emerging Technologies in Computing Systems (JETC), Vol. 11, No. 2, Article 12.

## Contents

- `mogensen-2014-reversible-multipliers.ipynb` — notebook implementing:
  - Symbolic XOR-of-products synthesis and optimization (Sections 5–7, 8.6)
  - Bit-slice and full n-bit multiplier construction (Sections 3–4)
  - Exhaustive verification via `AerSimulator` (incl. the unused-state theorem of Section 10)
  - Initial-state specialization for `S = 0` (Section 9)
  - O(n)-gate ancilla construction (Section 11)

## Running

Dependencies: `qiskit`, `qiskit-aer`, `numpy`, `pylatexenc`.
