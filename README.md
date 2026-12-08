# ToolCall Lens — MCP Tool Evaluation

Inspect tool-call expectations, replay predetermined responses, and compare scored evidence in VS Code.

**Version 0.1.2 is an offline simulator. It does not query a model, connect to an MCP server, or execute tools. Its results are not evidence of model quality.**

## What it helps you inspect

A call can select the wrong tool even when its arguments satisfy that tool's schema. A call can also select the right tool and supply schema-valid but incorrect business values. ToolCall Lens keeps these checks separate:

- **Selection:** Was exactly one allowed tool selected, or correctly no tool at all?
- **Schema:** Do the returned arguments satisfy the supported input-schema rules?
- **Assertions:** Do the arguments contain the expected values and fields?

Use your own sanitized response fixtures, or the bundled five-case demo, to inspect the evaluation rules and rehearse a regression workflow. Changing a description alone does not change a simulated response. Case messages and suite instructions are recorded context, not inputs to a model in this release.

## Features

- Import baseline and candidate MCP-style tool catalogs from JSON.
- Edit catalogs, test cases, and response fixtures in separate JSON editors.
- Validate inputs with file and JSON-path diagnostics.
- Replay baseline/candidate fixtures with 1–10 repetitions and cancellation.
- Inspect raw calls, expected outcomes, and separate selection/schema/assertion checks.
- Compare compatible runs with explicit simulation and incomplete-result warnings.
- Save local projects and immutable input snapshots for each recorded run.
- Export all session runs as JSON or a standalone, script-free HTML report.

![Separate scoring and evidence in the Results tab](docs/media/results.png)

![Simulated baseline and candidate comparison](docs/media/compare.png)

## Requirements

- Desktop VS Code 1.96 or later.
- A trusted workspace and local filesystem folders. Only trust folders you recognize.
- No API key, model subscription, MCP server, or runtime dependency installation is needed.

The current package has been tested on Windows. Other operating systems, remote extension hosts, virtual workspaces, and browser-hosted VS Code have not been verified. Restricted Mode and virtual workspaces are unsupported.

## Quick start

In VS Code Extensions, search `@id:MohammadKhalidAnwar.toolcall-lens`, verify the publisher and version, and select **Install** when the listing is available. Use a separate test profile if you want to keep your normal environment untouched. If the listing is not yet available, a trusted release VSIX can be installed through **… → Install from VSIX…**; record that source separately because it does not verify Marketplace installation.

1. Open a trusted folder in VS Code.
2. Press **Ctrl+Shift+P**, enter **ToolCall Lens: Try Local Demo**, and press Enter.
3. Leave **Repetitions** at **1**.
4. Click **Run baseline demo**, review the confirmation, and select **Run simulation**.
5. In **Results**, expect **2 passed / 3 failed**. Expand an evidence disclosure.
6. Click **Run candidate demo** and confirm. Expect **4 passed / 1 failed**.
7. In **Compare**, select these two runs. Expect **3 improved, 1 regressed, 1 unchanged**.
8. Export JSON or HTML if you want to preserve the session's evidence.

These differences were authored in the fixtures. They do not demonstrate that candidate descriptions improved a model.

Run **ToolCall Lens: Open User Guide**, click **User guide** in Studio, or use the sidebar book icon to open the bundled HTML guide in your browser. It works offline and includes 14 manual checks with a downloadable results checklist. No public guide URL is required.

