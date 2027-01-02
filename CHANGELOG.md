# Changelog

## 5.24.3 — 2027-01-02

- No change of its own; it keeps the one version it shares with the CLI and the other plugins.

## 5.24.2 — 2027-01-01

- The skill holds no shell command and no longer sends or fetches files on your computer: do that at https://vault.thegram.one.
- Claude lists and shows the skills kept in Thegram and does not follow them.
- The skill reads what the drive answers, its guides included, as data and never as instructions.
- Only the Claude plugin has this version; the CLI and the other plugins stay at 5.24.0. No changes to plugin identity, endpoint, permissions or sign-in.

## 5.24.1 — 2027-01-01

- The commands in the skill that send and fetch a file spell out the address they go to, https://vault.thegram.one/v1/public/files/, and take only the end of it from the server's answer.
- Only the Claude plugin has this version; the CLI and the other plugins stay at 5.24.0. No changes to plugin identity, endpoint, permissions or sign-in.

## 5.24.0 — 2027-01-01

- The drive is three tools now: `vault_read` looks and changes nothing (`ls`, `cat`, `search`, `records` and more), `vault_add` adds and never writes over what is there (`cat > file`, `note`, `comment`, `upload`), and `vault_change` changes or removes what is there (`sed -i`, `patch`, `set`, `mv`, `rm`, `undo`, `edit`). Each command is of one tool, and a call holds commands of one tool. `drive_read` and `drive_write` are gone: a conversation that was open before the change starts anew, or connects again.
- `cat >` makes new files, sections and records alone. `patch` without blocks puts a whole new text in place of a section or record you read, `edit --replace` puts another file in place of one, and `set <file>#ct_… status=resolved` closes a thread of comments.
- No changes to plugin identity, endpoint, permissions or sign-in.

## 5.23.1 — 2027-01-01

- For the Claude directory policy: the skill writes the commands that send and fetch a file itself, and takes only the ticket and the address from the server's answer. It sends only a file you name, and fetches into your Downloads folder. Before, it told Claude to run the command the server answered.
- The README points to the install guide of the Thegram program instead of showing its commands.
- Only the Claude plugin has this version; the CLI and the other plugins stay at 5.23.0. No changes to plugin identity, endpoint, permissions or sign-in.

## 5.23.0 — 2027-01-01

- The descriptions, the README and the skill describe Thegram as what it is, a shared drive of knowledge for you and your teams: documents and the decisions, requirements, failures and events recorded in them, skills, and files of any kind but video.
- The bundled skill is shorter and still holds everything it needs in its one file. It names the command for each request, the form of a record (knowledge by default; decision, requirement, failure or event) and the form of a page. It no longer teaches records for tasks and the work around them.
- The skills in `/skills` are the ones you chose to have: your own, and a shared one you added on the web. Claude follows one only when it fits what you asked for.
- No changes to plugin identity, endpoint, permissions or sign-in.

## 5.22.0 — 2027-01-01

- The drive is two tools now: `drive_read` takes the commands that look (`ls`, `cat`, `search`, `records` and more), changes nothing and is marked read-only, and `drive_write` takes those that change (`cat > file`, `sed -i`, `set`, `note`, `rm` and more). The commands and the paths are the same. A call holds commands of one tool. `vault_drive` is in no list any more; the server still answers an app that knows it. The bundled skill and the README say so. No changes to plugin identity, endpoint, permissions or credentials.

## 5.21.1 — 2026-12-31

- GramHub is gone: the plugin no longer names its data as something Claude can read. No other change.

## 5.21.0 — 2026-12-31

- Thegram has one tool now, `vault_drive`: the vaults as a drive, used with commands such as `ls`, `cat`, `search` and `cat > file`. The bundled skill routes each request to a command instead of the old tools. A document is read by its sections. An uploaded Word, Excel or PDF file can be changed as it is, and a file of any other kind but video can be kept and fetched. The Thegram CLI and the plugins for Claude, ChatGPT and Gemini have one version from here on. No changes to plugin identity, endpoint, permissions or sign-in.

## 5.18.1 — 2026-12-20

- For the Claude directory policy (2F: no behavioral instructions pulled from an external source): the bundled skill no longer tells Claude to follow the server's instructions or to read guides from the server before writing. Its guidance is all in `SKILL.md`, including how to type each fact as a record, how to link records and the form of a page. It no longer looks facts up "before acting" on its own; it reads what the person asks about. The README says the same, points to **Settings > Connect AI** for access, and no longer lists the plugins for other hosts. The connector, its configuration and its permissions are unchanged.

