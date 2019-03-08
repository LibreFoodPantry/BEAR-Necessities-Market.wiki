Basic Workflow
--------------

We follow a workflow similar to [The GitHub Flow](https://guides.github.com/introduction/flow/). For more details for each of the steps below, take a look at this [contribution workflow](https://github.com/foss2serve/github-workflow-activity/blob/master/activity/contribution-workflow.md).

When you first start working on this project:

1. Fork, clone, and set upstream remote.
2. If you are working in a team, add team members as contributors to the fork.

For each issue you work on:

1. Find and claim an issue.
2. Update master with upstream.
3. Create an issue branch off of master; create a draft pull request (PR) from it back to master in upstream and link the issue with the PR by mentioning the issue number in the PR.
4. Work on the branch and push often.
5. When you are ready for a review, request a review on your PR.
6. Work with the maintainers to accept and merge your PR.
7. Update master with upstream (which now has your work), and delete your branch.

Some do's and don'ts
--------------------

- *Do not* rebase or force a push.
- *Do* use merge and revert.
- *Do* use [`co-authored-by` in your commit messages](https://help.github.com/en/articles/creating-a-commit-with-multiple-authors) to attribute a commit to multiple authors.
- *Do* write [good commit messages](https://code.likeagirl.io/useful-tips-for-writing-better-git-commit-messages-808770609503).
- *Do not* commit or push to master.
- *Do* [protect master](https://help.github.com/en/articles/configuring-protected-branches).
- *Do* work on a branches, not master.
- *Do* create new branches off of master.
- *Do* update master with upstream before creating a new branch.
- *Do* create PRs early so that others can track your work.
- *Do* pull before you push.
- *Do* use projects in your fork's to organize and coordinate if you are working in a team.
