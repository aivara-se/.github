# Repository settings

Every repository in the organisation carries the same baseline, and it is set in two places: the repository's own settings, which decide what the interface offers, and the **Baseline** ruleset, which decides what the default branch accepts. The ruleset is the half nobody steps around. Its bypass list is empty, so no user, team, application or administrator is exempt from it.

The baseline is what a repository is expected to carry in full. A repository whose settings differ is behind the baseline, not an exception to it, and its own Settings ▸ General and Settings ▸ Rules ▸ Rulesets are the live record of what it does.

## Merging

Rebase only: the default branch moves one commit at a time, and a change lands as its own commits.

- Merge commits and squash merges are off, and the ruleset's pull-request rule accepts `rebase` as the only merge method, so the merge box offers **Rebase and merge** and nothing else.
- Linear history is required, so a branch that contains a merge commit is refused instead of being flattened on the way in.
- The head branch is deleted when a pull request merges. Branch off the default branch, keep the branch local to the work, and expect it to be gone afterwards.
- Auto-merge is off: nobody can arm a pull request to merge itself. A pull request lands only when a person merges it, or adds it to the queue, after its required checks pass.
- **Update branch** is off. Rebase your branch on the default branch and force-push your own branch, which is safe on a branch only you work on.

## Merge queue

The default branch requires a merge queue, so a pull request joins the queue rather than merging on its own.

- The queue tests the merged result on a temporary `merge_group` ref and lands the pull request only after the required checks pass there. Two pull requests that each pass alone are refused together instead of breaking the default branch.
- `validate` runs on `merge_group` as well as on the pull request, in every repository's workflow of that name. A workflow that triggers only on `pull_request` reports nothing for the ref, and the queued pull request waits until the check times out instead of merging.
- The queue merges by rebase, so a queued batch still lands as linear history. One entry lands as soon as its checks pass, and the merge limits cap a batch at five entries. A check has sixty minutes before the queue treats it as failed.
- `gh pr merge` enqueues a pull request on a branch that requires the queue: no merge strategy is passed. With auto-merge off, the command enqueues only once the required checks have passed, and fails while they are still running.
- Removing a pull request from the queue is a web action: GitHub CLI cannot take one out of the queue.

## Pull requests

Everything on the default branch arrives through a pull request, and a push straight to that branch is refused.

- One approving review is required, and the author's own approval does not count.
- A commit GitHub cannot attribute to an account needs one approval beyond that. Work pushed under an identity that is not linked to the account it belongs to takes a second review, so link the identity before the push.
- The `validate` check and every organisation validate job are required checks: a pull request merges only when all of them pass for its last commit. A red, running or absent required check blocks the merge.
- Each required check is the job's name, not the workflow file's. A workflow named `validate` runs on every pull request and reports one check per job.
- An organisation job missing from the repository's `validate` workflow never reports its check, so the merge stays blocked until the repository adds it.
- A job that a condition skips reports success and satisfies the check without running. A `paths` filter on the workflow's trigger is not that: the workflow never starts, the check stays pending, and the merge is blocked.
- A branch behind the default branch does not need rebasing before it merges: the queue rebuilds the entry on the latest default branch and runs the check there.
- A review that requests changes blocks the merge until that reviewer approves the pull request, or someone with write access dismisses the review.
- The approval has to cover the last push. A push to the branch dismisses the approvals the change invalidated, and an approval from the person who pushed last does not satisfy the requirement, so push first and ask for review on what will merge.
- Force-pushing the default branch, and deleting it, are refused.
- The ruleset matches the default branch itself (`~DEFAULT_BRANCH`) rather than the name `main`, so the rules follow a rename of it.
- Code-owner review and review-thread resolution are not required.
- The bypass list is empty, so there is no emergency lane: a rule that is wrong is fixed by a pull request against the ruleset.

## Actions

- Actions are enabled, and the workflow token is read-only by default with `can_approve_pull_request_reviews` false: a workflow cannot write to the repository, and it cannot approve a pull request.
- The allowed set is the GitHub-owned actions and the actions of verified creators, plus the single third-party action the organisation pins: `oven-sh/setup-bun@*`. An action outside that set does not run.
- Every repository carries a workflow named `validate`: it is where the repository's checks run, and the name a run is looked for under.

## Features

Issues are on and Discussions are off. Issues are the inbound channel and nothing else: they carry reports from people outside the organisation, and a report is a claim by an unknown author until an agent reproduces it. The lab's own work — findings, ideas, task plans — lives on the `DEV` board at `https://aivara.atlassian.net` and never as an issue, because an issue is public and a plan there tells a reader what is unfinished and where.

The wiki and Projects are off: documents are files under review rather than pages outside it, and a second tracker beside the board would drift from it.

## Security

- Secret scanning runs with push protection: a credential pushed to a repository is refused at the push rather than reported after it.
- Dependabot alerts are on, so a vulnerable dependency is reported, and security updates are on, so its patch arrives as a pull request of its own.

## Reading the settings

Settings ▸ Rules ▸ Rulesets in a repository shows the Baseline ruleset, its rules and its empty bypass list. The same records come from the API, with `<repository>` replaced by its name:

```sh
gh api repos/aivara-se/<repository>/rulesets          # the Baseline ruleset, with its id
gh api repos/aivara-se/<repository>/rulesets/<id>     # its rules, conditions and bypass list
```
