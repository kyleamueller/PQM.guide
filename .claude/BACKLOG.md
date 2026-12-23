# PQM.guide Backlog

> This file is the canonical backlog for PQM.guide. Claude will check here first at the start of any session.
> Status: `[ ]` = todo · `[~]` = in progress · `[x]` = done

---

## P2 — High impact, moderate effort

- [x] **GitHub link → direct source file** — The GitHub icon in the bottom-right of each page should link directly to the source MDX file for that page in GitHub (for easy contribution), not just the repo homepage.
- [ ] **Sample tables: surface the M code** — The M code on the sample tables page is too hidden; make it more discoverable/visible. *(Alex)*
- [x] **Add M formatting to the MCP Server** — Enhance the MCP server to enable it to automatically format M code *(Bernat)*

---

- [x] **Re-check Dataflow Gen2 output destinations** — Oct 2026 freshness pass couldn't load the destinations doc; the Sept 2026 Fabric summary mentions "New data destinations (GA)". Verify the list in `power-query-environments.mdx`. *Dec 2026: done. Added PostgreSQL (GA) and Google BigQuery / Amazon S3 (preview) from the destinations doc (updated 2026-11-04). The Fabric what's-new page also lists an Excel workbook destination (Sept 2026) that the destinations doc doesn't show yet; re-check next pass.*

## P3 — Valuable features, more design work

- [ ] **Schema/data view toggle** — Inspired by the Power BI Dataflows UI: add a toggle on sample tables (and/or function pages) to switch between a data view and a schema view (column names, types, icons). Makes the site feel more like it's teaching Power Query end-to-end. *(Alex)*
- [ ] **Revisit `format_m_code` input handling strategy** — v1 relies on `@microsoft/powerquery-formatter` accepting both documents and bare expressions natively. Confirm this holds across real usage; consider an explicit `mode: "document" | "expression"` arg if ambiguity shows up.
- [~] **Enforce canonical M formatting in CI** — Add a pre-commit / CI check that every ` ```powerquery ` block in `src/content/` round-trips unchanged through `formatMCode`. Natural follow-up to the formatter work. *Oct 2026: a syntax check is done (`m-syntax.test.ts`: every block must parse). Full formatting enforcement is on hold: only about half the blocks round-trip today, and the formatter's output is often less readable than the hand-written code (e.g. "long" style puts a short `let … in` on one line). Revisit with "Build our own M formatter".*

---

## P4 — Strategic / needs a decision first

- [x] **Decide what the `fabricNotebooks` compatibility flag means now** — Since Nov 2026, Fabric notebooks can run M through `notebookutils.powerquery.executeQuery` (preview, read-only, Fabric connections + gateway). The flag predates this; decide whether it now means "works through notebookutils.powerquery" and re-audit the `false` flags (connectors that need local files or desktop drivers likely stay `false`). Source: https://learn.microsoft.com/en-us/fabric/data-engineering/notebookutils/notebookutils-power-query *Dec 2026: done. Kyle decided the flag means "works through notebookutils.powerquery". 29 connector pages that work in Dataflows flipped to `true`; the 28 desktop-only or local-driver connectors stay `false`. Microsoft doesn't list supported sources yet, so re-check when it does.*
- [x] **`ManualCredentials` isn't in Microsoft's Web.Contents docs** — `web-contents.mdx` and `api-authentication.mdx` list a `ManualCredentials` option, but the official options list (ApiKeyName, Content, ExcludedFromCacheKey, Headers, IsRetry, ManualStatusHandling, Query, RelativePath, Timeout) doesn't include it. Decide whether to keep it with an "undocumented" note or drop it from the examples. *Dec 2026: done. Kyle chose to keep it with an "undocumented" note on both pages.*

- [x] **TMDL script for sample tables** — In addition to the M/Power Query code, provide a TMDL script so users can load sample tables directly via that path. *(Kerski)*
- [ ] **Autonomous monthly content review** — Replace the current "create a reminder issue" workflow with a Claude Code headless run that automatically researches Microsoft blogs/docs, updates stale content, and opens a PR. The original plan (`.claude/plans/autonomous-content-review.md`) was never committed; recover it from a local checkout or re-plan. Requires adding `ANTHROPIC_API_KEY` to GitHub Actions secrets.
- [ ] **Build our own M formatter** — Replace `@microsoft/powerquery-formatter` with a house formatter for full style control (indent size, line-wrap rules, trailing commas, etc.). The current dependency gets us live fast; a custom formatter would let us match site conventions exactly and enable lint-level rules.
- [ ] **Explore additional MCP tools leveraging site context (e.g. M Best Practices Analyzer)** — With the parser now wired up, we have an AST we can walk. Candidate: a BPA-style `analyze_m_code` tool that flags anti-patterns (missing type annotations, non-folding steps, hardcoded file paths, `Table.Buffer` misuse, etc.) and returns rule explanations sourced from pqm.guide concepts/patterns. Tabular Editor's BPA rule-authoring model is a useful reference.
