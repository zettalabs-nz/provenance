# Digital-Twins (EDDIE): CI check for copyright notices, and the missing notices

- Upstream: https://github.com/GeospatialResearch/Digital-Twins (AGPL-3.0)
- Contribution: issue https://github.com/GeospatialResearch/Digital-Twins/issues/372 (offered on 2026-12-04; the maintainers welcomed a pull request against `master` on 2026-12-15); pull request https://github.com/GeospatialResearch/Digital-Twins/pull/527 (opened 2026-12-18) from branch `372-add-linting-check-for-copyright-notices` of https://github.com/zettalabs-nz/Digital-Twins; status as of 2026-12-18: open
- Kind: non-trivial

## The problem

Issue #372 asks for a two-step check: every source file carries the project's copyright notice, and every file changed in a pull request has a notice whose year range ends in the current year. An earlier attempt with flake8-copyright stopped because that plugin only reads Python files and cannot tell which files a pull request changed. On `master` at commit 4a21683, nine source files had no notice: the four workflows, three entrypoint scripts, `terriajs/Dockerfile` and `src/eddie/geoserver/templates/__init__.py`.

## The change

A standard-library script, `.github/scripts/check_copyright_notices.py`, run by a new workflow, `check-copyright-notices.yml`, with read-only permissions and no kept checkout token. Step 1 checks every tracked Python, YAML, shell and Dockerfile source outside `autodoc/` and `docs/` for a notice in the project's form; step 2, on pull requests, checks that changed files end their range in the current year, taken in New Zealand time. The same commit adds the notice to the nine files, each range starting in the year the file was first committed, so the job starts green. The new script and workflow carry the institute's notice, as the maintainers asked.

## Verification

- A local test script (22 cases, macOS arm64, Python 3.12): a missing notice, a malformed notice, a reversed range, a stale year, the New Year in New Zealand time and in UTC, Windows line endings, a file name with non-ASCII characters, missing time zone data, and a depth-2 clone of a merge commit as the workflow checks it out. All 22 pass.
- GitHub Actions on the fork, 2026-12-18, before the pull request was opened: step 1 reported 0 of 53 files failing and step 2 0 of 11 (https://github.com/zettalabs-nz/Digital-Twins/actions/runs/50265324388).
- On the upstream trees: `master` 9 of 51 files fail; the branch 0 of 53, and 0 of 11 on its own changes; the `v5-integration` branch 17 of 90 (the nine plus eight new test files, offered as a separate pull request).

## Dead ends

- flake8-copyright, as above.
- Fetching the full history in CI was replaced by a two-commit fetch, which is all the changed-files step needs on a pull request.

## How it was made

Made with Claude Code (Anthropic), under the direction of the person who posted it. Separate review passes, run independently of the build (cold reads of the texts, two adversarial reviews and three evidence checks), tried to break the change and the texts before posting.

## What this record leaves out

This record summarises how the change was made and checked; internal working notes and drafts are not published.

---
Licence: CC BY 4.0 (see LICENSE.md). Code and diffs quoted here keep their original licences. How this work is done: ../HOW.md
