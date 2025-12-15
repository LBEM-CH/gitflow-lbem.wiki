# git-flow (LBEM Edition)

git-flow LBEM Edition is a fork of [gitflow-cjs](https://github.com/CJ-Systems/gitflow-cjs) maintained by [LBEM (Laboratory of Biological Electron Microscopy)](https://github.com/LBEM-CH) that adds additional features for improved workflow integration.

# Why LBEM Edition?

The LBEM Edition adds several productivity features on top of gitflow-cjs:

* **Sync command** - Synchronize your feature/bugfix branch with updates from the base branch (inspired by git-town)
* **Sync prune** - Automatically clean up stale local branches whose remote tracking branches have been deleted
* **Propose command** - Create pull/merge requests directly from the command line
* **PR alias** - Use `git flow feature pr` as shorthand for `git flow feature propose`
* **Draft PRs** - Create draft pull requests with `--draft` flag or configure as default
* **PR assignees/reviewers** - Set assignees and reviewers with `--assignee` and `--reviewer` flags
* **PR labels** - Add labels with `--label` flag or auto-label based on branch type
* **GitHub/GitLab releases** - Create releases automatically with `--create-release` on finish
* **Configurable finish mode** - Choose between classic merge, propose PR, or ask each time
* **Team configuration file** - Share git-flow settings via a `.gitflow` file in your repository
* **GitHub-merge detection** - Safely finish branches that were merged via GitHub/GitLab web UI

# What is git-flow?
git-flow is a collection of Git extensions to provide high-level 
repository operations for Vincent Driessen's [branching model](https://nvie.com/posts/a-successful-git-branching-model/).  
The LBEM Edition is based on the CJS Edition, which is an updated fork of the AVH Edition. The AVH Edition adds more functionality to the existing git-flow and several of 
the internal commands have been rewritten to speed up the software. 

## Installing git-flow

* [Linux](https://github.com/LBEM-CH/gitflow-lbem/wiki/Installing-on-Linux,-Unix,-etc.) (and Unix, etc.)
* [BSD](https://github.com/LBEM-CH/gitflow-lbem/wiki/Installing-on-BSD-systems)
* [Mac OS X](https://github.com/LBEM-CH/gitflow-lbem/wiki/Installing-on-Mac-OS-X)
* [Manual installation](https://github.com/LBEM-CH/gitflow-lbem/wiki/Installing-manually)
* [Windows](https://github.com/LBEM-CH/gitflow-lbem/wiki/Installing-on-Windows)

## Reference
* [General](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-General) An overview of general commands, like shortcuts.
* [git flow init](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-init)
* [git flow feature](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-feature)
* [git flow bugfix](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-bugfix)
* [git flow release](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-release)
* [git flow hotfix](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-hotfix)
* [git flow support](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-support)
* [git flow version](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-version)
* [git flow config](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-git-flow-config)
* [Configuration](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-Configuration)
* [Hooks and Filters](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reference:-Hooks-and-Filters)

## Frequently Asked Questions
Visit the [FAQ Page](https://github.com/LBEM-CH/gitflow-lbem/wiki/FAQ).

## Contributing

### For LBEM Edition Features

If you're contributing features specific to the LBEM Edition (sync, propose, finish modes, .gitflow config, etc.):

* Please fork and clone [gitflow-lbem](https://github.com/LBEM-CH/gitflow-lbem)
* Create a feature branch: `git flow feature start <feature-name>`
* Make your changes and commit them
* Push your feature branch to your fork
* Submit a pull request to [LBEM-CH/gitflow-lbem](https://github.com/LBEM-CH/gitflow-lbem)

### For Upstream CJS/AVH Issues

If submitting a pull request addressing an issue with the upstream gitflow-cjs or gitflow-avh:

* For CJS issues: [CJ-Systems/gitflow-cjs](https://github.com/CJ-Systems/gitflow-cjs) - See their [contributing guidelines](https://github.com/CJ-Systems/gitflow-cjs/wiki#contributing)
* For AVH issues: [petervanderdoes/gitflow-avh](https://github.com/petervanderdoes/gitflow-avh) - **Note:** This repository is unmaintained and archived since June 2023

### How to submit a pull request

For any new PRs you can use one of the keywords from [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) to automatically close the related issue.

### Guidelines
We have set up some simple guidelines and policies to keep things simple and 
streamlined.
* [Reporting issues/new features](https://github.com/LBEM-CH/gitflow-lbem/wiki/Reporting-issues-new-features)
* [Coding guidelines](https://github.com/LBEM-CH/gitflow-lbem/wiki/Coding-guidelines)

[https://github.com/LBEM-CH/gitflow-lbem]: https://github.com/LBEM-CH/gitflow-lbem
