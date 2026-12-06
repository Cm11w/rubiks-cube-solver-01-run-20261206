# Rubik's Cube Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Cm11w/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Cm11w/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A two-phase Rubik's Cube solver for the make.fun bounty above. The search runs
six symmetry variants (three axes, each with and without NISS) over a
WebAssembly core: canonical phase-1 distance tables, corner and edge pattern
databases, and an exact phase-2 ball table guide a depth-first two-phase
search, and the ten cubes of a set share one deterministic node budget.

Run locally on the practice set:

    MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
