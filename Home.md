Welcome to the margin wiki!

| Suggestion | Status | Recommendation |
|---|---|---|
| Add Skills | Partially started | `skills/` only contains placeholders. Make this a separate developer-workflow epic, not part of the product epic. |
| Standard PR Template | Already added | `.github/PULL_REQUEST_TEMPLATE.md` exists and is being used. |
| Data storage and data model | Already added | Covered by `docs/ARCHITECTURE.md`, `docs/LOCAL_DATA.md`, and ADR-002. |
| Restore JSON/CSV backup | JSON already added | JSON restore is implemented. CSV should remain export/interoperability-only because it is not lossless. |
| Salary balance “locker” | Not added | Strong candidate for the next product epic. |
| Regression tests and suites | Foundation added | MARGIN-007 created the quality gate. New tests should accompany each new planning feature. |
| Better Actions workflows | Partially added | `local-app-check.yml` and `site-pages.yml` exist. Broad workflow improvements should wait until there is a specific pain point. |

- A space to see how much u invested, and its current value (profit or loss), which when liquidated, updates the total balance dashboard.
- In Add an expense section, details like name and category should be optional, only amount mandatory
- Plan the first release after Epic completion
- Tutorial showing how to use the app, along with starting synthetic values mode
- Add a license
