# Milestone
Each release is associated with a milestone.
Before creating a release, make sure that all issues of the milestone are closed. Otherwise move them to another milestone.

Close the milestone once the tag has been made.

# How to create a release from the master
We follow the guideline described here:
http://nvie.com/posts/a-successful-git-branching-model/
which means a release is a tag on the master.

The tag must specify what is new and what have been fixed in the associated milestone. You can use this MarkDown template to describe the tag:
```
**A short description to explain the main goal of this release**

# New
- Description of issue (#IssueNumber)

# Fixed
- Description of issue (#IssueNumber)

```

When you create a tag on the master. AppVeyor will detect and make a special build:
 - Compile and run tests
 - Package the solution: a zip for the configuration `Release` and one zip for the configuration `EI_Release`
 - Package the sour code

** Warning AppVeyor will erase the description of the release, so you have to put it again after the build is complete.**
** Always put the description before creating the release (even if AppVeyor will delete it), because a mail is sent to all users watching the project with the description of the release.**

# Creating a release from a branch
If the commits are not present on the master, you must first create a Pull Request (PR) from the branch.
In the PR, you can already use the same description of the release (same template as above), so you just have to copy/paste the description when you tag.