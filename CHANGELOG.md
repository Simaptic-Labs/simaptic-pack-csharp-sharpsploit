# Changelog

All notable changes to `simaptic-pack-csharp-sharpsploit` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [1.0.1]

### Fixed

- `ImpersonateProcess`, `ImpersonateUser` and `GetSystem` are now marked `needs_admin: true`, since they need local elevation; `PrivExchange` is now marked `opsec_safe: false`, since it coerces authentication.

## [1.0.0]

### Added

- Initial release: 33 `csharp-sharpsploit` modules, split from Empire core.
  Library source ships in the pack under `pack/module_source/csharp/`
  (SharpSploit), pinned to the commits Empire-Compiler
  v3.0.0-beta.1 uses, and is compiled against in CI.
