# Incident: a re-run replaced two commits on main (16 December 2026)

## What happened

- **09:00Z:** the scheduled run 49758955082 (attempt 1) started from commit `330a0edaf65f930967fcadd046e6cba1890c88d0`. It queried the five domains and pushed two commits:
  - `dadab7d0cb70667945650c95dee2f1e15a51c9ba`, 09:03:03Z, "[watcher] sync data 49758955082"
  - `4e46b98c0ca84f1f2bf29c7f8c4ccbca756d5831`, 09:03:08Z, "[watcher] history index 49758955082"
- **13:41Z:** the repository owner re-ran that run, using GitHub's "Re-run" button, to see what the lookups would return on a second try, after the registry lookup timeouts recorded that morning.
  - GitHub's re-run (attempt 2) starts from the run's original commit, `330a0edaf6`, not from the current `main`. Its checkout step reset to that commit. The log for 13:41:54Z shows `+ 4e46b98c...330a0eda ... -> origin/main (forced update)`.
  - It queried the five domains again and pushed two new commits:
    - `34244c86cdaf868ae261b5e8f8c093a346d8c3e7`, 13:44:21Z, "[watcher] sync data 49758955082"
    - `73c9e084b9ffe09ffe3a63da398d2e699d12dbcd`, 13:44:32Z, "[watcher] history index 49758955082"
- **Why the morning's commits were dropped:** the commit step is configured with `push_options: '--force'`. The push therefore replaced `main` instead of failing. The log for 13:44:30Z shows `+ 4e46b98c...34244c86 HEAD -> main (forced update)`.
- **What `main` looked like after the re-run:** `main` ran from `330a0edaf6` to `34244c86cd` to `73c9e084b9`. The two attempt-1 commits are no longer ancestors of `main`.

## What was not lost

- Both attempt-1 commits still exist on GitHub. They are kept reachable by the tags `preserved/run-49758955082-attempt1-sync-data` and `preserved/run-49758955082-attempt1-history-index`, created by the repository owner on 2026-12-16. Checked at 16:52:56Z: on GitHub each tag points at its commit (`dadab7d0cb` and `4e46b98c0c`).
- A local copy was taken at 2026-12-16 13:54:43Z–13:54:46Z and sealed as a git bundle: the full history plus both attempt-1 commits. `git bundle verify` reports it okay.
- **The two observations of 16 December are different queries:**
  - attempt 1 queried at 09:00:06Z–09:02:20Z
  - attempt 2 queried at 13:42:05Z–13:44:05Z
  - They have the same file paths (`snapshots/2026-12-16/*.json`) because the watcher writes one file per domain per day.
- **No file was changed by hand.** All four commits were made by github-actions[bot].
- **Earlier history is unaffected.** Every commit before `330a0edaf6` is unchanged.

## GitHub records

- Run 49758955082, attempt 1: started 08:59:53Z, conclusion success, head_sha `330a0edaf6`.
- Run 49758955082, attempt 2: started 13:41:41Z, conclusion success, head_sha `330a0edaf6`.
- **Pages runs (dashboard publishing):**

| Run | Started from | Result | Commit now on main? |
|---|---|---|---|
| 49759540568 | `dadab7d0cb` | cancelled | no (tagged) |
| 49759556109 | `4e46b98c0c` | success | no (tagged) |
| 49810999068 | `34244c86cd` | cancelled | yes |
| 49811009622 | `73c9e084b9` | success | yes |

## Change made to prevent a repeat

- In the commit just before this note ("workflow: stop force-pushing the data commit"), `push_options: '--force'` was removed from the "Commit and Push changes" step of `.github/workflows/daily.yml`. A push that isn't a fast-forward now fails instead of overwriting `main`. The "Commit history index" step already pushed without `--force`.
- `add_options: '--force'` was kept. It only lets `git add` include files listed in `.gitignore` and does not affect history.
- Manual runs should be started with "Run workflow" (workflow_dispatch), which starts from the current `main`, not with "Re-run".
