# Cynthia plugin template

A working daemon/cog example with owner-only `/sample_echo`.
**This repository is a template, not a loadable plugin.**

## Getting started

Create a separate repository from this template. Rename the project, package,
manifest, daemon, and command to unique names. Use Python 3.11 and install a
compatible published Cynthia release, then:

```bash
python -m pip install -e ".[dev]"
pre-commit install --install-hooks
python -m cynthia.plugin_conformance .
python -m pytest -m "not discord_live"
```

Publish a tested, immutable stable tag and add your actual repository to
Cynthia's `plugins.toml`. The environment owner must be non-root.

## FAQ

**Why won't Cynthia load this repository?** `serenagrace/cynthia-plugin` is
explicitly rejected; repositories created from it are distinct and valid.

**Where should functionality live?** Keep subsystem work in its owning daemon
and Discord adaptation in the cog. Mock external services, not Cynthia's APIs.

**Which host does CI test?** Set `CYNTHIA_RELEASE_TAG` to the published host
release used by your plugin. Keep configured commit/push hooks enabled.

[Plugin development](https://serenegrace.io/docs/cynthia/plugin-development/).
Licensed under [GPL-3.0-or-later](LICENSE).
