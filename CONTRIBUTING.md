# Contributing to otel-swarm

We welcome small, reproducible contributions to this MIT-licensed library.

- Read the [README](README.md) and check [existing issues](https://github.com/himanshu748/otel-swarm/issues) and [PRs](https://github.com/himanshu748/otel-swarm/pulls) before starting work.
- Use a supported Node version (`^18.19 || >=20.6`); install from the checkout with `npm ci`, then run `npm test`.
- The existing tests use an in-memory span exporter. For examples, use synthetic agents and an isolated local fixture, not real provider keys, external telemetry backends or private traces.
- Keep changes narrowly scoped. Add tests for altered behavior, and describe the actual validation performed and its limitations. Preserve original project credits and disclose substantial AI assistance.
- For documentation or dashboard changes, include a representative synthetic example and describe the behavior a contributor should observe.

See [LICENSE](LICENSE) for terms.
