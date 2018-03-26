# Git commit rules

## In a nutshell
- A commit must not fail a build. Most important!
- It should be made of one logical unit of change - whether a single line/character or a whole file/class with corresponding changes in other parts of code, still following #1.
   - It shouldn't have any value if done partly
- What is a logical unit of change? In terms of git, if you can specify the changes in the commit message in least number of characters, in one sentence (without ANDs of-course), and you can not break that description further into smaller units, that I call one unit.
- Commit message is composed of:
  - A title whose pattern is "Issue `#xxx`, `Verb` `title`".
    - The title should not exceed 80 characters. Any more elaboration should be part of the description.
    - `#xxx` : Is the reference to an issue
    - `Verb` : Use infinitive verbs like Fix, Merge, ... Instead of Fixed, Merged.
    - `title` : description of the commit. No `.` at the end
  - A blank line followed by a description (optional)
- It shouldn't contain a lot of diff noise (whitespace and style changes, unless the commit is specific for that)
- A commit must always be linked to an issue (except cases in following item)
- Use separate commit with no associated Issue for:
  - Code reformatting
  - Remove dead code
  - Fix typo



## How to write commit messages:
- Separate title from body with a blank line
  - Always leave the second line blank.
- Limit the title line to 50 characters
- Capitalize the title line
- Do not end the title line with a period
- Use the imperative mood in the title line
  - Write the summary line and description of what you have done in the imperative mode, that is as if you were commanding someone. Start the line with "Fix", "Add", "Change" instead of "Fixed", "Added", "Changed".
- Wrap the body at 72 characters
  - Line break the commit message (to make the commit message readable without having to scroll horizontally in gitk).
- Use the body to explain what and why vs. how




### DON'T
Don't end the summary line with a period - it's a title and titles don't end with a period.
### Tips
If it seems difficult to summarize what your commit does, it may be because it includes several logical changes or bug fixes, and are better split up into several commits using git add -p.


See https://chris.beams.io/posts/git-commit/ for complete explanation. Especially why there rules exists.

## Git tips
- if your file contains changes about different issues, use "git add -p" to split changes into separate commit


# References
## Git commit granularity
https://github.com/trein/dev-best-practices/wiki/Git-Commit-Best-Practices

http://gitforteams.com/resources/commit-granularity.html

https://sethrobertson.github.io/GitBestPractices/


## How to write commit messages
https://chris.beams.io/posts/git-commit/
https://github.com/erlang/otp/wiki/writing-good-commit-messages