# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** ACS Commvault
- **Repo:** https://github.com/Continuous-GHE/IntegrationFramework (private), folder `ACSCommVault/`
- **Integration branch:** `main`. Code there is not documented until a release contains it.
- **A release is** the head of the source's `CommVault` branch: this product ships from that branch and nothing tags it. Its version is the one the product reports there.
- **Clone:** the automation's own, at `~/src/classic-sources/IntegrationFramework` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
27.0.1
<!-- release-ledger:end -->

## Baseline (2026-12-17)

The automation was installed on 2026-12-17. The repo has no release-notes page, so every release that existed at install is in the ledger.

Nothing released is missing from the release notes.

The pages were **not** re-verified against the latest release at install; the first weekly full
check does that.

**Setup note:** Read from the unmerged CommVault branch of IntegrationFramework, by decision of the docs owner (2026-12-15). The docs repo has one page: a --full or --backfill run writes the pages and a release-notes page from the code. Change to main once the branch merges.

## Upcoming on `main`

Rewritten by each weekly full check: doc-impacting changes on `main` that no release
contains yet. Early warning for writers, not documentation.

*None recorded yet.*

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
