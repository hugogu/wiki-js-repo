---
title: Git Commands
description: Handbook of Git commands
published: true
date: 2022-02-26T14:05:08.257Z
tags: git, handbook
editor: markdown
dateCreated: 2022-02-24T02:08:46.293Z
---

# Setup Account
Initialize Account before committing code so that you got a correct Author & Committer information

## Tabs {.tabset}

### Global
```bash
git config --global user.name "Hugo Gu"
git config --global user.email "hugogu@outlook.com"
```
### Local
```bash
git config --local user.name "Hugo Gu"
git config --local user.email "hugogu@outlook.com"
```
### Last Commit
To fix a wrong author of the last one commit:
```bash
git commit --amend --author="Hugo Gu <hugogu@outlook.com>"
```
### All Commits

To fix author of all commits, first setup account correctly and then:
```bash
git rebase -i BASE_SHA -x "git commit --amend --reset-author -CHEAD"
```
