# Contents
- Git Structure
- Git Organization and Management
- Branching Strategy
- Code Quality Badges

# Git Structure
We have made use of a mono repo.

# Git Organization and Management
Git organization and management is done using the GitHub project boards.
- [Code Board](https://github.com/orgs/COS301-SE-2023/projects/22/views/1)
- [Administration and Documentation Board](https://github.com/orgs/COS301-SE-2023/projects/23)


# Branching Strategy
Git Flow Workflow simplifies parallel development because it isolates the new development from the released project. You can work on any project version. The new development is done in feature branches so it is merged back when the developer is satisfied with the code.

![Git Flow Strategy](https://user-images.githubusercontent.com/104761039/240230118-3330882e-48f7-4926-be46-54474fc50a35.png)

## main (or master) branch
This branch should only contain deployable code
## develop branch
This is the branch that you will do big development changes
## Feature Branching
When you want to add a feature to the app you will do so from the develop branch
using the following commands:
## Release Branching
When your applications features are done and is ready to release a first or new
version you will do so from the develop branch using the following commands:
## Bugfix Branching
When you have an application version in the release branch, if there are any bugs in
the application you will branch off from the release branch.
## Hotfix Branching
When you have a major issue (bug, security, etc.) in the main branch that needs to
be fixed you will create a hotfix branch off main.
## Support Branching
When you want maintain multiple versions of your application you will create a
support branch to create a copy of the old version before releasing a new version
into main, this can be done by using the following commands:

# Code Quality Badges
[![GitHub Repo Size in Bytes](https://img.shields.io/github/languages/code-size/COS301-SE-2023/AI-Generated-Children-s-Stories)](https://github.com/COS301-SE-2023/AI-Generated-Children-s-Stories)

[![GitHub Commit Activity](https://img.shields.io/github/commit-activity/w/COS301-SE-2023/AI-Generated-Children-s-Stories)](https://github.com/COS301-SE-2023/AI-Generated-Children-s-Stories)

[![codecov](https://codecov.io/gh/COS301-SE-2023/AI-Generated-Children-s-Stories/branch/frontend-dev/graph/badge.svg?token=E5XAZ3LOGP)](https://codecov.io/gh/COS301-SE-2023/AI-Generated-Children-s-Stories)

[![Open Issues](https://img.shields.io/github/issues/COS301-SE-2023/AI-Generated-Children-s-Stories.svg?style=flat-square)](https://github.com/COS301-SE-2023/AI-Generated-Children-s-Stories/issues)

[![Closed Issues](https://img.shields.io/github/issues-closed/COS301-SE-2023/AI-Generated-Children-s-Stories.svg?style=flat-square)](https://github.com/COS301-SE-2023/AI-Generated-Children-s-Stories/issues?q=is%3Aissue+is%3Aclosed)

[![Uptime Robot status](https://img.shields.io/uptimerobot/ratio/7/m794371847-738190ed660788defde4f595?style=flat-square)](https://img.shields.io/uptimerobot/ratio/7/m794371847-738190ed660788defde4f595)

![example workflow](https://github.com/COS301-SE-2023/AI-Generated-Children-s-Stories/actions/workflows/Workflow.yaml/badge.svg)