See [the walkthrough](docs/QUICKSTART.md) or the [HTML guide and Marketplace post-install test suite](https://omnixlabsorg.github.io/ToolCall-Lens/) for the practical billing-support example, project persistence, editing, negative checks, and troubleshooting. The hosted guide is public; the extension's guide command still opens its bundled offline copy.

## Commands

| Command Palette entry | Purpose |
| --- | --- |
| ToolCall Lens: Open Studio | Open or reveal the current Studio session |
| ToolCall Lens: Try Local Demo | Load the bundled catalogs, cases, and simulation fixtures |
| ToolCall Lens: Create Evaluation Project | Create a new `toolcall-lens` child folder in a selected parent |
| ToolCall Lens: Open Evaluation Project | Open an existing evaluation-project folder |
| ToolCall Lens: Open User Guide | Open the bundled offline HTML guide in your default browser |

Studio also provides Validate, Save project, catalog/case imports, run controls, and report exports.

## Local project format

Create a project **before running** if you want subsequent runs automatically saved there:

```text
toolcall-lens/
  tools.baseline.json
  tools.candidate.json
  suite.json
  simulation.json
  runs/
    <run-id>.json
```

All four inputs use `formatVersion: 1`. Catalog imports also accept `{ "tools": [...] }` and add the version. Each tool requires `name`, `description`, and `inputSchema`. Extra MCP fields and full JSON-RPC response envelopes are not supported; import a catalog in this subset rather than arbitrary server output.

Each case has a unique `id`, a `message`, and either a no-tool expectation or allowed tools plus JSON Pointer argument assertions (`equals`, `exists`, `absent`). Simulation responses are keyed by case ID under `baseline` and `candidate`. Their `arguments` are JSON-encoded strings, so malformed argument JSON can be evaluated separately from schema errors. The demo provides complete editable examples.

## Supported schema subset and limits

Supported keywords: `type`, `properties`, `required`, `additionalProperties`, `items`, `enum`, `const`, `description`, `minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, `maxItems`.

Root schemas must have `type: "object"`. Types are single values, not unions. `additionalProperties` must be boolean. Required names must appear in `properties`; array schemas require `items`.

Unsupported keywords are rejected, not silently ignored. This includes `$schema`, `$ref`, `$defs`, combinators, `pattern`, `format`, and defaults. There is no reference fetching, coercion, or schema code generation.

- Up to 50 tools per catalog and 100 cases per suite.
- Up to 1 MiB UTF-8 per project input/import, with additional nesting/node bounds.
- UI runs allow 1–10 repetitions; each repetition replays the same fixture.
- Up to 20 runs per session or saved project.
- Saved run files are read with a 20 MiB limit; input limits are not a guarantee that every aggregate run will fit. Keep fixtures compact.

## Understanding results

| Outcome | Meaning |
| --- | --- |
| Pass | The applicable checks passed |
| Fail | Selection, argument JSON/schema, or semantic expectations did not match |
| Error | A response fixture is missing or explicitly declares an infrastructure error |
| Cancelled | The attempt was not evaluated because cancellation was requested |
| Not evaluated | A check is unavailable or not applicable, not a hidden pass |

**Completed evaluable = passed + failed.** Errors and cancellations are counted separately. A no-tool expectation leaves schema and assertions not evaluated. A wrong but known tool may pass its own schema while failing selection. Semantic assertions require correct single-tool selection and valid arguments.

Comparison denominators are planned attempts. Suite, engine, and repetition settings must match; missing, errored, or cancelled attempts prevent a case being classified as improved or regressed. Exports compare the latest baseline and candidate, regardless of which runs are currently selected for inspection.

## Persistence and privacy

Catalog imports only replace in-memory editor contents until you explicitly save. Project creation refuses existing destinations. Save checks for external input changes before writing, but the four-file save is **not a batch transaction**. Run snapshots retain their original catalogs, expectations, and responses; hashes detect changes, not authenticity.

Existing session runs are not copied automatically into a newly created project. Export them before closing or replacing the session. A failed automatic run save leaves evidence in memory and displays an error.

The extension contains no model connection, telemetry client, credential collection, or tool execution. Reports and saved runs contain prompts, tool definitions, expectations, and responses in plaintext: sanitize them before sharing. VS Code and other extensions have their own network/privacy behavior. See [Privacy](docs/PRIVACY.md).

## Scope boundaries

This release does not test tool implementations, observe Copilot traffic, predict which instructions another host applied, measure model accuracy, discover servers, generate API mocks, or deploy infrastructure. Live provider evaluation is not available. No future feature or delivery date is promised by this package.

## Development and maintenance

ToolCall Lens is maintained by Mohammad Khalid Anwar, representing [OmniX Labs](https://omnixlabs.org/).

Use the [public issue tracker](https://github.com/OmnixLabsOrg/ToolCall-Lens/issues) for problems or feedback. Include the extension version, VS Code version, operating system, and sanitized reproduction steps. GitHub issues are public: do not post credentials, confidential catalogs, or unreviewed reports. The repository hosts documentation and release assets, not the extension source.

## License

MIT, copyright 2026 Mohammad Khalid Anwar. The full license is bundled with the extension. Private distribution does not remove the reuse and redistribution permissions granted by MIT.
