***
This Style Guide is currently still in draft. 
***
# Repository Style Guide
This is a rough "style guide" on how git & GitHub should be used on this project.

## Basics
### Issues
GitHub provides an "issues" section for a repository. This section will be used more as a general "ticket system". There will be bug/issue tickets but also work items not related to problems.

Issues/Work Items should be created for all pieces of work, and referenced in all related commits/branches/PRs etc.

### Projects
All issues & work items are tracked on the main repository board and are moved across as they are worked on (via automation or manually).

### Branches
I've decided to adopt a very loose version of [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The [master branch](https://github.com/Ben-Ryder/rcl/tree/master) will be the stable release branch and the [develop branch](https://github.com/Ben-Ryder/rcl/tree/develop) will be used for development. Most of the work should take places on 'feature branches' that branch from `develop` and are linked to an issue or work item.

Pull Requests should be [made on Github](https://github.com/Ben-Ryder/rcl/pulls) to merge feature branches into `develop` and when merging `develop` into `master`. Nearly all merges into `master` should be releases and tagged accordingly.

## Naming Conventions
GitHub offers multiple ways to achieve [autolinked references](https://help.github.com/en/github/writing-on-github/autolinked-references-and-urls) but I've chosen `GH-<reference>` over `#<reference>` as '#' cannot be used in branch names and has caused me issues in commit messages before when using `git commit --amend` due to "#" being vim's default comment character.

### Branches
Feature branches should always reference an issue/work item and use the format `GH-<reference>_short-description`.  
**If there's no GitHub issue/work item create one** as it helps manage the work and is great for history. 

### Commits
All commits should be linked to a GitHub issue using the message format `GH-<reference>: concise commit message to describe edits.` This is useful to give extra context to the commit and means it will appear on relevant issues etc.

### Pull Requests
All pull requests where possible should follow a similar format to commit messages: `GH-<reference>: title describing the desired changes.`

### Releases
I am following the [semantic versioning](https://semver.org/) system for releases in the format `v<major>.<minor>.<patch>`.  

All release tags should reference commits on `master` and directly correspond to the release on PyPi.  
A develop/testing release is possible and `-dev`/`-test` should be added to the tag.

