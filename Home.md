Welcome to the margin wiki!

# Next Work and Idea Triage

## Updated idea triage

| Suggestion / item | Status after v0.2.0 | Recommendation / linked work |
| --- | --- | --- |
| Add Skills | Ready to implement | Promote from placeholder status into EPIC-004: preflight, PR, issue-management, and release skills. |
| Standard PR Template | Complete and operational | Keep `.github/PULL_REQUEST_TEMPLATE.md` as the contract; integrate it with the PR skill. |
| Data storage and data model | Complete in v0.1.0 and extended compatibly in v0.2.0 | Maintenance only. Future changes require a separate issue and backward-compatibility review. |
| Restore JSON/CSV backup | JSON complete; CSV restore deferred | Keep JSON as the lossless restore format. Design CSV restore only in a future interoperability epic. |
| Salary balance locker | Complete in v0.1.0 and verified in v0.2.0 | Preserve current reserve and month-end semantics. Recurring commitment expansion remains future work. |
| Regression tests and suites | v0.2 suite complete; CI enforcement gap ready | Add the missing UI test gate and workflow regression coverage in EPIC-004. |
| Better Actions workflows | Ready now, P0 | Harden `local-app-check.yml` and `site-pages.yml`; add workflow validation and release verification. |
| Safe ledger correction | Complete in v0.2.0 | Delivered through #39, #40, and #44. Maintain through regression tests only. |
| Transaction history filters and period summaries | Complete in v0.2.0 | Delivered through #41; no further work in EPIC-004. |
| Investment space, value, profit/loss, liquidation | Deferred | Create a later investment epic after defining cost basis, valuation sources, realized/unrealized performance, and liquidation rules. |
| Optional expense name and category | Complete in v0.2.0 | Delivered through #42, including debit/credit direction and uncategorized behavior. |
| Plan the first release | Complete | v0.1.0 was released on 2026-08-26. v0.2.0 was released on 2026-09-02 from merged PR #51. |
| Tutorial with synthetic values | Complete in v0.2.0 | Delivered through #43 with persistent guide state and isolated read-only demo mode. |
| Add a license | Complete | PolyForm Noncommercial License 1.0.0 remains the active license. |
| PR preflight and failure-correction guidance | Ready to implement | Add to `SKILLS/preflight/SKILL.md` and document standard recovery steps. |
| Headless browser smoke tests | Ready as P1 | Add a small stable smoke suite in EPIC-004; retain deterministic unit and service tests as the core gate. |
| Dependency and security automation | Ready as P2 | Add workflow/dependency checks after the main CI contract is stable. |

## Explicitly deferred

EPIC-004 should not include:

- New finance features.
- Investment valuation.
- Bank integrations or hosted data.
- Recurring transaction automation.
- Broad analytics or charts.
- CSV lossless restore.
- Automatic release publication.
- Automatic merging or workflow-driven data mutation.
- Desktop packaging or a new deployment boundary.

- Transactions at the bottom of the overview page are not updating. Still stuck on the goddamn atomic wrap and caramel iced latte.