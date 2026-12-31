# Digital Logic: GCD/LCM Unit and Recursive Priority Encoder

Gate- and block-level digital designs in Logisim: a 4-bit GCD/LCM unit built twice, as a fully combinational circuit and as a clocked circuit that reuses its hardware, and a 16-bit priority encoder built recursively.

Course work (Digital Systems), Electrical Engineering, Tel Aviv University.

## Goal

Turn an algorithm into hardware, and compare two ways to build it: unrolled combinational logic and an iterative synchronous design with registers and a `done` signal.

## Tools

- Logisim 2.7.1
- Schematic-level design (no HDL)

## 1. GCD/LCM unit (4-bit inputs, 8-bit LCM output)

Uses the binary GCD algorithm, which relies on subtraction and shifts instead of repeated division. The LCM is then `x * y / gcd(x, y)`.

One `reduction` block performs a single step of the algorithm. The two versions use it differently:

| | Combinational (`lcm.circ`) | Synchronous (`lcmsync.circ`) |
|---|---|---|
| `reduction` blocks | 16, chained | 1, reused every clock cycle |
| State | None | Registers for x, y, the shift count and `done` |
| Result | Same evaluation, no clock | Up to 6 clock cycles, then `done` goes high |

This is a classic area versus latency trade-off.

## 2. Priority encoder (`recursion.circ`)

Finds the index of the highest active input bit, plus a `valid` flag. Each size is built from two encoders of half the size and a multiplexer: 2 -> 4 -> 8 -> 16 inputs.

## Verification

| Design | Inputs checked | Errors |
|---|---|---|
| Combinational GCD and LCM | All 256 input pairs | 0 |
| Synchronous LCM | All 256 input pairs | 0 |
| Synchronous LCM, consecutive calculations without reset | 500 random pairs | 0 |
| 16-bit priority encoder | All 65,536 inputs | 0 |

The checks were run with an AI-assisted test script that drives the Logisim simulation engine and compares every output with the expected value.

## My role

Individual work: I designed and built all the circuits listed here.
