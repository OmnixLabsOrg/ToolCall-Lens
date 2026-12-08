# ToolCall Lens 0.1.2 — quick start

**Offline simulator only:** predetermined responses, no model requests, MCP-server connections, or tool execution. Results are not evidence of model quality. Description-only edits do not change simulated calls; repetitions replay the same fixtures.

## Why use it?

Think of an assistant choosing a department and filling out a request form. ToolCall Lens checks a supplied record of that choice: was it the right department (tool selection), was the form valid (schema), and were the details right for the request (argument assertions)? For example, listing paid invoices is still wrong when the user requested unpaid invoices, even if the request format is valid.

This release replays records you provide; it does not ask a real assistant what to do or call a billing system. Teams can use it to agree on expected behavior and inspect repeatable pass/fail evidence before live testing. The [HTML guide](media/user-guide.html#introduction) includes a non-technical introduction, a customer-support example, and a comparison with manual checks and direct tool testing.

## Install and open

1. Use desktop VS Code 1.96+ and preferably a separate test profile. In Extensions search `@id:MohammadKhalidAnwar.toolcall-lens`, verify publisher **MohammadKhalidAnwar** and version **0.1.2**, select **Install** when available, and reload if requested. If the listing is unavailable, use a trusted release VSIX via **… → Install from VSIX…** and record the fallback; it does not verify Marketplace installation. No API key or runtime package installation is required.
2. Open a local folder you recognize and trust. Restricted Mode and virtual workspaces are unsupported; Windows is the tested platform.
3. Open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS) and run **ToolCall Lens: Try Local Demo**. **ToolCall Lens: Open Studio** returns to the current session.
4. Run **ToolCall Lens: Open User Guide** to open the fixed bundled file in your default browser, or open [the standalone user guide](media/user-guide.html) directly. No hosted URL is needed. The guide includes 14 manual checks and a local checklist download.

**F5 is not the installed extension's launch command.** It starts the configured debugger in a prepared development workspace, potentially opening a separate Extension Development Host. Use the Command Palette for VSIX testing.

## Preserve evidence, then run

1. **Create a project BEFORE running** if you want automatic run persistence. Choose **Create project** (or **ToolCall Lens: Create Evaluation Project**), select a disposable parent without an existing `toolcall-lens` child, review the destination, and confirm.
2. The child contains `tools.baseline.json`, `tools.candidate.json`, `suite.json`, `simulation.json`, and `runs/`. Check the Studio path and click **Validate**.
3. Set **Repetitions** to **1**. Click **Run baseline demo**, review the confirmation, and choose **Run simulation**. In Results expect **2 passed / 3 failed**.
4. Run **Run candidate demo** and confirm. Expect **4 passed / 1 failed**.
5. In Compare, explicitly select this pair: **3 improved / 1 regressed / 1 unchanged**. These differences come from fixtures, not measured description improvements.
6. Expand evidence in Results. The baseline `invoice-filter` selects the right tool and passes schema validation, but `paid` fails the expected `unpaid` semantic assertion. Candidate `create-new` intentionally selects the wrong tool. No-tool cases have schema/assertions **Not evaluated**, not hidden passes.
7. In Results use **Export JSON** or **Export HTML** and confirm the local destination. Both include **all session runs** and compare the **latest baseline and candidate**, regardless of inspection selectors. HTML evidence is standalone and script-free.

## Edit, save, reopen safely

- Catalogs, Cases, and Simulation are separate inputs. Import baseline/candidate/cases replaces an in-memory editor only; importing does not modify its source or regenerate fixtures. Save later writes project destinations, which might coincide with a source you chose.
- Invalid project JSON blocks runs/saves. Malformed JSON inside a fixture's `arguments` string is instead scored as a response failure. A schema-valid value can still fail a semantic assertion.
- **Save project** explicitly writes the four inputs. **Open project** / **ToolCall Lens: Open Evaluation Project** opens the actual `toolcall-lens` folder and saved runs. Run snapshots retain their original inputs; saving edits does not rewrite earlier evidence.
- **Creating a project later does not backfill existing in-memory runs.** Export those before closing or replacing the session. A failed automatic save leaves evidence in memory: export it before leaving. Unsaved work is not guaranteed to survive restart. Loading the demo replaces the session and clears its project association, not the saved project on disk.
- Saves reject unsaved destination documents and detect external input changes. Preserve needed Studio edits, reopen, and reconcile rather than overwriting blindly. The four-file save is **not a batch transaction**; inspect files after a partial failure.
- To try cancellation, use 10 repetitions and click **Cancel run** immediately after confirmation. The demo may finish too quickly; record that as unverified/blocked rather than claiming success. Completed outcomes remain, cancelled attempts have null checks, and affected cases are not comparable. Restore repetitions to 1.
- UI limits: 1–10 repetitions, 20 runs per session/saved project, 50 tools per catalog, 100 cases, and 1 MiB per input/import, plus structural limits. Only a JSON Schema subset is supported. See the [full guide](media/user-guide.html).

## Privacy and manual test notes

Inputs, saved runs, reports, and guide checklist downloads are plaintext. Sanitize prompts, definitions, responses, and notes before sharing. Hashes detect changes, not authenticity. VS Code, other extensions, OS services, and synchronized folders have their own network/privacy behavior. Uninstalling does not remove user-owned projects or reports; see [PRIVACY](PRIVACY.md).

The guide's selections are **manual observations, not automated extension proof**. Its JSON worksheet download is separate from extension-generated run evidence. It uses no browser storage: download notes before refresh/reset/closing, or print the readable guide without scripts.

Report issues in the [public issue tracker](https://github.com/OmnixLabsOrg/ToolCall-Lens/issues) with versions, OS, sanitized reproduction steps, and actual versus expected outcomes. Do not post unreviewed reports, confidential data, or secrets.

MIT licensed. Copyright (c) 2026 Mohammad Khalid Anwar. The full license is bundled with the extension; private distribution does not remove MIT reuse/redistribution permissions.

ToolCall Lens is maintained by Mohammad Khalid Anwar, representing OmniX Labs.
