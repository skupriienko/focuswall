# Architecture: `focuswall` (v1.0.2)

`focuswall` eliminates impulse context-switching and unguarded distraction leaks with a deterministic **`/etc/hosts` & DNS RPZ sinkhole policy generator**, a **context-switch cooldown gate**, and a **SHA-256 Markdown vault sync planner**. It runs strictly offline in zero-dependency Python (`>=3.10`, `dependencies = []`, MIT licensed) with CLI (`focuswall`) and Stdio MCP (`focuswall-mcp`, `protocolVersion: 2026-07-28`).

## System Pipeline (ASCII Architecture)

```text
+-----------------------------------------------------------------------+
|  Entrypoints: CLI (`focuswall`) | MCP (`focuswall-mcp`) | Python API  |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  Plane 1: Policy, Cooldown & Vault Engine (`src/focuswall/engine.py`) |
|    - `normalize_domains` / `generate_focus_policy`                    |
|      -> emits deterministic `/etc/hosts` (`0.0.0.0`) & DNS RPZ zones  |
|    - `evaluate_context_switch_cooldown`                               |
|      -> pure function gating switch epochs & remaining seconds        |
|    - `compute_note_hash` / `scan_vault_hashes` / `plan_vault_sync` /  |
|      `apply_vault_sync` -> SHA-256 dry-run & apply vault sync         |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|  Plane 2: Deterministic Output Layer (No Daemon / No Root Required)   |
|  - Pure JSON / policy text emitted for caller-controlled application  |
|  - Zero runtime dependencies (`dependencies = []`, MIT licensed)      |
+-----------------------------------------------------------------------+
```

## Module Layout & Real Symbols

| Module Path | Responsibility | Key Symbols / Contracts |
| :--- | :--- | :--- |
| `src/focuswall/engine.py` | Core policy, cooldown & vault API | `generate_focus_policy`, `normalize_domains`, `evaluate_context_switch_cooldown`, `compute_note_hash`, `scan_vault_hashes`, `plan_vault_sync`, `apply_vault_sync` |
| `src/focuswall/cli.py` | CLI entrypoint (`focuswall`) | 3 subcommands (`generate-policy`, `check-cooldown`, `sync-vaults`) |
| `src/focuswall/mcp_server.py` | Stdio MCP server (`focuswall-mcp`) | JSON-RPC 2.0 (`2026-07-28`) tool interface |
| `src/focuswall/py.typed` | PEP 561 typing marker | Full `mypy --strict` coverage (`python_version = "3.10"`) |

## Core Correctness Invariants

1. **Deterministic Domain Normalization:** `normalize_domains` strips whitespace/case inconsistencies and deduplicates domains before emitting `/etc/hosts` (`0.0.0.0`) or DNS RPZ entries.
2. **Pure Cooldown Gate:** `evaluate_context_switch_cooldown` is a pure function of `(last_switch_epoch_s, now_epoch_s, cooldown_seconds)`—no hidden background timers or mutable state.
3. **SHA-256 Content Integrity:** `compute_note_hash` produces exact 64-hex-char SHA-256 digests for Markdown note reconciliation.
4. **Dry-Run Before Apply:** `plan_vault_sync` computes explicit copy/update plans before `apply_vault_sync` mutates any target directory.
5. **Zero Runtime Dependencies:** `dependencies = []` in `pyproject.toml`, MIT licensed.
6. **No Privileged Daemon:** Generates policy artifacts without requiring root privileges or running a background OS service.

## End-to-End Execution Flow

1. **Generate Policy (`generate-policy`):** Normalize distraction domains and output `/etc/hosts` (`0.0.0.0`) and DNS RPZ sinkhole rules.
2. **Check Cooldown (`check-cooldown`):** Compare `now_epoch_s - last_switch_epoch_s` against `cooldown_seconds`, returning `allowed` and `remaining_seconds`.
3. **Plan Vault Sync (`sync-vaults`):** Hash Markdown files in source and destination vaults via `scan_vault_hashes`, emit diff plan (`plan_vault_sync`), and optionally apply (`apply_vault_sync`).
4. **Emit:** Return deterministic JSON or policy text over CLI or `focuswall-mcp`.

