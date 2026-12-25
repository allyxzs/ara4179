# Senior Pet Care Guide · ARA 4179

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4179/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4179/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Senior Pet Care Guide logo">

**Interactive guide to senior pet care with educational guidance, myths vs facts and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive guide to senior pet care with educational guidance, myths vs facts and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Myths travel faster than facts: check any tip against your veterinarian or a trusted animal-health source before trying it.
- Aging changes deserve regular veterinary checkups: appetite, weight, mobility or behavior changes in a senior pet are reasons to book a visit, not to wait and see.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41790> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Guide topics** = `14.0`
- **Topics read** = `8.0`
- **Topics per week** = `2.0`
- **Weeks of reading** = `6.0`

Outputs:

- **Topics remaining**: `6.0`
- **Needed per week**: `1.0`
- **Projected topics read**: `14.0`
- **Read so far (%)**: `57.14`

```console
$ ./bin/ara4179 demo
Senior Pet Care Guide
{"agent": "ara4179", "name": "Senior Pet Care Guide", "inputs": [14.0, 8.0, 2.0, 6.0], "result": [6.0, 1.0, 14.0, 57.14]}
$ ./bin/ara4179 calculate 14.0 8.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4179","port":41790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. Aging changes deserve regular veterinary checkups: appetite, weight, mobility or behavior changes in a senior pet are reasons to book a visit, not to wait and see.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
