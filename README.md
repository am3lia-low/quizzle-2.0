# Weekly Personality Quiz

A Claude Code agent writes a new personality quiz every week. You review it as a pull request,
play the preview, and merge to publish it on GitHub Pages.

Site: https://am3lia-low.github.io/quizzle-2.0/

## How a week works

1. A weekly **Routine** (scheduled Claude Code cloud session) runs the `weekly-quiz` skill.
2. The agent takes the next unused topic from `topics.json`, writes `quizzes/<id>/quiz.json` (questions,
   outcomes, scoring) and `quizzes/<id>/style.css` (that quiz's theme).
3. It runs the checks (`scripts/check_quiz.sh <id>`), gets a second opinion from a critic subagent,
   writes `reports/<id>.md`, and opens a PR titled `Quiz <id>: <topic>`.
4. The PR triggers a preview at https://am3lia-low.github.io/quizzle-2.0/preview/<id>/
   (`/preview/` always shows the most recently updated quiz PR).
5. You get an email when the run finishes. Play the preview, read the report, then merge (publish) or
   close (reject; the topic goes back in the queue).

A quiz `<id>` is its ISO week, e.g. `2026-W42`. Extra quizzes in the same week get `2026-W42-2`, `2026-W42-3`, …
(up to `-9`). Each quiz is its own PR with its own preview, so several can wait for review at once.

## Layout

| Path | What | Who edits it |
|---|---|---|
| `quizzes/<id>/quiz.json` | Quiz content and colours | Agent |
| `quizzes/<id>/style.css` | Quiz theme | Agent |
| `reports/<id>.md` | Review report: outcomes, every question, outcome split | Agent (via `report.py`) |
| `topics.json` | Upcoming topics; each quiz PR removes the one it used | Agent removes one; you refill it |
| `engine/` | Quiz engine (`engine.js`), page shell, main page template | You |
| `scripts/` | Checks, simulation, build, playtest, scope guard | You |
| `.github/workflows/` | Deploy on merge, preview on PR (no `pull_request_target`; see below) | You |
| `.claude/skills/weekly-quiz/` | The agent's playbook | You |
| `docs/example-quiz/` | Reference quiz (format example, used for testing) | You |

The agent may only change its quiz's files, its report and `topics.json`. `check_scope.py` enforces this.

## The checks

| Script | Checks |
|---|---|
| `validate.py` | Schema, 5–12 questions, 2–10 outcomes, text lengths, colour contrast, safe CSS |
| `simulate.py` | 10,000 random playthroughs → outcome split; every outcome must be reachable |
| `build.py` | Builds one self-contained HTML file per quiz plus the main page into `_site/` |
| `playtest.mjs` | Headless browser plays the built page to every outcome and replays random paths |
| `report.py` | Writes the report from the simulation output (numbers are never typed by hand) |
| `check_scope.py` | Fails if anything outside this quiz's files changed |
| `remove_topic.py` | Removes one topic from `topics.json` (also fixes `topics.json` merge conflicts) |
| `build_pr_previews.sh` | (CI) Adds a `/preview/<id>/` page for every open quiz PR |

Try it locally with the example quiz:

```sh
mkdir -p quizzes/2026-W41 && cp docs/example-quiz/* quizzes/2026-W41/
scripts/check_quiz.sh 2026-W41      # needs Python 3 and Node with Playwright
open .work/site/2026-W41.html       # single file, works straight from disk
rm -rf quizzes/2026-W41 .work       # clean up
```

## One-time setup

1. Merge this into `main`.
2. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Create the weekly Routine in Claude Code (prompt: `Run the weekly-quiz skill.`), with email notifications on.

## How previews deploy (no `pull_request_target`)

GitHub restricts `pull_request_target`, so no workflow here uses it, and `deploy.yml` fails if one ever does.
Instead, `preview.yml` runs on plain `pull_request`. It deploys nothing; it only starts `deploy.yml` on `main`
(`workflow_dispatch`). That run builds the site from `main` plus a preview of every open quiz PR, and because it
runs on `main`, GitHub Pages accepts it. To rebuild previews by hand: **Actions → Deploy site → Run workflow**, with **Use workflow from: main** (any other branch is refused by GitHub Pages).
For any new workflow that needs to deploy or write, follow the same pattern: a `pull_request` workflow that
dispatches a workflow on `main`.

## Re-running a week

Open the Routine and press **Run now**, or ask Claude in any session, e.g. "run the weekly quiz Routine for
week 2026-W43" or "…and skip this topic". The run stops on its own if that week is already published or
already has an open PR.

## More than one quiz in a week (or a day)

Ask for it in the request, e.g. "run the weekly-quiz skill and make 2 quizzes this week", or
"make another quiz this week". The agent picks the next free IDs (`2026-W42`, `2026-W42-2`, …) and opens one PR
per quiz. To make this the default, put it in the Routine's prompt. To get them on different days, add a
second Routine (e.g. Thursday) whose prompt says "make another quiz this week".

**Merge conflicts are expected here.** Each quiz PR removes its own topic from `topics.json`, so when two are open
at once, merging the first gives the second a conflict in `topics.json`. To fix it, either:

- ask Claude: "fix the topics.json merge conflict on PR #N" (the skill has the steps), or
- run it yourself on the PR's branch:
  `git merge origin/main`, then `python3 scripts/remove_topic.py --quiz <id> --from origin/main`,
  `git add topics.json`, `git commit --no-edit`, and push, or
- use GitHub's **Resolve conflicts** button and delete the conflict markers so that both quizzes' topic lines
  are gone, keeping the commas valid.
