# Reference: General
This is an overview of general commands

### git flow finish - Finish the branch you are currently on.

#### Description
 This is a shortcut to finish the bugfix/feature/hotfix/release branch you are 
 currently on. It will take all the same options as the full command to finish 
 the branch.
 
 For example: If you are on a feature branch named New1 `git flow finish -S` will 
 do the same as `git flow feature finish -S New1`

---
### git flow delete - Delete the branch you are currently on.

#### Description
 This is a shortcut to delete the bugfix/feature/hotfix/release branch you are 
 currently on. It will take all the same options as the full command to delete 
 the branch.
 
 For example: If you are on a feature branch named New1 `git flow delete -r` will 
 do the same as `git flow feature delete -r New1`

---
### git flow publish - Publish the branch you are currently on.

#### Description
 This is a shortcut to publish the bugfix/feature/hotfix/release branch you 
 are currently on.
 
 For example: If you are on a feature branch named New1 `git flow publish` will 
 do the same as `git flow feature publish New1`

---
### git flow rebase - Rebase the branch you are currently on.

#### Description
 This is a shortcut to rebase the bugfix/feature/hotfix/release/support branch you 
 are currently on.
 
 For example: If you are on a feature branch named New1 `git flow rebase -p` will 
 do the same as `git flow feature rebase -p New1`

---
### git flow sync - Sync the branch you are currently on. (LBEM Edition)

#### Description
 This is a shortcut to sync the bugfix/feature/release/hotfix branch you are currently on.
 Syncing updates your branch with the latest changes from the base branch.
 
 For feature/bugfix branches on develop, use `--prune` to clean up stale local branches
 whose remote tracking branches have been deleted (e.g., merged via GitHub PR).
 
 For develop or main branches, sync just fetches and pulls the latest changes.
 
 For example: If you are on a feature branch named New1 `git flow sync --prune` will 
 do the same as `git flow feature sync --prune New1`

---
### git flow propose - Propose the branch you are currently on. (LBEM Edition)

Alias: `git flow pr`

#### Description
 This is a shortcut to propose the bugfix/feature branch you are currently on as a
 pull/merge request. This publishes your branch and creates a PR using the 
 appropriate CLI tool (gh/glab) or opens the PR creation URL in your browser.
 
 Use `-d` for draft PRs, `-a` for assignees, `-R` for reviewers, and `-l` for labels.
 
 For example: If you are on a feature branch named New1 `git flow propose -d` will 
 do the same as `git flow feature propose -d New1`

