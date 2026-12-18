# Contributing

Thanks for wanting to help. Here is the short version.

1. **Open an issue first.** Describe the bug or idea so we can agree on the approach before you spend time on code.
2. **Keep pull requests small.** One change per PR is easier to review and faster to merge.
3. **Use conventional commits.** For example `fix: handle empty input` or `feat: add dark mode`. PR titles should follow the same style.
4. **Run the project's checks** (tests, lint, type checks) before you push. See [Development](#development) below.
5. **Be kind.** Everyone here follows the [Code of Conduct](CODE_OF_CONDUCT.md).

Found a security problem? Please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Development

Node and pnpm are pinned in `mise.toml`.

```sh
mise install                    # Node and pnpm
pnpm install --frozen-lockfile  # dependencies
pnpm watch                      # rebuild on change; press F5 in VS Code to launch the Extension Development Host
```

Before you push, run the same checks as CI:

```sh
mise run check     # pnpm typecheck, pnpm lint and pnpm test
mise run build     # production bundle with esbuild
pnpm run package   # build the .vsix with vsce
```

The parser (`src/parser.ts`) and shared types (`src/types.ts`) do not import `vscode`, so the detection logic can be unit-tested in plain Node with Vitest.

By contributing, you agree that your contribution is licensed under the same license as the repository (MIT).
