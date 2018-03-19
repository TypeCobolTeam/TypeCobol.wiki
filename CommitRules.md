# Git commit rules
- A commit must not fail a build. Most important!
- It should be made of one logical unit of change - whether a single line/character or a whole file/class with corresponding changes in other parts of code, still following #1.
- What is a logical unit of change? In terms of git, if you can specify the changes in the commit message in least number of characters, in one sentence (without ANDs of-course), and you can not break that description further into smaller units, that I call one unit.
- Commit message should clearly specify the essence of the commit.
  - Use infinitive verbs like Fix, Merge, ... Instead of Fixed, Merged.
- Commit message should be small, typically no greater than 80 chars. Any more elaboration should be part of the description.

- separate code reformatting into specific commit
- A commit must always be linked to an issue, exceptions are:
   - Code reformatting
   - Typo correction

# References
## Git commit granularity
https://github.com/trein/dev-best-practices/wiki/Git-Commit-Best-Practices

http://gitforteams.com/resources/commit-granularity.html

https://sethrobertson.github.io/GitBestPractices/


## How to write commit messages
https://chris.beams.io/posts/git-commit/
