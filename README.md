# simaptic-pack-csharp-sharpsploit

SharpSploit C# modules (cobbr/SharpSploit)

This is an auto-generated Empire module pack. Its modules are generated from
Empire core; do not edit them by hand. See [CONTRIBUTING.md](CONTRIBUTING.md).

- The module list is in [`pack/README.md`](pack/README.md).
- The pack is installed through Empire's module marketplace and the plugin
  registry, not by cloning this repository. See [docs/INSTALLING.md](docs/INSTALLING.md).
- The modules are for authorized security testing, red-team engagements and
  research only. See [docs/SECURITY.md](docs/SECURITY.md).

Documentation: [docs/INSTALLING.md](docs/INSTALLING.md),
[docs/SECURITY.md](docs/SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md).

## Sources and licenses

Every C# library under `pack/module_source/csharp/<lib>/` is the tree of the
upstream commit pinned in [`UPSTREAM.yaml`](UPSTREAM.yaml) (the submodule
commit Empire-Compiler v3.0.0-beta.1 pins), minus the upstream binaries listed
as `excluded`. Empire compiles the modules against it with
`--source-root pack/module_source/csharp`. Where upstream ships a license, the
library directory carries it verbatim; where upstream has none, a `NOTICE`
records the author and upstream URL + commit.

<!-- sources:start -->
| Source | Upstream | Commit | License |
|---|---|---|---|
| `pack/module_source/csharp/SharpSploit` | [cobbr/SharpSploit](https://github.com/cobbr/SharpSploit) | [`4bf3d2a`](https://github.com/cobbr/SharpSploit/tree/4bf3d2aa44d73b674867a1d28cc90a3bd54f100f) | BSD-3-Clause |
<!-- sources:end -->
