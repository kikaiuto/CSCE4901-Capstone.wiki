Written Saturday 2026-11-28. The advisor meeting is Monday 2026-11-30. Sprint 3 artifacts are due **Thursday 2026-12-03, 11:59pm**, and there is no catch-up window after that.

**Status 2026-11-30:** steps 1 and 2 are done; Sprint 2 is up as PR #32. Step 4 is partly done in PR #33, but `/health` turned out to be a snapshot with no history, so the chart's line still comes from a fixture. See [[Sprint 3 API Notes]] for which tasks have an endpoint.

## Today, in order

### 1. Commit the readiness files (15 min)

On `feat/sprint2-wiring`, these are written but not committed: `AGENTS.md`, `GEMINI.md`, `CLAUDE.md` (now a one-line import of `AGENTS.md`), `README.md`, and `docs/sponsor-access-readiness.md`.

```sh
git add AGENTS.md GEMINI.md CLAUDE.md README.md docs/sponsor-access-readiness.md
git commit -m "Add AGENTS.md for Codex and Gemini, and the sponsor access readiness doc"
```

### 2. Get Sprint 2 onto `main` (1–2 h). Most important.

PRs #24 and #25 were stacked, and each merged into its base branch instead of into `main`. Only #23 reached `main`. That leaves 14 commits of Sprint 2 frontend work off `main`: the manifest router, the data hooks, real sign-in, and the products, people, and accounts screens. The Sprint 3 grade needs the traceability matrix to cite real commits on `main`.

```sh
git fetch origin
git merge origin/main
```

Three files will conflict, all backend files teammates changed in PR #29 (the inventory health API):

- `backend/app/addons/inventory/router.py`
- `backend/app/addons/inventory/service.py`
- `backend/tests/integration/test_seed.py`

Keep both sides: their health endpoint and your changes. Then:

```sh
make test && make lint
git push
gh pr create --base main --title "Sprint 2 frontend: routing, data hooks, wired screens"
```

Ask whoever wrote PR #29 to review the conflict resolution.

### 3. Prep for Monday's meeting (30 min)

- Read [[Sponsor Access Readiness]] end to end.
- Open a Gemini CLI session in the repo and confirm it loads the rules from `AGENTS.md` through `GEMINI.md`.
- Check Google's current Gemini API terms on whether free-tier content is used for training (advisor question 1).
- Bring the five advisor questions at the bottom of the readiness page.

### 4. Start the S-05 product chart (2–3 h, if there is time)

Tasks S3-INV-01 and S3-INV-02. `ProductScreen.tsx` already reads the product from the catalog, but the chart and ledger still come from `fixtures/stock`. Switch them to `GET /products/{id}/health`, which came from PR #29. Draw:

- the stock line
- the safety-stock line
- the forecast band

Use the shared chart layer, with no second y-axis.

## Rest of the week

| When | What |
| --- | --- |
| Mon 11/30 | Advisor meeting. Record the answers on the readiness page. |
| Mon–Tue | Finish the S-05 chart. If there is time, start S-02 Home on `GET /dashboard/inventory`. |
| Tue | S3-DOC-01/02: your own traceability rows and design rationale section, including what changed since rev 0.3 (about 2 h). |
| Wed | Demo rehearsal with the team (S3-DOC-04), then bug triage. |
| Thu 12/3 | S3-WRAP: Sprint 3 artifacts, Trello board current, peer eval. Due 11:59pm. |
| Tue 12/8 | Team Reflection Report. |

## If you run short

From the sprint board's carry list, drop these in this order:

1. Fixed questions on S-08 instead of free-form ones
2. A flat reorder line instead of the forecast band
3. Receivables aging
4. The bulk action bar
5. Export

Never drop the tenant-leak suite, the `post_entry` balance check, the append-only ledger, or stock row locking.
