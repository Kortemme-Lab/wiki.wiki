---
title: Rosetta development with git
permalink: /Rosetta_development_with_git/
---

After creating your local git repository, run this command once to add the labcommon git directory to your remotes:

`git remote add labcommon `[`file:///kortemmelab/shared/git.common`](file:///kortemmelab/shared/git.common)

To push a local branch to the labcommon git server:

`git push labcommon user/branchname`

To pull a local branch from the labcommon git server:

`git pull labcommon user/branchname`