# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kakashihcm/makefun-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kakashihcm/makefun-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

My entry for the make.fun bounty "The strongest checkers engine in 4 KB of Python, 1 December 2026": https://make.fun/bounty/tiny-checkers-01-run-20261201

## What it is

A checkers (English draughts) engine in one Python file of at most 4,096
bytes, standard library only. It plays the house ladder through the env
at `MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play,
`POST /move {"game": n, "move": "c3d4"}` plays a move.

## How it works

- 36-bit bitboards (32 dark squares plus a guard bit per rank pair), so a
  diagonal step or jump is a constant shift and every capture is found
  with a few whole-board operations.
- Negamax with principal-variation search and iterative deepening under a
  fixed node budget (never a clock, so every trial replays byte for byte),
  a transposition table, killer moves and a history table, reverse
  futility pruning, late-move reductions, internal iterative reduction
  and futility pruning.
- Quiescence through every forced capture, so a leaf never has a capture
  to make.
- Tapered evaluation: material plus piece-square tables for men and kings,
  opening and endgame, updated incrementally as pieces move; draw-aware
  scoring near the 40-ply no-capture rule and the 400-ply cap.

## Node budgets and the trial clock

The search budget is a fixed node count picked by the opponent's rating:
4,000 nodes below 801, 20,000 below 1,151, 30,000 above. A fixed node
count (never a wall clock) keeps every trial replay byte for byte. The
top budget is sized so a whole 24-game practice trial stays well inside
the 360-second trial clock on one CPU: at 45,000 nodes a trial used
266 seconds of thinking, and 30,000 leaves a wider margin.

## The size rule

`main.py` is the whole engine: at most 4,096 bytes as committed, Python
3.13, standard library only. The source is packed with `makefun compress`
(LZMA); the unpacked source is kept beside the build for the transcript
gate. It reads no other file and calls no model.