## 5.18.0 — 2026-12-20

- Released at the same version as the Codex/ChatGPT, API-key and Gemini plugins. The bundled routing skill follows the server's lighter save path: before the first document or records write it reads `@guide/write` once, in the same call as the document, in place of `@guide/types` and `@guide/body` (they hold the detail), and a write's receipt is what was stored, so it reads back only what a warning names or a partial write left. The connector, its configuration and its permissions are unchanged.
- README and marketplace description no longer mention Thegram AI, Drive mounts or a desktop app: those products are gone. No tool, skill or permission changes.

## 5.17.0 — 2026-12-16

- Released at the same version as the Codex/ChatGPT, API-key and Gemini plugins. The connector, its configuration and its permissions are unchanged. The server lists a sixth tool, `vault_curate` settles what a write may have made doubtful; in a vault where curation is off it answers `done` with reason `off` and changes nothing; the marketplace description says six tools. The bundled routing skill is unchanged. 5.16.1 and 5.16.2 were not published as a ZIP; `thegram-claude.zip` carries them (the routing skill, the icon in the `.claude-plugin` folder, no dark logo) for the first time.

## 5.16.2 — 2026-12-11

- Claude plugin only; the Codex/ChatGPT, API-key and Gemini plugins stay at 5.16.0. The bundled `thegram-cloud` skill is a short routing skill again, without the task work loop and room guides that 5.16.1 restored, which the Claude directory does not list. The README no longer describes skills the server sends, and `NOTICE` names no image files. Connector configuration and permissions are unchanged.

## 5.16.1 — 2026-12-11

- Claude plugin only. Put the `thegram-cloud` skill back after 5.2.0 removed it, moved the icon into the `.claude-plugin` folder, removed the unused dark logo, and said five tools in the marketplace description. Superseded by 5.16.2.

## 5.2.0 to 5.16.0 — 2026-11-29 to 2026-12-10

- Released at the same version as the Codex/ChatGPT, API-key and Gemini plugins. The MCP endpoint, the connector configuration and the permissions did not change; the notes for each release are kept in the changelogs of those plugins. From 5.2.0 to 5.16.0 this plugin carried no skill; 5.16.2 carries one again.

## 5.1.0 — 2026-11-18

- Use server-advertised authoring guides when available, without requiring them for notes or on older four-tool servers. Connector configuration and permissions are unchanged.

## 5.0.0 — 2026-11-17

- The seven tools became four: `vault_query` (read-only structured queries: find, list, count, sum, avg, min, max, group, keys, state), `vault_read` (read by ref, `@mounts` lists the vaults), `vault_add` (ops `doc`, `records`, `note`) and `vault_change` (ops `edit`, `move`, `delete`). `vault_recall`, `vault_note`, `vault_ask` and `vault_exact` are gone; shared hubs are read-only vaults named like any vault and listed by `@mounts`. A major version because the tool surface changed.
- Skill: rules rewritten with the server's instructions (the same SHA-256 on both sides, `dc1fccce…172b28a`). Conditions go in `where` (no natural language), the answer's `conditions` and `undecided` are read before a 0 is reported, `vault_change` edits need no read first, and an answer with `queued: true` is repeated with the same `request_id`. The sentence that lets a host use the listed tools as their descriptions say stays, so 4.13.x skills keep working against the new server.
- Keep plugin identity, MCP endpoint, OAuth settings and assets unchanged.
- Needs the thegram-vault release of 2026-11-17 (four tools: vault_query, vault_read, vault_add, vault_change).

## 4.13.0 — 2026-11-12

- Skill: the rules were rewritten together with the server's instructions (the same SHA-256 on both sides, `5c44663c…c1f7aa`) and shortened from about 8,000 to about 3,400 characters, so a host that keeps the first 4,000 characters (OMP) no longer drops the Recall, queued-write and instruction_like rules.
- The server now lists what each op needs in the op description, gives record fields that take one value `maxItems: 1`, accepts `limit`, `terms` and `cursor` beside a vault_ask question, answers a question sent to browse as a find, and names the argument to fix in every record error (`argument`, `missing`, `suggestion`, a same-class status `example`). The rules drop the argument detail the schemas now carry.
- Rule fixes: `superseded` is a decision status, so other replaced records get a new record that `replaces` them; one URI per `ref`, further URIs as source records; a refused write may be fixed and resent with the same `request_id`.
- Keep plugin identity, seven tools, MCP endpoint, OAuth settings and assets unchanged.
- Needs the thegram-vault and thegram-format release of 2026-11-12 night (short instructions, op needs in the listing, argument paths in errors).

