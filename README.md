# AIUsage for Windows

**Your Codex, Claude Code and Devin usage, entirely local.** AIUsage 1.6.7 reads existing usage logs on your local disk and shows tokens, estimated API-equivalent costs by model, and historical limits recorded by Codex. Claude Code and Devin usage are optional (Settings) and come only from the data those tools already keep on this PC. Native C# / WPF / .NET 10, with **English and Spanish**, dark/light themes and a system tray icon.

**No account access. No credential reader. No network client.** The optional online integration from 1.0.0 and earlier was removed, not merely disabled. There is no switch, token, app-server integration or undocumented endpoint that can re-enable it. The app does not launch Codex, another AI, a browser or an external editor.

AIUsage is an **independent Windows port of [OpenUsage](https://github.com/robinebers/openusage)** under MIT, not an OpenAI, Anthropic, Cognition or official OpenUsage product. Our versions and roadmap are independent; selected upstream improvements may be ported after review. See [provenance](docs/UPSTREAM.md), [versioning](docs/VERSIONING.md), [local-only design](docs/LOCAL-ONLY.md) and [privacy](docs/PRIVACY.md). No affiliation, provider approval, legal certification or account-enforcement guarantee is implied.

[Download for Windows](https://github.com/wandoth1/AIUsage/releases/latest) · [Builds and tests](https://github.com/wandoth1/AIUsage/actions/workflows/windows.yml) · [Security](SECURITY.md)

## What's new in 1.6.7

- **Claude Opus 5.6 and Claude Sonnet 5.6 prices** from Anthropic's pricing page (checked 2026-12-22): Opus 5.6 $4 input, $0.20 cache read, $20 output; Sonnet 5.6 $2, $0.10, $10 per million tokens. Same rates as Opus 5.5 and Sonnet 5.5; fast mode on Opus 5.6 costs 2x.

## New in 1.6.6

- **GPT-6.3 Astra price** from OpenAI's model page (checked 2026-12-12): $8 input, $0.40 cached input, $40 output per million tokens; 2x input/cache and 1.5x output above 272,000 prompt tokens; fast (formerly priority) 2x.

## New in 1.6.5

- **GPT-6.2 Sol and GPT-6.2 Astra prices** from OpenAI's model pages (checked 2026-11-17): Sol $2 input, $0.10 cached input, $10 output; Astra $8, $0.40, $40 per million tokens. Above 272,000 prompt tokens input and cache cost 2x and output 1.5x; fast mode costs 2x.

## New in 1.6.4

- **Fixed: some Codex subagent usage was not counted.** When Codex starts a subagent, AIUsage waits for the subagent's own first task so it does not count history copied from the parent. It compared that task's start (whole seconds) with the time the subagent's header was *written*, which can be up to a second later than its creation; when the task started in that second, the whole subagent was taken for copied history and its usage was dropped. AIUsage now uses the creation time recorded in the header. On a real 32-day history this restored about 15 million tokens in 5 of 252 subagents, mostly `gpt-6.1-sol`. The Codex cache is rebuilt once on first start.

## New in 1.6.3

- **Claude Fable 5.2 and Claude Mythos 5.2 prices** from Anthropic's price list (checked 2026-11-09): $8 input, $10 (5-minute) and $16 (1-hour) cache writes, $0.20 cache reads and $40 output per million tokens, and 2x in fast mode. The other Claude prices were re-checked and are unchanged.

## New in 1.6.2

- **gpt-6.1-terra price.** The new Codex model is priced from OpenAI's model page (checked 2026-10-26): $1 input, $0.05 cached input and $5 output per million tokens, 2x input/cache and 1.5x output above 272,000 prompt tokens, and 2x in fast mode.

## New in 1.6.1

- **Every model Devin offers now has a price.** Devin writes model ids its own way (`gpt-6-1-sol-high`, `claude-opus-5-5-high-fast`, `glm-5-2-max-1m`). AIUsage now maps them to the catalog name (`gpt-6.1-sol`, so the same model used from Codex and from Devin is one row), the effort and the service tier: **priority** (OpenAI) and **fast** (Claude) variants cost twice the standard rate.
- **25 more models** from Devin's published per-token table: SWE-1.6, SWE-1.7, SWE-1.7 Lightning, Gemini 3.x, GLM-5.2/5.3, Kimi K2/K3, DeepSeek V4, Grok 4.x and others, at their regular (non-promotional) rate.

## New in 1.6.0

- **Devin usage (optional, off by default).** Turn it on in **Settings → Devin → Include Devin usage**. AIUsage reads the token counters of the Devin CLI and Devin Desktop agent from Devin's local session database, opened read-only, and adds a **Devin** button to the source selector. Every model Devin used is included: SWE-2, GPT and Claude, with cost by effort. See [Devin](#devin-optional).
- **SWE-2 list price** ($3 input, $0.30 cache read, $15 output per million tokens) from Devin's model documentation.

## New in 1.5.3

- **Claude Haiku 5.5 prices.** Anthropic prices Haiku 5.5 by prompt length: requests with more than 100,000 prompt tokens cost 5x in every category. AIUsage applies that per request.
- **Claude Sonnet 5.5 cache reads** updated to the current $0.10 per million tokens. Claude prices re-checked on 2026-10-08.

## New in 1.5.2

- **Application icon.** `AIUsage.exe` now has its own icon (three rising bars, the same motif as the tray icon) instead of the default Windows one. Original artwork generated by `scripts/make-icon.py`; no third-party logos.

## New in 1.5.1

- **Readable tooltips in the dark theme.** Tooltips (such as the cost by effort) now use the app's theme colours instead of a light system background with light text.

## New in 1.5.0

- **Cost by reasoning effort.** Hover over a model in the "By model" card to see its usage and estimated cost per effort level (for example `max`, `xhigh`, `high`, `medium`, `low`), for Codex and Claude Code. The effort comes from the logs both tools already keep: Codex records it with each turn's settings and recent Claude Code versions record it with each response. Older records show "not recorded". Effort changes how many tokens a request uses, not the price per token. No new data is read and nothing leaves your PC.

## New in 1.4.1

- **Clearer Claude plan limits card.** When no limits have arrived yet, the card lists the three steps to enable them, and it states that they are updated only while you use Claude Code in a terminal: the Claude desktop app does not run the status line.

## New in 1.4.0

- **Claude plan limits through Claude Code's documented status line (optional).** Make AIUsage Claude Code's status line and the 5-hour and weekly limits of your Pro/Max plan (or a gateway spend limit) appear in AIUsage, with reset times. Claude Code itself passes them to AIUsage on this PC through its documented status line feature: no credentials, no sign-in, no requests to Anthropic. See [Claude plan limits](#claude-plan-limits-optional).
- **Clearer limits.** Codex limits and Claude plan limits are now separate cards.

## New in 1.3.0

- **Claude Code usage (optional, off by default).** Turn it on in **Settings → Claude Code → Include Claude Code usage**. AIUsage then reads the token counters from the transcripts Claude Code already keeps on this PC, including subagents.
- **All / Codex / Claude Code selector** on the dashboard. The tray total covers both sources.
- **Official Claude API prices** for every current Claude model, including 5-minute and 1-hour cache writes, cache reads, fast mode and US-only inference.
- **No Claude credentials, ever.** See [Claude Code](#claude-code-optional).

Release notes: [docs/RELEASE-NOTES.md](docs/RELEASE-NOTES.md). Previous: 1.2.0 added automatic Codex folder detection.

## Download and upgrade

| Package | Platform |
|---|---|
| `AIUsage-1.6.7-win-x64.zip` | Windows on Intel / AMD |
| `AIUsage-1.6.7-win-arm64.zip` | Windows on ARM |

**Exit the older version from its tray menu first.** Extract **every file** into a new resident folder on a local disk, then run **AIUsage.exe**. Keep the DLLs, native dependencies and `es` subfolder beside the executable: 1.6.7 uses an inspectable self-contained folder, not a single-file bundle. .NET is included; no installer, administrator permissions, Python or Node installation is required.

Closing a window only hides it. Starting 1.6.7 while a legacy instance holds the former mutex shows a warning and exits with code 2; it does not bring the older app forward or terminate it. Supported settings are preserved. The obsolete OnlineQuota setting cannot restore deleted functionality. If the migration cannot be written, the selected folder remains in use with a warning. **Unreadable/corrupt settings pause scanning until you explicitly enter and save a local folder.** Never delete `.codex` to upgrade. Retire old executables and update shortcuts to avoid accidentally running an online-capable historical version.

**Unsigned binaries:** Windows may warn about an unknown publisher. Do not disable antivirus or SmartScreen. Check the repository and the ZIP's SHA-256 against `SHA256SUMS.txt`, or build from source. `PAYLOAD-SHA256.json` additionally lists files inside each extracted package. These hashes verify integrity, not publisher identity.

```powershell
Get-FileHash .\AIUsage-1.6.7-win-x64.zip -Algorithm SHA256
```

Target: 64-bit Windows 10/11 on a version supported by .NET 10. CI executes the published x64 Windows app. ARM64 is cross-compiled and its application metadata inspected, not executed on ARM hardware. No services or startup registration are installed.

## Local operation

The app opens selected JSONL rollouts (and, when enabled, Claude Code transcripts) with **read-only access**, interprets accounting/session metadata and discards conversation messages. It does not open authentication, browser cookies or credential stores. It does not modify Codex's files, installation, configuration or credentials, call a model, spend resets or alter subscriptions. No provider connection, analytics, crash uploads, updater or live price download is implemented.

AIUsage's settings, prices and accounting cache live under `%LOCALAPPDATA%\AIUsage`. A user-triggered CSV export creates a unique file in its `exports` subfolder, displays the path and does not open or upload it. Custom prices use a built-in editor. There are no browser/file-shell buttons or shell-based file dialogs. Metadata and user notes remain private even without conversations: local does not mean anonymous.

Only **resident local-disk paths** are supported. UNC paths (including WSL shares), mapped network drives, device paths, symlinks/junctions and remote-recall placeholders are rejected or skipped. Old WSL/network settings must be changed. For WSL history, use a separately created local copy of the needed rollouts; do not copy credentials. AIUsage does not perform that transfer.

This is an application boundary, not a network sandbox for Windows. Operating-system services, security tools, storage drivers or cloud-sync agents may communicate independently. Keep app data outside synchronized/network-backed storage. Attribute checks cannot defeat malicious filesystem races or every third-party filesystem. Build/restore/release tooling uses the internet and is not executed by the installed app.

## Codex folder

On first use with no settings file, AIUsage uses `CODEX_HOME`, otherwise `%USERPROFILE%\.codex`. **Leave Settings → Codex folder empty for automatic detection**; enter a folder only when your logs live elsewhere. Settings shows the detected folder and how many recent sessions it holds, with **Use detected folder** to apply it. If a selected folder contains no Codex logs, saving it offers the detected folder instead, and the dashboard shows the same one-click suggestion; AIUsage never switches folders silently. A folder where the Codex *application* is installed (for example under `C:\Program Files\WindowsApps`) never contains logs: it is rejected when saved, and an existing setting pointing there is cleared on startup so automatic detection applies, with a notice. Detection only lists rollout file names and modification dates; it never opens log contents, and it does not run while scanning is paused after a settings error unless you request it. The footer identifies the current reading folder. It reads `sessions/**/*.jsonl` and `archived_sessions/**/*.jsonl`; `history.jsonl` is always excluded. For a directly selected folder without those session directories, only `rollout-*.jsonl` candidates are considered. Arbitrary JSONL/history files are not a fallback input.

## Claude Code (optional)

Claude Code support is **off by default**. Enable **Settings → Claude Code → Include Claude Code usage** and press **Save and refresh** (Spanish: **Ajustes → Claude Code → Incluir el uso de Claude Code → Guardar y actualizar**). A row of buttons then switches the dashboard between **All**, **Codex** and **Claude Code**, and the footer shows the Claude folder being read.

**What is read.** Only `*.jsonl` transcripts under `projects\` of `CLAUDE_CONFIG_DIR`, otherwise `%USERPROFILE%\.claude` (subagent transcripts included). Lines without a usage block, such as prompts and tool output, are skipped before parsing. From assistant records AIUsage keeps only the timestamp, model, token counters, `speed` and `inference_geo`; message, request and session ids are kept only as SHA-256 digests to avoid double counting. The cache lives in `%LOCALAPPDATA%\AIUsage\cache-claude`.

**What is never done.** AIUsage does not open `.credentials.json`, `history.jsonl`, settings or any other file outside `projects\`. It does not sign in to Claude, use Claude credentials or OAuth, call Anthropic services, or launch or automate Claude Code. Claude Code's own files are never modified.

**Counting.** Requests that Claude Code logs more than once (resumed sessions, subagent sidechains) are counted once, following the same rules as ccusage: a sidechain copy is matched only within its own session, so reused ids never merge different sessions. Transcripts are read incrementally; before continuing a file AIUsage checks that sampled ranges and the last 64 KiB already counted are unchanged, and rereads the file otherwise. An edit elsewhere inside an old transcript can go unnoticed: use **Settings → Rebuild reading cache** after editing transcripts by hand. Advisor iterations are priced under their own model. Records generated locally by Claude Code (`<synthetic>`) are not API requests and are ignored.

**Prices.** Estimates use Anthropic's published API list prices (platform.claude.com, checked 2026-10-01): uncached input, 5-minute and 1-hour cache writes, cache reads and output, fast mode on Opus 5.5 / 5 / 4.8, and the 1.1x US-only inference multiplier. **With a Pro or Max subscription this is not what you pay**; it shows what the same usage would cost on the API. Web-search charges and private discounts are not included.

**Retention.** Claude Code deletes old transcripts after its retention period (30 days by default), so older usage also disappears from AIUsage.

### Claude plan limits (optional)

AIUsage never reads your Claude credentials and never asks Anthropic for your limits; third-party apps must not use Claude account credentials. Instead, Claude Code has a documented [status line](https://code.claude.com/docs/en/statusline) feature: it runs a command you choose and passes it session data on stdin, which for Pro and Max plans includes `rate_limits` (5-hour and weekly percentages and reset times; behind a Claude apps gateway with spend limits, a `spend_limit` window, which needs Claude Code 2.1.251 or later). Make AIUsage that command and the limits appear in the **Claude plan limits** card.

1. Open **Settings → Claude Code → Claude plan limits (optional)** and copy the entry shown there. It contains the path of the AIUsage you are running, with forward slashes, for example (the path must contain only letters, digits, `.`, `_` and `-`, because Claude Code runs it through Git Bash or PowerShell; otherwise Settings asks you to move AIUsage, for example to `C:\AIUsage`):

   ```json
   {
     "statusLine": {
       "type": "command",
       "command": "C:/Users/you/Documents/AIUsage-1.6.7-win-x64/AIUsage.exe --claude-statusline"
     }
   }
   ```
2. Add it to Claude Code's user settings file, `%USERPROFILE%\.claude\settings.json`, or `settings.json` inside `CLAUDE_CONFIG_DIR` if you set that variable (Settings shows the right file). Merge it with any settings already there and restart Claude Code.

**Claude Code runs the status line only in a terminal** (the `claude` command); the Claude desktop app does not run it, so limits are updated only while you use Claude Code in a terminal. Claude Code then shows the model and your limits at the bottom (for example `Opus 5.5 · 5h 24% · 7d 41%`), and AIUsage shows the same values with reset times after its next refresh. `AIUsage.exe --claude-statusline` opens no window, keeps only the limit percentages and reset times in `%LOCALAPPDATA%\AIUsage\claude-limits.json` and discards everything else Claude Code sends. It replaces any status line you already have. AIUsage never edits Claude Code's settings itself. Limits appear only for Pro and Max plans (or a gateway spend limit), after Claude Code's first response in a session, and only while you use Claude Code; the card shows when they were last received. If you move AIUsage to a new folder, update the path. You can always check limits inside Claude Code with `/usage`.

## Devin (optional)

Devin support is **off by default**. Enable **Settings → Devin → Include Devin usage** and press **Save and refresh** (Spanish: **Ajustes → Devin → Incluir el uso de Devin → Guardar y actualizar**). The source selector then offers **Devin**, and the footer shows the database being read.

**What is read.** Only Devin's local session database, `%APPDATA%\Devin\cli\sessions.db`, which the Devin CLI and the Devin Desktop agent write on this PC. It is opened with SQLite's read-only flag through `winsqlite3.dll`, the SQLite that ships with Windows, so AIUsage adds no SQLite binary or third-party package and cannot modify the database. From each model response AIUsage keeps the time, the model, the token counters and a SHA-256 digest of the message id. Prompts, responses, titles, folders and tool calls are never stored.

**What is never done.** AIUsage does not open Devin credentials, sign-in state, logs or any other Devin file, does not sign in, does not call Cognition services and does not start or automate Devin. **Devin Cloud sessions are not included**: they run on Cognition's servers and are not stored on this PC.

**Counting.** Devin stores a response again whenever a conversation is compacted or branched; summing every row would roughly double the usage. AIUsage counts each response once. Model names such as `swe-2-high` or `claude-opus-5-5-high` are split into the model and its effort, so Claude and GPT models used through Devin use the same prices as elsewhere and appear in the cost-by-effort tooltip.

**Prices and quota.** Costs are list prices per token: OpenAI and Anthropic models at their providers' list prices, and SWE and third-party models (Gemini, GLM, Kimi, DeepSeek, Grok and others) at the regular per-token rate Devin publishes in its model documentation. Devin's internal `compactor` model, which summarises long conversations, has no published rate and is shown as "No price". **This is not what you pay**: Devin bills by plan quota and credits, and promotions such as free SWE-2 are not applied. Devin's daily and weekly quota is account data that is not in the local database, so AIUsage does not show it; use Devin's usage page, or `/session-stats` in the Devin CLI for one session.

**Limits of this source.** Cognition does not document this database, and its layout can change in a Devin update. If AIUsage cannot read it, it says so and shows no Devin figures instead of guessing.

## Dashboard and Codex limits

Today, yesterday, last 7/30 days, model breakdowns, input/cache/output details, estimated costs, a seven-day activity chart, local CSV, tray integration, dark/light themes and periodic disk refresh are retained.

**Limits are historical log snapshots, not live account queries.** They change only when Codex records new values. Observation times are shown; expired resets are not assumed to have refreshed. Missing limits remain missing. Totals cover accessible logs in the selected folder, not all ChatGPT/cloud use or other devices. Token histories from different accounts in that folder are aggregated; recognized quota identities are pseudonymously separated. Ambiguous replay or unreadable accounting stays visibly incomplete rather than guessed.

**Settings → Rebuild reading cache** deletes only AIUsage's cache and rereads accessible originals. Schema 7 automatically rebuilds older caches. Large checkpoints use compact, streamed manifests/pages with a shared 32 MiB per-file read/write limit. Missing/corrupt pages invalidate the whole checkpoint; partial cached totals are not presented as a successful reload. Very large histories still require proportional memory and disk, and appending may rewrite a page generation. Rebuild manually after an unusual historical edit that preserves source size/time/prefix.

## Language

Choose **Settings → Language / Idioma → English / Español / System default → Save and refresh**. In Spanish: **Ajustes → Idioma / Language → Guardar y actualizar**. No restart is needed. Spanish-language Windows defaults to Spanish; other system languages use English. Presentation uses en-US/es-ES, but money remains **USD**. Day boundaries use the Windows time zone.

Model names, user notes and stored identities do not change. CSV headers and numbers remain invariant; pricing explanations follow the chosen language. Repository documentation and release notes are in English. Windows-owned notifications can follow the OS language.

## Estimated prices, not a bill

Dollar amounts are theoretical **API-equivalent estimates**, not subscription charges, credits spent, an invoice or historical-price reconstruction. Cached input is a subset of input; reasoning is already part of output. Service tier comes from recorded events, not current Codex settings.

Prices are bundled in [pricing.json](src/AIUsage.Core/pricing.json) with references and qualifications; URLs are provenance text, not requests. Unknown models retain their tokens and show **No price**; incomplete totals show `≥`. Rates/promotions may become stale and require manual review. Some aliases and tier/long-context rules remain explicitly qualified. There is no guarantee about regional/tool charges or private discounts.

Use **Settings → Edit custom prices** to edit local USD-per-million values. Saving requires `Input`, `Cached` and `Output`, rejects malformed/duplicate/unknown fields, and changes only `price-overrides.json`:

```json
{"my-model":{"Input":2,"Cached":0.1,"Output":10,"LongThreshold":0,"FastMultiplier":2,"Source":"Manually checked source/date"}}
```

A positive LongThreshold applies `LongInputMultiplier` (default 2, input and cache) and `LongOutputMultiplier` (default 1.5) to requests whose total input exceeds it; the defaults are not independently verified for an arbitrary new model. Claude Haiku 5.5, which Anthropic prices by prompt length, uses 5 and 5 above 100,000 prompt tokens. Language changes do not alter the arithmetic.

## Runtime and uninstall

Startup hooks are disabled in the shipped runtime configuration. Folder deployment removes the native-library self-extraction mechanism. Earlier single-file versions may have left `%TEMP%\.net\AIUsage`; after exiting all AIUsage versions, that specific old extraction directory can be removed separately. Do not delete other applications' `.net` directories.

.NET's standard **local diagnostics IPC remains available** subject to OS permissions. It is documented, not misrepresented as disabled or as an Internet connection. Windows/security software may create independent caches. These controls are not protection against same-user binary/configuration replacement or a compromised OS.

To uninstall, exit, delete the extracted app folder and optionally `%LOCALAPPDATA%\AIUsage`. Original Codex (`.codex`), Claude Code (`.claude`) and Devin (`%APPDATA%\Devin`) data must not be deleted. See [privacy](docs/PRIVACY.md).

## Build and evidence

Build on Windows with the .NET 10 SDK using `scripts/build.ps1`. Compilation, dependency restore and license collection need internet access; the installed application does not run those tools. Tests are executable runners invoked with `dotnet run`, not VSTest suites. See [verification](docs/BUILD-VERIFICATION.md).

CI validates accounting, local audit, localization, follow-up, security/stress and offline boundaries, plus actual-entry-point x64 UI/timer/mutex/hook tests and bilingual rendering. It inspects the actual published own DLLs, records build provenance and payload hashes, and blocks release on failure. Exact results accompany each release. No new external network trace or proof of zero failed file-open attempts is claimed. The 1.1.0 audit's trace results remain historical evidence.

[First audit response](docs/AUDIT-REMEDIATION.md) · [Second audit](docs/AUDIT-FOLLOWUP.md) · [Local-security remediation](docs/AUDIT-SECURITY-REMEDIATION.md)

Codex, Claude Code (local transcripts only) and Devin (local session database only) are the implemented sources. No installer, updater, publisher signature, comprehensive multimonitor/RDP/accessibility validation or legal certification is included. Only process logs you are authorized to use.
