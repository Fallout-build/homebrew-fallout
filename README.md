# homebrew-fallout

Homebrew tap for [**Fallout**](https://github.com/Fallout-build/Fallout) — code-first build automation for C#/.NET.

## Install

```sh
brew tap Fallout-build/fallout
brew install fallout
```

`brew tap Fallout-build/fallout` clones this repo (`Fallout-build/homebrew-fallout`); the `homebrew-` prefix is dropped in the tap name.

## Formulae

| Formula | What it is | Status |
| --- | --- | --- |
| `fallout` | The `fallout` CLI — the build-automation tool (a .NET global tool; needs the `dotnet` runtime). | Installable. Bumped automatically on each GA release. |
| `fallout-agent` | The CD deployment-agent daemon (RFC #113), installed as a `brew services` launchd daemon. | Planned — [#122](https://github.com/Fallout-build/Fallout/issues/122). |

## Platform support

**Apple silicon (arm64) only.** Intel (`x86_64`) macOS is intentionally out of scope for now; it can be added on demand. See [#122](https://github.com/Fallout-build/Fallout/issues/122) for the agent's OS matrix.

## Status

The `fallout` formula installs the GA `Fallout.GlobalTool` nupkg from nuget.org. The Fallout release workflow opens a PR here on every GA tag to bump `url` and `sha256` ([Fallout#496](https://github.com/Fallout-build/Fallout/issues/496)). CI runs `brew audit` and installs and tests every changed formula on macOS.

## License

[MIT](LICENSE) — same as the Fallout project.
