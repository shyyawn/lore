# Debug — Rust

Hub: `git-repo-setup` [debug.md](../git-repo-setup/debug.md). This file
is the Rust JSON. Cursor / VS Code / Zed consume it. Recommend
`vadimcn.vscode-lldb` (CodeLLDB). Honor
`llvm-vs-code-extensions.lldb-dap` if that is already the adapter.
Do not pin lldb in the app `.mise.toml`.

## Binary (`src/main.rs` or `src/bin/<name>.rs`)

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch",
      "type": "lldb",
      "request": "launch",
      "cargo": {
        "args": ["build", "--bin=<name>"],
        "filter": {
          "name": "<name>",
          "kind": "bin"
        }
      },
      "args": [],
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

`filter.name` = the binary target. Several binaries: one config per
`src/bin/<name>.rs` and `src/main.rs`. Workspace: `cwd` = the member
directory, or `cargo.args` includes `-p <member>`. dotenv:
`"envFile": "${workspaceFolder}/.env"`. One Launch per binary.

Zed: `type` `lldb` (built-in). Same `launch.json`. Do not add
`.zed/debug.json`.

## Tests

```json
{
  "name": "Debug tests: <name>",
  "type": "lldb",
  "request": "launch",
  "cargo": {
    "args": ["test", "--no-run", "--bin=<name>"],
    "filter": {
      "name": "<name>",
      "kind": "bin"
    }
  },
  "args": [],
  "cwd": "${workspaceFolder}"
}
```

Library crate: `"args": ["test", "--no-run", "--lib"]` and
`filter.kind` = `lib`. One config per package humans debug often.
Merge names; do not replace Launch.

## `extensions.json`

`vadimcn.vscode-lldb`, `rust-lang.rust-analyzer`, plus hub
[scan](../git-repo-setup/debug.md#scan-extensions).

```json
{
  "recommendations": [
    "rust-lang.rust-analyzer",
    "vadimcn.vscode-lldb",
    "tombi-toml.tombi",
    "nefrob.vscode-just"
  ]
}
```
