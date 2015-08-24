# Beginner's Guide

## <a name="project">About the project</a>

The [[TypeCobol|https://github.com/TypeCobolTeam/TypeCobol]] project is owned by the organization [[TypeCobol Team|https://github.com/TypeCobolTeam]]. Members of the [[Taskforce|https://github.com/orgs/TypeCobolTeam/teams/taskforce]] can freely commit, push and merge, but only [[Owners|https://github.com/orgs/TypeCobolTeam/teams/owners]] can directly act on the organization settings, on teams (_ie._ add or remove members) or on repositories (_ie._ create and delete repositories).
Everybody can create [[issues|https://github.com/TypeCobolTeam/TypeCobol/issues]], but people who do not belong to the TypeCobol Team should only create issues with the _proposal_ label. People who do not belong [[cannot be assigned any issue|https://help.github.com/articles/permission-levels-for-an-organization-repository]], either.

## <a name="github">About Github</a>

Github pretty much takes you by the hand so you won't feel too lost during your first few days of use.

In addition to [[Github's bootcamp|https://help.github.com/categories/bootcamp/]] (you get it on your profile page), here is an additional [[useful link|https://guides.github.com/activities/hello-world/]].
* You shouldn't need to **Create a repository**, so you can forget about this section.
* Feel free to **Open an issue** when you deem it necessary. Tag your issue whith the existing labels as much as possible. An issue should ne closed only if the task is done, meaning :
 1. There's a commit that fixes the issue
 2. Unit tests are written and committed, so the issue won't happen again ([see below](#tests))
Know that you can reference other github users in an issue with `@<pseudonym>`. The referenced user will be notified, allowing you to "poke" him/her and get his/her attention on a specific subject.
* Git branch creation is easy and lightweight, so **Create a branch** for each focused but ongoing development (more than a few commits or more than a day worth of work).
* **Commit** early, **Commit** often. Make your commits as atomic as possible. Branching is your friend for bigger scopes features/bugs. If your commits are related to an already created issue (and they _should_ be!), mention the issue in your commit comment, so your commit and the issue are intervined together. This can be done using the following syntax `issue #<issue number>: <your comment>`, and makes backtracking a lot easier.
* Github users foreign to the TypeCobolTeam [[organization|https://github.com/blog/674-introducing-organizations]] and interested by contributing to the TypeCobol project have to use **Pull Requests** ([see below](#requests)).
* On the other hand, TypeCobol Team members can commit and push their work directly on the repository.

### Notifications

* If you wanna know about everything happening on a repository, [[watch|https://help.github.com/articles/watching-repositories/]] this repository.
* If you just wanna know about what directly concerns you, [[star|https://github.com/blog/1204-notifications-stars]] this repository.

## <a name="requests">About Pull Requests</a>

Github users foreign to the TypeCobolTeam [[organization|https://github.com/blog/674-introducing-organizations]] and interested by contributing to the TypeCobol project have to use pull requests :

1. Create an issue describing what they want to do, labelling this issue with the _proposal_ label. Discussion ensue. If accepted by the TypeCobol Team, the issue gets the _enhancement_ label.
2. [[Fork|https://help.github.com/articles/fork-a-repo/]] the TypeCobol Repository
3. Hack the code as desired.
4. **Open a Pull Request** when the job is done. The pull request will be analyzed by TypeCobol Team members. When the Pull Request is good, a TypeCobol Team member will **Merge Pull Request**.

## <a name="tests">About tests</a>

For a feature to be finished or a bug to be fixed, sufficient unit tests must be written. No issue shall be closed if the unit tests are not written.

Concerning writing of COBOL syntax specific tests, take a look at [[this page|https://github.com/TypeCobolTeam/TypeCobol/wiki/Grammar-validation-by-unit-tests]].

To participate to, or simply to have an idea of the COBOL syntax implementation progression, take a look at [[this page|https://github.com/TypeCobolTeam/TypeCobol/wiki/Statements-priority-of-implementation]].