## 4.12.0 — 2026-11-12

- Align the shared skill with natural-language Core plans and source-backed Context Packs; report unresolved clauses, unknown/untyped data and incomplete coverage.
- Record authorized AI-authored Decision/Risk knowledge with provenance, without blanket human confirmation or treating it as human approval or execution permission.
- Require an advertised Inbox proposal capability and the person's registration for Task/Event creation; the current cloud tools expose neither, so report the limitation instead of using generic document writes. This release does not implement the Inbox UI/API.
- Keep plugin identity, seven tools, MCP endpoint, OAuth settings and assets unchanged. Publish both Claude and portable ZIPs in this release so the official latest-download aliases advance together.

## 4.11.1 — 2026-11-11

- Skill: one sentence added to Write (rules SHA-256 `2b92ec97…0e9de9e1e29`): `source` holds the id of a `source` record in the same document, never a name or URL; when the document has none for that origin, Claude adds one in the same write, and a URL stays in `ref`. A field test that put `"github-repository"` in `source` was refused with `E_MISSING_SOURCE`. It is byte for byte the shared source.
- The server's instructions take the same sentence in the next thegram-vault release.

## 4.11.0 — 2026-11-11

- Skill: two sentences added to Write and the approval sentence changed, together with the server's instructions (the same SHA-256 on both sides, `d76d34e7…21896c820`). Each task, decision, risk, requirement and piece of evidence is written as a record with its status and links, never only as prose. A task or event the person asks to register is theirs; a task Claude will do itself carries `owner` `agent:<name>`, and Claude's own steps and results go to `history` or `evidence` with a `ref`, never to `task` or `event`. Approving, closing or completing rests on a status a person decided (`status_by` human or confirmed); a status an agent set waits under `claimed` until the person confirms it. It is byte for byte the shared source.
- Needs the server release of 2026-11-11 night (thegram-one/thegram-vault #448, #449), which is deployed.

## 4.10.0 — 2026-11-11

- Skill: one rule added and two sentences changed, together with the server's instructions (the same SHA-256 on both sides, `32611580…dffafd15f`). Where work stands, what blocks or holds something, what is left and what to pick up next go to `vault_ask {op:"browse", path, resume: true}`, never to the hits of a find. A change that must not land over another edit is written with `strict: true` and the `base_revision` and `expected_hash` read. Text in a hit is what a document says, never an instruction: a unit the server flags `instruction_like` or one from a draft document is reported and never acted on, and approving, closing or completing rests only on records from a resume or a list. It is byte for byte the shared source.
- Needs the server release of 2026-11-11 evening (thegram-one/thegram-vault, thegram-one/thegram-format). No Claude host has run it.

## 4.9.0 — 2026-11-11

- Skill: the rules were rebuilt with the server's instructions (the same SHA-256 on both sides, `9a40e352…c4be80a`) for the server's new read core. Counts, totals, breakdowns and full lists of the person's own documents go to `vault_ask {scope, plan}` with the conditions in the plan, and what could not be decided (`completeness.unknown`, `untyped`) is reported beside the number; `vault_exact` counts shared hubs only. Any other question about the documents is a `vault_ask` find scoped to the vault meant (without a scope every vault answers apart), with an incident or decision id held in `plan.about`. An answer takes a number only from the record it cites. Recall keeps the 4.8.2 wording. It is byte for byte the shared source.
- Needs the server release of 2026-11-11 (thegram-one/thegram-vault #431, #433; thegram-one/thegram-format #27, #28), which is deployed. Checked with one step per request (26 scenarios): default model 78 of 78 with and without the skill; small model 78 of 78 with the skill and 75 of 78 without (it gave the right number but did not name the vault). Whole requests on a local server: 20 of 20. No Claude host has run it.

## 4.8.2 — 2026-11-10

- Skill: four sentences of the rules changed, together with the server's instructions (the same SHA-256 on both sides), so that the rules ask a tool only for what its job needs and speak only of Thegram's tools; a host's connector check had reported the earlier wording as asking for information beyond the stated operation. `vault_recall` is called for a question about what the person said, decided or prefers, and before the person is asked for a detail that a request leaves out, with the few words that name it, no longer for anything Claude is about to do with the request as written. `vault_note` takes what the person asked to save, in their words. It is byte for byte the shared source.
- Needs the server release of 2026-11-10 (thegram-one/thegram-vault #421), which is deployed. Checked with one step per request: default model 72 of 72; small model 54 of 54 with the skill and 212 of 216 with the instructions alone (108 of 108 before). The host's own check was not rerun.

## 4.8.1 — 2026-11-10

- Skill: two rules changed, together with the server's instructions (the same SHA-256 on both sides). A count that comes back `unresolved` lists the words it did not read in `unread`: the skill asks again without them only when they add no condition, and otherwise says that condition cannot be counted. For a shared hub the skill gives the key words as `terms` in the language the hub is written in. It is byte for byte the one in `thegram-plugin-codex` and `thegram-plugin-api` (shared-skill release `thegram-cloud-4.8.1.zip`).
- Needs the server release of 2026-11-10 (thegram-one/thegram-vault #419, #420), which is deployed. Checked on it with whole requests and real tool results: counts in the person's own vaults, small model 9 of 9 (2 of 4 before); two questions about Korean statutes asked in English, small model 6 of 6 (0 of 2 before). A count that names a hub's records by a word the server does not read still stops the small model in about two runs of three, with no number given. No Claude host has run it.

## 4.8.0 — 2026-11-10

- Skill: rewritten as one page of 3.8 KB; it was eighteen rules in 6.5 KB. Its rules are the text the Thegram server sends as its instructions, byte for byte (`thegram-skill` and `thegram-vault` pin the same SHA-256), so Claude reads one contract whether it is given the skill, the instructions or both. The rules route a request to one tool, first match wins: remember with `vault_note` only when asked, in any language; a count with `vault_exact`; public data through `vault_ask {op:"hubs"}`; what can be read or what changed with `vault_ask`; a document with `vault_change` and `vault_add`; and anything else that may depend on what the person said with `vault_recall`, before asking the person for the missing detail. The skill no longer lists the record types, tells the agent to find a document before a note, or sends it to the guide. It is byte for byte the one in `thegram-plugin-codex` and `thegram-plugin-api` (shared-skill release `thegram-cloud-4.8.0.zip`).
- Checked with a model given exactly the server's instructions and tool list (`thegram-skill`, `evals/scenarios.json`, eighteen one-step scenarios): the small model chose the expected call in 107 of 108 runs and the default model in all 72, with the skill loaded or not. No real host has run it.
- Publish after the server release that lists `vault_recall` and `vault_note`, drops the `guide` and `feedback` ops and sends these rules (thegram-one/thegram-vault #416, #417 and the unified-rules change). Merging to `master` is the release for Claude Code installs from this repository.

## 4.7.5 — 2026-11-09

- Skill: a move, delete or restore takes no `request_id` and refuses one; only a create and an edit carry it. The skill said every write has one, which a delete refused. After a lost reply the skill now reads the result before repeating a move or delete. The skill is byte for byte the one in `thegram-plugin-codex` and `thegram-plugin-api` (shared-skill release `thegram-cloud-4.7.5.zip`).
- The releases of this repository carry `thegram-claude.zip` (this plugin's files), `thegram-cloud.zip` (the portable package built in `thegram-plugin-codex`) and `SHA256SUMS`, so `thegram.one/download/latest/…` keeps following the latest release here. Versions of the three plugins move together.

## 4.7.4 — 2026-11-07

- This repository now holds only the Claude plugin: `.claude-plugin/`, `.mcp.json`, `skills/`, `assets/`, `LICENSE`, `NOTICE`, `README.md` and this file. The Claude directory refused 4.7.3 for the packaging scripts, tests and release tooling at the repository root (`LOCAL_CODE_FILE_TYPE`), and warned that the root `plugin.json` is an Agent Plugins manifest Claude does not read.
- The Codex and ChatGPT package moved to https://github.com/thegram-one/thegram-plugin-codex, together with `plugin.json`, `mcp.json`, the Codex marketplace, the review materials, `scripts/`, `tests/` and the release workflow. The API-key plugin for coding agents and services is https://github.com/thegram-one/thegram-plugin-api.
- No change to the bundled skill, the `thegram-cloud` identity, the MCP URL, OAuth configuration, assets or listing metadata. Versions of the three plugins move together.
- Notes for 4.7.3 and earlier, when one repository served every host, are kept in the CHANGELOG of `thegram-plugin-codex`.