## Typing, Quality & Verification Gates

- **Type Checking:** `mypy --strict` (`python_version = "3.10"`, `warn_return_any = true`, `warn_unused_configs = true`).
- **Linting & Style:** `ruff` (`line-length = 100`, `target-version = "py310"`).
- **Testing Matrix:** `pytest -W error` + `hypothesis>=6.100.0`.
- **Compatibility:** POSIX Linux & macOS, Python 3.10–3.13. MIT licensed (`LICENSE`, `NOTICE`).

## Performance & Resource Profile

| Operation | Complexity | Memory Profile | Network Egress |
| :--- | :---: | :---: | :---: |
| `generate_focus_policy` | `O(d log d)` domains | Linear | None (0 bytes) |
| `evaluate_context_switch_cooldown` | `O(1)` pure math | Constant | None (0 bytes) |
| `scan_vault_hashes` | `O(b)` Markdown bytes | Linear in file count | None (0 bytes) |
| `plan_vault_sync` / `apply_vault_sync` | `O(f)` vault files | Linear | None (0 bytes) |

## AIAG-VDA FMEA (Failure Modes & Effects Analysis)

| # | Failure Mode | Effect | S | O | D | RPN | Mitigation |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Malformed domain entry in list | Invalid `/etc/hosts` or RPZ line | 6 | 3 | 2 | 36 | Strict normalization in `normalize_domains` |
| 2 | Clock regression (`now < last`) | Negative elapsed time | 5 | 3 | 2 | 30 | Explicit epoch delta clamping |
| 3 | Accidental overwrite in vault sync | Lost Markdown edits | 8 | 2 | 2 | 32 | Dry-run `plan_vault_sync` before `apply_vault_sync` |
| 4 | Hash mismatch on line endings | Unnecessary re-copy | 4 | 3 | 3 | 36 | Deterministic SHA-256 hashing of raw bytes |
| 5 | Treated as OS packet filter | Expectations mismatch | 5 | 2 | 2 | 20 | Documented in `When NOT to Use` |
| 6 | Non-UTF-8 note file | Decode exception | 4 | 3 | 2 | 24 | Clean UTF-8 / binary hash handling |
| 7 | Missing target vault directory | Unhandled path error | 5 | 3 | 2 | 30 | Explicit directory precondition check |

## Security & Operational Boundaries

- **Zero Egress:** Strictly local policy generation, cooldown math, and vault hashing.
- **No Root Required:** Outputs `/etc/hosts` and RPZ text cleanly for operator review before installation.
- **Non-Goals:** `focuswall` is not a kernel-level packet filter, not a browser extension, not a real-time cloud sync daemon (use Syncthing/Git), and provides no OAuth/SSO user management.

## Interactive Showcase & Packaging
- Live browser lab: `https://skupriienko.github.io/#ai-lab`
- Console scripts: `focuswall` and `focuswall-mcp`.
- Build backend: `setuptools>=75.0.0`, MIT licensed (`LICENSE`, `NOTICE`).

## 3-Subcommand Surface
- `generate-policy` — deterministic `/etc/hosts` (`0.0.0.0`) and DNS RPZ generator.
- `check-cooldown` — pure context-switch cooldown gate.
- `sync-vaults` — SHA-256 Markdown vault sync planner & optional applier.
- Zero external runtime dependencies (`dependencies = []`).

## Compatibility & Verification Matrix
- Python `3.10`, `3.11`, `3.12`, `3.13` (POSIX Linux & macOS).
- `pytest -W error`, `hypothesis>=6.100.0`, `ruff`, `mypy --strict`.
- Pure stdlib implementation (`dependencies = []`).
- License: MIT (`LICENSE`, `NOTICE`).
- MCP `protocolVersion: 2026-07-28`.

## Policy Output Formats
- **`hosts_block`:** Standard `0.0.0.0 <domain>` entries suitable for `/etc/hosts`.
- **DNS RPZ:** Standard Response Policy Zone directives compatible with ISC BIND.
- **Vault Sync Plan:** Deterministic JSON list of SHA-256 hash deltas before any file copy.
- **Cooldown Verdict:** `allowed` boolean and `remaining_seconds` integer.
