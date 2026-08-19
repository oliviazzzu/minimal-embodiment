# minimal-embodiment

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19903097.svg)](https://doi.org/10.5281/zenodo.19903097)

Reference implementation of the bridge service and microcontroller firmware
described in the paper:

> **A Minimal Self-Perceiving Embodiment for Large Language Models**
> Olivia Zhu, 2026.
> Preprint: <https://doi.org/10.5281/zenodo.19903097>

The system gives a large language model a small, real, persistent body: an
ESP32 that senses its surroundings (environment, light, motion, sound),
direct contact (touch pressure, skin temperature), and — optionally —
experimental smell classification over a gas sensor, with three output
channels (haptic, OLED face, piezo buzzer). Two of the output channels are coupled back to input
channels, so the model can hear itself speak and feel itself tap — the
"self-perception loops" described in the paper.

Each paper's repository state is pinned at its tag — `v1.0-paper` for
the v1 paper, `v2.0-paper` for v2. `git checkout <tag>` reproduces the
self-perception measurements against the system exactly as that paper
describes it. The `main` branch is the living project; new capabilities
accumulate there between papers.

## What is in this repository

```
src/http-bridge.ts          Single-file bridge service (no external
                            runtime dependencies). Implements the paper
                            endpoints, plus living-project extensions
                            (e.g. /melody) added on `main` after v1.0.
firmware/sensor_body/       Arduino sketch (~1.6k lines of C++) for the
                            ESP32. Reads sensors, drives haptic / OLED /
                            buzzer, reports self-perception echoes.
scripts/measure_loops.mjs   Reproduction script for the loop
                            characterization: fires N reps of each
                            haptic effect + audio tone + a baseline, in
                            randomized order, and writes raw + summary
                            tables.
scripts/serve.sh            Convenience wrapper: starts the bridge with
                            an auth token from the environment.
data/                       The 660-trial validation dataset (30 reps ×
                            22 conditions): raw JSONL plus the two
                            summary CSVs. Each paper's dataset lives at
                            its tag (v1.0-paper, v2.0-paper).
```

The bridge runs only on the Node.js standard library (no production
dependencies). TypeScript and Node type definitions are required at build
time only.

## Quick start

This section assumes you already have the hardware built and flashed. If
you are starting from scratch — no ESP32, no soldering experience, no
bridge running — see the step-by-step
[**Build Guide**](BUILD_GUIDE.md) instead.

```sh
# 1. Build the bridge.
npm install        # installs typescript + @types/node (devDependencies only)
npm run build      # tsc → dist/http-bridge.js

# 2. Start the bridge.
export US_BRIDGE_TOKEN="$(openssl rand -hex 24)"
npm run serve
# The bridge listens on http://localhost:3737 (override with PORT=…).
```

The bridge expects to be reached over HTTPS by an LLM client. In the original
deployment we used a [Cloudflare named tunnel][cf]; any reverse tunnel that
terminates at a public DNS name will work the same way. The bridge itself
only listens on a local port; expose it however you prefer.

[cf]: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/

## Microcontroller firmware

The Arduino sketch is at `firmware/sensor_body/sensor_body.ino`. Edit the
configuration block near the top of the file before flashing:

```c
const char* WIFI_SSID     = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* BRIDGE_TOKEN  = "YOUR_BRIDGE_TOKEN";   // matches US_BRIDGE_TOKEN
const char* BRIDGE_HOST   = "your-tunnel-host.example.com";
```

Bill of materials and wiring are in the paper's hardware section, and the header comment
of the sketch repeats both for convenience. Required Arduino libraries are
listed in the same comment.

## Reproducing the loop characterization

The current validation run is checked into `data/`, measured with the
current firmware and measurement design. The dataset each paper reports
is preserved at that paper's tag (`v1.0-paper`, `v2.0-paper`) — check
the matching tag out if you want to reproduce a paper's numbers
exactly.

- `data/loops_raw.jsonl` — 660 trial records (30 reps × 22 conditions)
- `data/loops_haptic.csv` — per-effect summaries (snr / felt_rate
  schema; see Phase 7 of the build guide)
- `data/loops_audio.csv` — per-tone echo/ambient summaries

To reproduce on your own hardware:

```sh
export US_BRIDGE_TOKEN="…"                  # same token the bridge is using
export US_BRIDGE_HOST="https://your-host"   # public HTTPS endpoint
node scripts/measure_loops.mjs
# Overwrites: data/loops_raw.jsonl
#             data/loops_haptic.csv
#             data/loops_audio.csv
```

The script runs 30 reps × 22 conditions (11 haptic + 10 audio + 1 baseline),
randomized and interleaved, ~46 minutes total. Override the output directory
with `US_OUTPUT_DIR=…` if you want to keep both runs side by side.

## Citation

If you use this code in academic work, please cite the paper:

> Zhu, O. (2026). *A Minimal Self-Perceiving Embodiment for Large Language
> Models.* Zenodo. <https://doi.org/10.5281/zenodo.19903097>

```bibtex
@misc{zhu2026minimal,
  author    = {Zhu, Olivia},
  title     = {A Minimal Self-Perceiving Embodiment for Large Language Models},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.19903097},
  url       = {https://doi.org/10.5281/zenodo.19903097}
}
```

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

This project has no official token, coin, NFT, or financial product. I have
not created, authorized, endorsed, or claimed any token related to this
project.
