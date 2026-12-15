# Contributing to ENORYS

ENORYS is an experimental cognitive engine. Contributions that make its behaviour more reproducible, inspectable or easier to understand are welcome.

## Start here

- Read the [architecture](docs/ARCHITECTURE.md) and [roadmap](docs/ARCHITECTURE-ROADMAP.md).
- Discuss significant design changes in [GitHub Issues](https://github.com/Pivtorak-a/ENORYS/issues) first.
- Keep the .NET engine and independent JavaScript demonstrations clearly distinguished.

## Development

Install .NET 10 SDK and, for the JavaScript demos, Node.js 20+. From the repository root:

```sh
dotnet run --project tests/Enorys.Integration/Enorys.Integration.csproj -c Release -- test
npm ci
npm test
```

For behavioural changes, include a seeded reproduction and expected versus actual results. For performance changes, report the workload, seed, environment, measurement method and trade-offs. Avoid general performance or cognition claims based on a single experiment.

## Versioning

Every accepted main change advances the project version and changelog. Follow [VERSIONING.md](VERSIONING.md), including the versioned PR title and squash-merge convention.

## Pull requests

Keep changes focused. Add or update regression tests and relevant documentation. Preserve private observation boundaries and world-authoritative action validation. Clearly label experimental or optional behaviour and explain any changes to defaults.

By submitting a contribution you agree to license it under the project's [Apache 2.0 license](LICENSE).
