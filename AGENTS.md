# AGENTS.md

Instructions for AI coding agents working in this repository. Contribution
rules and the mandatory pre-commit checks are in
[.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).

## Commands

```sh
go build ./cmd/zlib                    # or make build
go test ./...                         # or make test
go test ./internal/guard -run '^TestOnlyExecuteExits$'   # one test
make check                            # every pre-commit check; must pass before each commit
make hooks                            # once per clone: enable .githooks
node scripts/check-docs.mjs           # the privacy check below, after editing any document
node scripts/sync-plugin-skills.mjs   # after editing a skill in .agents/skills
```

`make check` needs the `go` release named in `go.mod`, Node.js 22+, govulncheck
v1.9.0 and gitleaks 8.19 or later; its steps are in
[Pre-commit checks](.github/CONTRIBUTING.md#pre-commit-checks).

Some tests skip until a variable asks for them: `ZLIB_TUI_SMOKE=1` runs
`TestTUIWalkthrough` (the terminal walkthrough in
[docs/tui.md](docs/tui.md#verification), which needs a real terminal) and
`ZLIB_DEMO=1` the README demo recorder, `TestDemo`.

`.agents/skills` is the source of the skills; `plugins/zlib/skills` is the
committed copy of the three that ship with the plugin (`zlib`, `metadata`,
`kindle`).

## Architecture

`zlib` is one Go binary that talks to Z-Library's mobile EAPI.
`cmd/zlib/main.go` only calls `cli.Execute()`; the rest is under `internal/`:

| Package | Owns |
| --- | --- |
| `cli` | Every cobra command, the terminal UI, the MCP server (`zlib mcp`), the OPDS server and `zlib update`. `Execute` is the one place under `internal/` that exits the process |
| `zlib` | The Z-Library client: EAPI requests, session cookies, the domain allowlist and probes, downloads, Kindle SMTP delivery, the cover cache |
| `config` | The files under `~/.config/zlib/`: `session.json`, `config.json`, `kindle.json`, `weread.json`, each written through a temporary file and a rename |
| `ebookmeta` | Format detection from file contents, and reading and writing metadata per format (EPUB, FB2, DOCX, MOBI, PDF) |
| `metasource` | Looking a book up in public catalogues, ranking what they return, and planning which fields to write into a file |
| `weread` | The WeRead client: QR login and importing a file into the shelf |
| `guard` | Architecture tests over the other packages' source; no other code |

Releases cover Linux, macOS and Windows on amd64 and arm64, and CI runs the
tests on all three. Put an OS difference behind a parameter, as
`sanitizeFilenameFor(name, goos)` does, so every branch is tested on any OS.

How the packages fit together:

- **Credential boundary.** Only `internal/zlib` and `internal/config` can reach
  the Z-Library session. `ebookmeta`, `metasource` and `weread` import neither;
  `internal/cli` passes them what they need, such as a proxy, an
  `http.RoundTripper` or a key typed for that service. Every `http.Client` sets
  `CheckRedirect` or is exempted in the guard test with a reason;
  `zlib.checkRedirect` drops the `remix-userid`, `remix-userkey` and `Cookie`
  headers when a redirect leaves the allowed Z-Library origins. Text from a
  mirror is untrusted: every EAPI response passes `decodeEAPIJSON`, which
  strips control characters (`internal/zlib/text.go`). Tests use `httptest` or
  an in-memory `RoundTripper` with fake values, never a live mirror.
- **Exit path.** A command returns its error from `RunE`, and `Execute` maps it
  to an exit code (`internal/cli/exit.go`). The codes are part of the CLI
  contract (`docs/usage.md#exit-codes`); never renumber one.
- **Settings.** A setting stored in `.env` resolves from the process
  environment first, then `.env` in the working directory, then
  `~/.config/zlib/.env`. `Execute` loads both files after package `init`, so
  read the environment when a value is used, never in `init`. The settings
  pages change one key at a time in the global `.env` through
  `settingsStore.save` (`internal/cli/settings_store.go`); change `config.json`
  through `config.UpdateConfig`.
- **Terminal UI.** `shellModel` (`internal/cli/shell.go`) shows one page
  (`m.page`) and, when a page opens over a book list, keeps that list as
  `m.previous` to return to. `m.open(kind, page)` starts a new `generation`;
  a command started by a page is wrapped in `shellCmd`, so a result for a page
  the user left is dropped. The shell tells pages apart by that `kind` string.
  A direct command that opens a screen (`zlib kindle`, `zlib weread`,
  `zlib meta`, `zlib profile`, `zlib doctor`) runs the shell's page, so a
  screen has one implementation. Full-screen views come only from the helpers
  in `tui_layout.go`, which paint the theme background. The per-screen rules
  are in the `zlib-tui` skill (`.agents/skills/zlib-tui/SKILL.md`).
- **MCP server.** `zlib mcp` (`internal/cli/mcp.go`) exposes the commands'
  operations as tools over stdio. Each call reloads the session and shares one
  connection pool. Every flag can also come from `ZLIB_MCP_<FLAG>`, and
  `--allowed-dir` confines file access through `confineToDir` (`mcp_paths.go`).
  `TestRegistryFilesMatchTheServer` ties `packaging/mcp/server.json` and
  `packaging/mcpb/manifest.json` to the server, so update both when a tool
  changes.
- **Downloads.** `runDownload` (`internal/cli/download.go`) serves `download`,
  `search`, `history`, `favorites` and the feed commands. On a terminal
  without `--json` it shows a progress screen; otherwise progress goes to
  stderr. With `--json`, stdout carries only the result document. The file is
  written as `.zlib-*.part` next to its destination and renamed when complete.
  A saved book whose Kindle or WeRead delivery then fails returns a
  `deliveryError` (exit code 5).
- **Metadata.** `zlib meta --fetch`, the `/meta` page and the MCP metadata
  tools share one pipeline. `ebookmeta.ReadFile` detects the format and reads
  the file; `metasource.Extract` builds the search from the file name, then
  from what the file says; `metasource.Lookup` asks the enabled catalogues in
  parallel and keeps each catalogue's rows separate; `metasource.Plan` turns
  the chosen match into field changes, where only an empty field from a
  confirmed match is selected by default; `ebookmeta.WriteFile` rewrites the
  file through a temporary file and a rename.

## Repeat mistakes

When a check in `internal/guard` fails, its message names the fix: follow it
rather than adding an exemption. When you find a mistake that has happened
before, add a mechanism for it as described in
[Preventing repeat mistakes](.github/CONTRIBUTING.md#preventing-repeat-mistakes),
and show the check failing on the old mistake.

## Documentation privacy

These rules apply to every file in the repository and to issue, PR and commit
text. Treat anything committed as public forever: deleting it later does not
remove it from history, forks or tags.

### Layers

| Layer | What it catches | Where |
| --- | --- | --- |
| `node scripts/check-docs.mjs` | Local paths, the current OS username, emails, private IPs and credential values in every Markdown, skill, tape and example file (plus `docs/handoff.md` and `CLAUDE.md`); non-English text in `docs/` | `scripts/check.sh`, CI |
| gitleaks with `.gitleaks.toml` | Built-in secret rules, plus `remix_userkey` values and paths into a real home directory, in every file type | `scripts/check.sh` (staged), `gitleaks.yml` (pushes, PRs, weekly full history) |
| GitHub secret scanning and push protection | Provider tokens, server side | Repository settings |
| Review | Names in prose, screenshots, GIF and PNG content | You, before every commit |

Never weaken a check, add a broad allowlist or use `--no-verify` to get a file
through. Fix the file.

### Rules

- **English only in `docs/`.** Research notes included. The only Chinese
  documents are `README.zh.md`, the generated `site/zh/` and the `repo-readme`
  skill templates. Quoting non-English strings as test data needs an entry in
  `cjkAllowed` in `scripts/check-docs.mjs` with the reason.
- **No absolute local paths.** Never write a path from your machine: no drive
  letters (`<drive>:\...`), no `/Users/<name>` or `/home/<name>`, no Git Bash or
  WSL drive paths (`/d/...`, `/mnt/d/...`), no temp or config directories. Use a
  repository-relative path (`internal/zlib/eapi.go`), a link to the upstream
  project, or a placeholder such as `<temp-dir>`, `<jadx-dir>`,
  `<crush-checkout>` or `<claude-config-dir>`. Generic forms such as
  `~/.config/zlib/` and `C:\Users\<name>` are fine.
- **Reserved names in examples.** Domains from RFC 2606/6761 (`example.com`,
  `.example`, `.test`, `.invalid`), IPs from RFC 5737 (`192.0.2.0/24`,
  `198.51.100.0/24`, `203.0.113.0/24`) or `127.0.0.1`, and placeholder accounts
  (`you`, `user`, `test`). Kindle examples may use `reader@kindle.com`.
- **No personal or environment details.** No OS usernames, real names, personal
  email addresses, hostnames, internal IPs, machine-specific environment
  variable values or local tool setups.
- **No credentials.** Never record `remix_userid`/`remix_userkey` values,
  passwords, SMTP passwords, Cookie headers, session files, tokens, signed
  download URLs or constants extracted from third-party apps. Show the field
  name and a placeholder (`remix_userkey=<key>`). Test fixtures use obviously
  fake values (`FAKE-KEY`, `fixture`), never real ones.
- **Research docs carry technical content only.** No analysis dates, session
  narrative ("this round", "the user provided", "at the time"), branch history
  or tool chatter. Identify sources by version, revision or checksum, and keep
  statements about zlib true for the current code.
- **Measurements describe shape, not content.** When a doc records live
  responses, keep status codes, key names and counts; leave out account data,
  book titles, raw bodies and download links.

### When something leaks

1. **Credential** (session key, password, token): treat it as compromised.
   Ask the owner to revoke it (log out of Z-Library sessions, change the
   password) first; removing it from the repository comes second.
2. **Fix the current files** and run both checks.
3. **History** is rewritten only with the maintainer's explicit approval
   (`git filter-repo`, then a force push that also moves tags). For a
   non-credential finding the maintainer chooses not to rewrite, add its
   fingerprint to `.gitleaksignore` with a comment. Never ignore a credential.
