# neat-metric-collector

> Lightweight Python CLI utility (1b1242) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/niklas-richter-builds/neat-metric-collector.git
cd neat-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "cobalt, relay, quartz"
metric-collector --verbose
```

## Highlights

- Build `0.3.4` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 niklas-richter-builds.
