# lockstep-tactics

[![determinism](https://github.com/RizgarOzan/lockstep-tactics/actions/workflows/determinism.yml/badge.svg)](https://github.com/RizgarOzan/lockstep-tactics/actions/workflows/determinism.yml)
[![licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

A C++20 tactics game that stays bit-identical on MSVC x64, Apple clang arm64
and WebAssembly, checked on every push.
**[Play it in the browser](https://rizgarozan.github.io/lockstep-tactics/).**

<p align="center">
  <img src="docs/media/match.gif" width="720" alt="Seed 1: random Blue against the AI. Orange advances together, walks round the walls, focuses one blue unit at a time while its Archer shoots and steps back; the unit cards on the right show health and what each unit is doing, and Orange wins at tick 118; the state hash in the top right updates every tick">
</p>
<p align="center"><sub>Seed 1 at 2× speed, random Blue against the AI, rendered headless by <code>viewer --capture</code>.</sub></p>

Lockstep multiplayer and replays only work if every machine computes the same
state from the same inputs, and that breaks in quiet ways: floats, unordered
containers, `std::sort` on equal keys, `size_t` width, signed overflow. This
project removes each of them and checks the result with a state hash on
every tick. In the browser you can watch the AI, play Blue against it, or
play a friend in another browser over WebRTC, and save a replay any machine
can verify.

## Results

| Check | Result | Where |
|---|---|---|
| Same final hash on MSVC x64, Apple clang arm64, WebAssembly | 1,000 of 1,000 seeded matches, 600 ticks each | CI, [`determinism.yml`](.github/workflows/determinism.yml) |
| Bisector names the first differing tick and field | 100 of 100 injected desyncs | [`tests/test_replay.cpp`](tests/test_replay.cpp), [note 05](docs/notes/05-replays-and-the-bisector.md) |
| Integer-only AI against random orders | 998 wins, 2 losses, 0 draws in 1,000 matches | `build/arena 1000 600` |
| Cost of one tick | 64–89 ns before pathfinding, about 1.0 µs with A* (gcc) | `build/bench`, one laptop, [note 12](docs/notes/12-benchmark.md) |

## Quick start

Needs CMake 3.25+, Ninja and a C++20 compiler.

```bash
git clone https://github.com/RizgarOzan/lockstep-tactics && cd lockstep-tactics
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build && ctest --test-dir build
```

This builds the command-line tools used below (`build/replay`, `build/arena`, `build/probe`, `build/bench`) and runs the tests. The raylib viewer is opt-in, see [Build](docs/DETAILS.md#build).

Contents: [What makes it deterministic](docs/DETAILS.md#what-makes-it-deterministic) ·
[Why not …](docs/DETAILS.md#why-not-) · [How fast](docs/DETAILS.md#how-fast) ·
[How the check works](docs/DETAILS.md#how-the-check-works) · [Build](docs/DETAILS.md#build) ·
[Repository layout](docs/DETAILS.md#repository-layout) · [Limits](#limits) · [Contributing](docs/DETAILS.md#contributing)

## Limits

- Small on purpose: two players, one 16×16 map, three unit types, one
  objective. A fourth unit type is the next planned step.
- The AI is a handful of integer rules with no look-ahead and no retreat. It
  beats random orders, not a careful human.
- CI compares the final hash of 1,000 seeds on three targets and verifies one
  MSVC replay tick by tick in WebAssembly. Other compilers and platforms
  (gcc on Linux arm64, MSVC x86) are not in CI.
- The timings come from one laptop and are not run in CI; shared runners are
  not a stable clock.
- Online play signals through a public ntfy.sh topic and uses a public STUN
  server with no TURN fallback, so two browsers behind strict NATs may not
  connect.

Finished steps and what each one measured are in [`docs/notes`](docs/notes),
numbered in the order they were done.

## Licence

MIT, see [LICENSE](LICENSE).

## More

Architecture, design notes, full measurements and everything else: **[docs/DETAILS.md](docs/DETAILS.md)**.
