# Thegram Cloud for Claude

Thegram is the AI knowledge base for enterprise AX: it turns scattered documents and decisions into linked goals, decisions, requirements, evidence and sources that people and Claude read as one record, with every change kept as history. This plugin pairs the Thegram remote MCP connector with one skill. Ask Claude to find an earlier decision, list a project's open risks, count records exactly, or remember something you tell it. When you ask, the skill finds what you saved earlier, cites the records it relied on, and writes only what you ask it to save.

Version 5.18.1 bundles one skill, `thegram-cloud`. It routes each request to the connector's tools: find, count and cite stored facts, read an uploaded file by its content, and save notes, documents and records only when you ask. The existing connection settings are unchanged and no additional access or sign-in is required. All of the skill's guidance is in its own `SKILL.md`, including how to type each fact as a record; it takes a write's receipt as what was stored. The server lists a sixth tool, `vault_curate`, which only puts back a change set of the server's own link repairs. When you ask, the server registers your own to-do or appointment ("add a to-do: send the invoice by Friday", "put the dentist on my schedule for Tuesday 3pm"): it is filed as a task you own or an event at its time, and your Thegram home and schedule show it.

## Add and connect

In claude.ai or the Claude desktop app, open **Customize > Plugins > Add > Upload plugin** and choose the plugin ZIP from https://thegram.one/download/latest/thegram-claude.zip. Open the plugin's **Connectors** tab, add the Thegram connector if needed, and connect it using your own Thegram account. Installing the plugin alone does not authorize access to your data. Your plan or organization policy may control whether you can add connectors.

There is nothing to update later.

Claude Code connects with the Thegram program, together with Codex, OMP, OpenCode, Pi and Hermes. The same command installs it and updates it:

```sh
brew update && brew install thegram-one/tap/thegram && thegram setup
```

Without Homebrew: `npx -y thegram@latest`. Without either: `curl -fsSL https://ota.thegram.one/cli/install.sh | sh`. If you installed this plugin in Claude Code earlier, mark Claude Code in the list and the program replaces it. Details: https://docs.thegram.one/guides/local-setup/.

The plugin keeps the identifier `thegram-cloud`. Its skill is available as `/thegram-cloud:thegram-cloud` on surfaces that expose namespaced plugin skills. Describe your task normally to let Claude select it instead. The plugin uses only remote MCP and OAuth, so it does not need a local app or server.

## Storage and access

Thegram vaults are visible only when allowed by the current connection. Use the exact refs the tools return; reuse the established document instead of inventing a path, copying between mounts or redirecting a failed save. Local-only folders are not visible to the cloud server.

Claude starts with your shared permissions, which allow every vault you have, new ones included, until you narrow them. It never does more than your own role, your organization and the document's owner allow. Manage grants and disconnect Claude in **Settings > Connect AI** at https://vault.thegram.one/settings/ai-connect. A writable connection still requires your authorization before saving.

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
