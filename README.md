# Thegram Cloud for Claude

Thegram is a shared drive of knowledge for you and your teams: documents and the decisions, requirements, failures and events recorded in them, skills, and files of any kind but video. Every change is kept as history, and an answer names the document it rests on.

This plugin pairs the Thegram remote MCP connector with one skill. Ask Claude to find an earlier decision and its reason, list the requirements of a project, read an uploaded file, or save something you tell it. Claude names the documents it relied on, and writes only what you ask it to save.

Version 5.23.0 bundles one skill, `thegram-cloud`. It says which command of the connector's two tools does what you asked: `drive_read` looks and changes nothing, and `drive_write` changes. Everything the skill needs is in its own `SKILL.md`, including how a record is written and typed. A record is knowledge unless it is a decision, a requirement, a failure or an event, and a fact taken from a file links to its source. Ask Claude to keep an appointment ("put the dentist on my schedule for Tuesday 3pm"), and it is stored as an event at its time. The connection settings are unchanged, and no additional access or sign-in is required.

The skills in Thegram are the ones you chose to have: your own, and a shared one you added on the web. Claude follows one only when it fits what you asked for.

## Add and connect

In claude.ai or the Claude desktop app, open **Customize > Plugins > Add > Upload plugin** and choose the plugin ZIP from https://thegram.one/download/latest/thegram-claude.zip. Open the plugin's **Connectors** tab, add the Thegram connector if needed, and connect it using your own Thegram account. Installing the plugin alone does not authorize access to your data. Your plan or organization policy may control whether you can add connectors.

There is nothing to update later.

Claude Code connects with the Thegram program, together with Codex, OMP, OpenCode, Pi and Hermes. The same command installs it and updates it:

```sh
brew update && brew install thegram-one/tap/thegram && thegram setup
```

Without Homebrew: `npx -y thegram@latest`. Without either: `curl -fsSL https://ota.thegram.one/cli/install.sh | sh`. If you installed this plugin in Claude Code earlier, mark Claude Code in the list and the program replaces it. Details: https://docs.thegram.one/guides/local-setup/.

The plugin keeps the identifier `thegram-cloud`. Its skill is available as `/thegram-cloud:thegram-cloud` on surfaces that expose namespaced plugin skills. Or ask in your own words, and Claude selects it. The plugin uses only remote MCP and OAuth, so it does not need a local app or server.

## Storage and access

Thegram vaults are visible only when allowed by the current connection. Use the exact paths the drive shows; reuse the established document instead of inventing a path, copying between mounts or redirecting a failed save. Local-only folders are not visible to the cloud server.

Claude starts with your shared permissions, which allow every vault you have, new ones included, until you narrow them. It never does more than your own role, your organization and the document's owner allow. Manage grants and disconnect Claude in **Settings > AI connections** at https://vault.thegram.one/settings/ai-connect. A writable connection still requires your authorization before saving.

`AGENT_SCOPE_DENIED` is a tool error, not an empty result or a successful save. Claude stops the denied operation, explains the blocked scope and gives the settings URL; it does not retry unchanged, switch credentials or destinations, or claim success.

## Data and permissions

MCP requests go to `https://vault.thegram.one/mcp`. Requests can contain your search words and query conditions, selected document and record identifiers, and the content and source references you explicitly authorize Claude to save. The server returns only the Thegram vaults allowed by your current connection. Access does not authorize copying unrelated conversations or connected-app data into Thegram.

Retrieval and drafts stay read-only. Writes require your authorization and stay within the established purpose and destination. A save is reported with the ref and the sync state the server returned, and a queued write is not reported as saved. This repository holds only the plugin files: the manifest, the MCP configuration, one skill, the icon, the license and this documentation. It includes no local executable, script, lifecycle hook, automatic package installation or embedded credential.

## Distribution

The Claude directory reads this repository root through `.claude-plugin/plugin.json`. The ZIP for account upload on claude.ai and the desktop app is this folder, archived; plugins added to that account can sync to Cowork and Claude Code under Anthropic's supported account flow. Local validation is not directory approval. Follow [CHANGELOG.md](CHANGELOG.md).

- Website: https://thegram.one
- Documentation: https://docs.thegram.one
- Privacy: https://vault.thegram.one/legal/privacy
- Terms: https://vault.thegram.one/legal/terms
- Support: https://github.com/thegram-one/thegram-plugin/issues
- Plugin format and upload: https://claude.com/docs/plugins/build
- Directory submission: https://claude.com/docs/directory/publish

License: [Apache-2.0](LICENSE). [NOTICE](NOTICE) reserves the Thegram name and logo; the Thegram service and apps are provided under their own [terms](https://vault.thegram.one/legal/terms).
