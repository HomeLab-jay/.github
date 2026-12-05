# HomeLab-jay shared CI

One place for the security and test checks that every HomeLab-jay repo runs.

## How it works

- `.github/workflows/org-checks.yml` is a reusable workflow. It detects languages by file presence and runs only the jobs that apply.
- Each repo has one tiny caller file, `.github/workflows/org-checks.yml`, that calls it. The copy to use is `workflow-templates/org-checks.yml` (also offered in the GitHub "New workflow" page as "HomeLab-jay org checks").
- Callers pin the shared workflow by tag: `@org-checks-v1`. After changing the shared workflow, move or add the tag and update callers deliberately.
- This repo is public on purpose: public repos can only call public reusable workflows. It holds no secrets.

## Checks

| Language (detected) | Jobs |
| --- | --- |
| Any | gitleaks over full history, output redacted |
| Python | ruff (repo config if present, otherwise bug-focused rules E4,E7,E9,F,B,ASYNC,PLE), bandit (medium and higher), pip-audit on `requirements*.txt`, pytest |
| Rust | cargo fmt --check, clippy `-D warnings`, cargo test, cargo-audit |
| C/C++ | cppcheck (MISRA addon only if the repo has `misra.json`; this is not a MISRA compliance claim), build and tests (CMake or Make) |

CodeQL runs on public repos through GitHub's own default setup (already enabled, so a second CodeQL workflow is rejected by GitHub). CodeQL and GitHub secret scanning on private repos need paid Advanced Security, so private repos get gitleaks instead.

## Test notes

- pytest exit code 5 (no tests collected) is reported as a warning "TESTS MISSING", not a failure and not invented tests.
- Callers can set `run-tests: false` when test output could print private data (used for `medical-vault`, which runs its own Postgres SIL workflow).
- Jobs fail on real findings; a red check means a finding to triage, not a broken pipeline.

## Why callers and not a ruleset

Org rulesets with a required workflow were checked against the org plan and token; see the Coding Team report of 2026-12-04. Until that is enabled by an org owner, the per-repo caller file is the path.

## Troubleshooting

- "workflow was not found": the repo's Actions access setting must allow it, or this repo must be public.
- pytest cannot import a package: the repo's dependencies are not in `requirements*.txt` or `pyproject.toml` extras `test` or `dev`; add them there.
