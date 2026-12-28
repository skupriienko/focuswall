# Competitive Research: `focuswall`

## Executive Summary

Distraction blocking and local Markdown vault syncing are dominated by **network-wide DNS sinkhole daemons** (**Pi-hole**, **AdGuard Home**, **ISC BIND RPZ**), **privileged OS app-lockers** (**SelfControl**, **Cold Turkey**), and **continuous file-sync daemons** (**Syncthing**, **Git / Obsidian Git**, **rclone**). `focuswall` occupies the **zero-daemon, zero-dependency, pure-function CLI + Stdio MCP** layer: emitting deterministic `/etc/hosts` and DNS RPZ policies, evaluating context-switch cooldowns, and planning SHA-256 Markdown vault syncs without root daemons, browser extensions, or cloud accounts.

## Key Research Findings (Cited)

1. **Pi-hole & AdGuard Home are the leading open-source DNS sinkholes.** Both run persistent network services returning `0.0.0.0` (or equivalent) for blocked domains across LAN clients ([pi-hole/pi-hole](https://github.com/pi-hole/pi-hole), [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)).
2. **DNS Response Policy Zones (RPZ) & RFC 9103 standardize DNS firewall policy transport.** ISC BIND RPZ rewrites malicious/distracting lookups inside recursive resolvers, while **RFC 9103** (*DNS Zone Transfer over TLS*, Aug 2021) secures AXFR/IXFR policy transfers over port 853 ([ietf.org RFC 9103](https://datatracker.ietf.org/doc/html/rfc9103), [isc.org](https://www.isc.org/)).
3. **SelfControl & Cold Turkey enforce single-device focus blocks.** SelfControl (open-source, macOS) modifies `/etc/hosts`/packet filters for a timed duration; Cold Turkey (freemium, Windows/macOS) locks apps and websites via privileged client daemons ([SelfControlApp/selfcontrol](https://github.com/SelfControlApp/selfcontrol)).
4. **Syncthing, Git (`Obsidian Git`), and `rclone` dominate open-source Markdown vault sync.** Syncthing provides decentralized P2P continuous sync; Git provides full version history and SHA-based integrity; `rclone` syncs encrypted backups to S3/WebDAV/cloud storage ([syncthing/syncthing](https://github.com/syncthing/syncthing), [rclone/rclone](https://github.com/rclone/rclone)).
5. **Tools like `ioc2rpz` show the value of stateless RPZ policy generation.** Generating reproducible `/etc/hosts` and RPZ text offline separates *policy authoring* from *privileged resolver deployment* ([Homas/ioc2rpz](https://github.com/Homas/ioc2rpz)).
6. **Zero-dependency Python + Stdio MCP makes focus hygiene scriptable for AI agents.** Exposing `generate_focus_policy`, `evaluate_context_switch_cooldown`, and `plan_vault_sync` over `focuswall-mcp` lets coding agents enforce cooldowns and plan note syncs safely.

## Competitor Profiles

### 1. Pi-hole & AdGuard Home
- **Architecture:** Persistent Linux/container DNS sinkhole servers with web dashboards and blocklist subscriptions.
- **Strengths:** Network-wide blocking across phones, laptops, and IoT; encrypted DNS (DoH/DoT in AdGuard Home).
- **Limitations:** Requires running an always-on DNS server; no context-switch cooldown gate or SHA-256 Markdown vault sync planner.

### 2. SelfControl & Cold Turkey
- **Architecture:** Desktop focus-locking apps modifying `/etc/hosts` or OS network/app filters with timers.
- **Strengths:** Strong friction against bypassing blocks during deep-work sessions.
- **Limitations:** Privileged OS installation; Cold Turkey is closed-source/freemium; no RPZ zone generation or Markdown vault sync planning.

### 3. Syncthing & `rclone`
- **Architecture:** Background P2P daemon (`Syncthing`) and cloud-storage CLI (`rclone`).
- **Strengths:** Continuous real-time multi-device sync (`Syncthing`) or encrypted S3/WebDAV sync (`rclone`).
- **Limitations:** Focused strictly on file transfer—no `/etc/hosts` / DNS RPZ policy generation or context-switch cooldown gating.

### 4. Git / Obsidian Git
- **Architecture:** Distributed version-control system and community auto-commit plugin.
- **Strengths:** Complete commit history, branching, and private GitHub backups.
- **Limitations:** Requires repo initialization and conflict resolution; not a pure policy/cooldown utility.

## Competitive Comparison Matrix

| Dimension | `focuswall` | Pi-hole / AdGuard Home | SelfControl / Cold Turkey | Syncthing / `rclone` | Git / Obsidian Git |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`/etc/hosts` & DNS RPZ Generator** | **Built-in** | Live DNS server | `/etc/hosts` edit | No | No |
| **Context-Switch Cooldown Gate** | **Pure function** | No | Timer lock | No | No |
| **SHA-256 Vault Sync Planner** | **Dry-run + apply** | No | No | **Live sync** | **Full VCS** |
| **Live Network DNS Blocking** | No (emits text) | **Yes (LAN)** | **Yes (host)** | No | No |
| **Continuous Multi-Device Sync** | No (local plan) | No | No | **Yes** | **Yes** |
| **Requires Root / Daemon** | **No** | Yes (server) | Yes (OS app) | Daemon (`Syncthing`) | No |
| **Stdio MCP Server** | **Built-in** | No | No | No | No |
| **Runtime Dependencies** | `dependencies = []` | Server stack | Desktop app | Go binary | Git |
| **License** | MIT | GPL/EUPL | GPL / Closed | MPL/MIT | GPL-2.0 |

## When Competitors Are Strictly Superior

- **Choose Pi-hole or AdGuard Home** for live network-wide DNS sinkholing, web dashboards, and DoH/DoT filtering across every device on your LAN.
- **Choose SelfControl (macOS) or Cold Turkey** when you need an unbreakable, privileged OS timer blocking apps and sites directly on your machine.
- **Choose Syncthing or `rclone`** for continuous, encrypted multi-device or cloud-bucket synchronization of large Markdown vaults.
- **Choose Git / Obsidian Git** when you want full commit history, diffs, and branching for your notes.

## Verified Primary Sources

1. `pi-hole/pi-hole`: https://github.com/pi-hole/pi-hole
2. `AdguardTeam/AdGuardHome`: https://github.com/AdguardTeam/AdGuardHome
3. `SelfControlApp/selfcontrol`: https://github.com/SelfControlApp/selfcontrol
4. `syncthing/syncthing`: https://github.com/syncthing/syncthing
5. `rclone/rclone`: https://github.com/rclone/rclone
6. `Homas/ioc2rpz` (RPZ generator): https://github.com/Homas/ioc2rpz
7. IETF RFC 9103 — DNS Zone Transfer over TLS (XoT): https://datatracker.ietf.org/doc/html/rfc9103
8. ISC BIND (RPZ documentation): https://www.isc.org/
9. `modelcontextprotocol/python-sdk` (MCP transport reference): https://github.com/modelcontextprotocol/python-sdk

## Evaluation & Adoption Rubric

| Criterion | Question to Ask Before Adopting `focuswall` | Target Answer |
| :--- | :--- | :--- |
| **Zero-Daemon Policy Gen** | Do you want pure `/etc/hosts` & RPZ text without running a server? | Yes — `generate_focus_policy` |
| **Pure Cooldown Gate** | Do you need deterministic context-switch cooldown math? | Yes — `evaluate_context_switch_cooldown` |
| **Dry-Run Vault Sync** | Do you want SHA-256 sync plans before copying files? | Yes — `plan_vault_sync` |
| **Live LAN DNS / App Lock** | Do you need always-on packet/DNS interception? | No — use Pi-hole / AdGuard / SelfControl |

## Recommended Integration Workflow
1. Generate deterministic `/etc/hosts` and RPZ policy text using `focuswall generate-policy`.
2. Load generated RPZ zones into ISC BIND, Pi-hole, or AdGuard Home for live enforcement.
3. Call `focuswall check-cooldown` in agent hooks or shell wrappers to curb impulse context-switching.
4. Preview local vault updates with `focuswall sync-vaults` (dry-run) before applying or syncing via Syncthing/Git.

## Summary of Differentiators
1. **3-in-1 local focus toolkit:** `/etc/hosts` + DNS RPZ generator, cooldown gate, SHA-256 Markdown vault sync planner.
2. **Zero root, zero daemon:** Emits clean auditable policy files and dry-run plans.
3. **Pure deterministic math:** Cooldown gate and SHA-256 hashing are side-effect-free and repeatable.
4. **Zero runtime dependencies:** `dependencies = []`, Python 3.10–3.13, MIT licensed.
5. **Dual CLI + MCP:** `focuswall` and `focuswall-mcp` (`2026-07-28`).
6. **Strict QA:** `mypy --strict`, `ruff`, `pytest -W error`, `hypothesis>=6.100.0`.

## Quick Selection Guide
- **Pure `/etc/hosts`/RPZ gen + cooldown gate + SHA-256 vault planner (CLI/MCP)** -> `focuswall`
- **Live LAN DNS sinkhole** -> Pi-hole / AdGuard Home
- **Unbreakable desktop timer lock** -> SelfControl / Cold Turkey
- **Continuous multi-device vault sync** -> Syncthing / `rclone` / Git

## Open Questions for Ongoing Evaluation
1. Supporting additional DNS filter output formats (AdGuard Home / Unbound `local-zone`).
2. Adding configurable conflict-resolution strategies in `plan_vault_sync` when both vaults diverge.
3. Documenting RFC 9103 XoT deployment pairings with generated RPZ zone files.
4. Keeping zero runtime dependencies across future Python releases.
5. Adding optional frontmatter-aware diff summaries for Markdown vault sync plans.

## Adoption Checklist
- [ ] Run `focuswall generate-policy` on your distraction domain list and inspect output.
- [ ] Test `focuswall check-cooldown` with representative epoch timestamps.
- [ ] Run `focuswall sync-vaults` in dry-run mode before applying copies.
- [ ] Register `focuswall-mcp` in local zero-egress agent configs.
- [ ] Keep `pytest -W error`, `hypothesis`, `ruff`, and `mypy --strict` green.

## Key Operational Takeaways
- Separating deterministic policy generation (`focuswall`) from privileged DNS enforcement (Pi-hole, AdGuard Home, BIND RPZ) improves auditability and safety.
- Pure cooldown gating and SHA-256 dry-run sync plans prevent impulse switches and accidental note overwrites.
- Zero external runtime dependencies keep local adoption fast and reproducible.

## Standards & Ecosystem Alignment
- **DNS RPZ & RFC 9103:** Interoperates with ISC BIND and encrypted zone-transfer pipelines.
- **SHA-256 Content Hashing:** Exact 64-hex-char digests matching standard integrity verification.
- **MCP `2026-07-28`:** Native Stdio JSON-RPC 2.0 server.
- **MIT Licensed:** Permissive open-source adoption.

## Release & Maintenance Checklist
- Verify `normalize_domains` rejects malformed or empty domain strings.
- Confirm `evaluate_context_switch_cooldown` handles clock skew deterministically.
- Always preview `plan_vault_sync` before running `apply_vault_sync`.
- Preserve MIT license and `NOTICE` in downstream packages.
- Maintain zero external Python runtime dependencies (`dependencies = []`).
- Pair with Pi-hole / AdGuard Home / SelfControl for live enforcement.
- Pair with Syncthing / `rclone` / Git for continuous multi-device sync.
