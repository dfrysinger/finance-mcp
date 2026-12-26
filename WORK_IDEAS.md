# finance-mcp — Work Ideas / Backlog

Source of candidate improvements tracked by the fork maintainer. Not all will be implemented.

## In progress / recently done

- [x] Fidelity Full View importer (aggregate multi-account CSV) — `src/finance_mcp/importer.py`
- [x] net_worth_history double-counting duplicate balance snapshots — `src/finance_mcp/archive.py`
- [x] Sortable columns on Spending and Transactions tabs — `src/finance_mcp/webui.py`

## Suggested (not yet implemented)

### Web UI

- [ ] Expose current category rules in the Web UI (list rules with pattern/category/priority/is_transfer; add remove toggle)
- [ ] Drill-down from spending summary groups to underlying transactions
- [ ] Export any view/table to CSV from the UI or CLI
- [ ] Accounts tab: show stale-account indicators more prominently
- [ ] Red flags tab: filter/severity controls

### Category rules

- [ ] Document rule priority semantics (lower number wins; defaults: income=20, transfer=10, spending=50-70)
- [ ] Make regex match mode more discoverable in `rules add --help`
- [ ] Preview mode for `rules add` (show which transactions would match before inserting)

### Budget config / envelopes

- [ ] Document the `budget.json` schema in `docs/envelope-budgeting-design.md` (sample file at repo root)
- [ ] Add a `budget init` CLI command that writes a sample `budget.json`
- [ ] Validate that budget envelope account ids actually exist in the archive

### Data integrity

- [ ] Add a `repair` or `reconcile` command to align `cache.json` with `archive.db` when they drift
- [ ] Detect and surface duplicate balance snapshots at sync time (preventive, not just dedupe at read)

### Other

- [ ] Consider contributing fixes upstream (dfrysinger/finance-mcp) — net worth dedup, Full View importer

## Out of scope / explicitly deferred

- Switching to a different SimpleFIN MCP wrapper (finance-mcp's categorization engine + local archive offer more control than thin pass-through alternatives)
