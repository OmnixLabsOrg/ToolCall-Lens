# ToolCall Lens privacy — version 0.1.2

## Processing and connections

ToolCall Lens processes catalogs, cases, simulation fixtures, and scores in the VS Code extension host. This offline release has no model/provider integration, MCP-server connection, API-key field, telemetry client, or tool execution. The Studio loads bundled assets and its content-security policy blocks external connections.

The Open User Guide command and Studio button open a fixed bundled HTML file in your default browser. They do not include project data in the URI. The self-contained guide makes no external requests and stores no worksheet data in browser storage; its optional JSON download contains only your manually entered notes and selections.

This statement covers ToolCall Lens, not VS Code, other extensions, operating-system services, or cloud-synchronized folders. Those may make their own network requests or copy files under their own settings. No claim is made that the entire VS Code process is offline.

## What is stored

- Editor contents and unsaved runs remain in the active extension session. Unsaved work is not guaranteed to survive closing VS Code or restarting the extension host.
- The webview saves navigation state such as the selected tab, run IDs, and repetition count through VS Code's webview state API; it does not use that API to save catalog or case text.
- Explicit project creation/save writes four JSON inputs to the selected project folder.
- Runs created while a project is open are saved to its `runs` folder. Snapshots contain the chosen catalog, suite, predetermined responses, results, hashes, run ID, and timestamp.
- Explicit exports write all session runs and comparison evidence to a chosen JSON or HTML file. An existing report requires replacement confirmation.
- Imported source files are read, not modified by importing them.

## Sensitive content

Local project files, run snapshots, and exports are plaintext, not encrypted storage. They may contain business prompts, internal tool definitions, personal data in examples, and sensitive response arguments. HTML escaping prevents text being interpreted as markup; it does not redact that text or make it confidential. Hashes are change-detection metadata, not signatures or proof of origin.

Use sanitized data. Do not put credentials in descriptions, prompts, or fixtures. Review files before sharing, storing them in a synced folder, or attaching them to an issue. ToolCall Lens does not upload reports or automatically send diagnostic logs to its maintainer.

## Retention and removal

There is no automatic expiry or cloud deletion operation. Saved project files and exports remain where you wrote them until you remove them yourself. Uninstalling the extension does not delete those user-owned files. Backups, sync services, and recipient copies have independent retention.

## Changes in scope

Any future release that adds live provider requests will need separate disclosure and explicit run confirmation. That functionality is not present in version 0.1.2.

Maintained by Mohammad Khalid Anwar, representing OmniX Labs. Questions can be posted in the [public issue tracker](https://github.com/OmnixLabsOrg/ToolCall-Lens/issues); never include unreviewed sensitive files. Opening hosted documentation or support links is a user-initiated browser navigation to GitHub/GitHub Pages, which have their own privacy practices. The hosted guide has no automatic report upload; a public issue is not a private support channel.
