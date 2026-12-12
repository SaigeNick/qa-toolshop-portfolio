# QA Portfolio - Toolshop (Practice Software Testing)

![Playwright tests](https://github.com/SaigeNick/qa-toolshop-portfolio/actions/workflows/playwright.yml/badge.svg)

Manual, API and basic automated testing of **Toolshop**, a demo e-commerce app by Testsmith.
Main testing was done in October 2026 on v2.5 (build 2026-10-11).

| Environment | URL |
|---|---|
| Stable (main target) | https://practicesoftwaretesting.com |
| Buggy version (bug hunting) | https://with-bugs.practicesoftwaretesting.com |
| REST API | https://api.practicesoftwaretesting.com |

## Results in short

- 25-item risk-based checklist: 23 pass, 2 fail
- 5 detailed test cases (boundary values, equivalence partitioning, checkout flow)
- 4 bugs reported and tracked in Jira (KAN-4 to KAN-7)
- Most interesting one, BUG-01: the cart limit of 99 per product can be bypassed by adding the same product twice. I reproduced it in the UI, then in Postman and in SQL, and it is covered by a `test.fixme` in Playwright
- Postman collection: 11 requests, 29 assertions
- Playwright: 4 smoke tests + 1 known-bug test, run on every push with GitHub Actions

## Repository structure

| Path | Content |
|---|---|
| `docs/TEST_PLAN.md` | Scope, risks, environments, entry/exit criteria |
| `docs/CHECKLIST_AND_TESTCASES.md` | Checklist with results and 5 test cases |
| `docs/BUG_REPORTS.md` | 4 bug reports with screenshots and DevTools notes |
| `postman/` | Postman collection for the public API |
| `sql/` | SQLite snapshot built from API data and 8 validation queries |
| `tests/`, `pages/` | Playwright tests (JavaScript) and 2 page objects |
| `.github/workflows/` | CI job for the Playwright tests |

## How to run

UI tests (needs Node.js 18+):

```
npm install
npx playwright install chromium
npm test
```

Expected result: 4 passed, 1 skipped. The skipped one is the `test.fixme` for BUG-01.
While the bug exists it fails with "Received: 198". After a fix, remove `.fixme` and it becomes a regression test.

API collection: import `postman/Toolshop_API.postman_collection.json` into Postman and run it in order, or see `postman/README.md` for newman.

SQL checks: see `sql/README.md`.

## Notes

- The demo is public and shared, so other people change carts, accounts and brands. Tests avoid fixed ids for this reason.
- There is no access to the real database. The SQL part runs on a local copy rebuilt from API responses, details in `docs/TEST_PLAN.md` (section 4).
- Re-checked on 2026-12-12 (build 2026-11-26): BUG-01 and BUG-02 are still reproducible.

## Tools

Chrome DevTools, Postman / newman, SQLite, Playwright, GitHub Actions, Jira.
