As described by the following 3 project [[milestones|https://github.com/TypeCobolTeam/TypeCobol/milestones]] :
* [[High priority statements|https://github.com/TypeCobolTeam/TypeCobol/milestones/Statements:%20high%20priority]]
 * [[Arithmetic statements|https://github.com/TypeCobolTeam/TypeCobol/milestones/Arithmetic%20statements]]
 * [[File statements|https://github.com/TypeCobolTeam/TypeCobol/milestones/File%20Statements]]
* [[Average priority statements|https://github.com/TypeCobolTeam/TypeCobol/milestones/Statements:%20average%20priority]]
* [[Low priority statements|https://github.com/TypeCobolTeam/TypeCobol/milestones/Statements:%20low%20priority]]

Don't be fooled by the fact that some milestones are at 100% completion : for now, the issue for a specific statement is created only when the implementation of this statement has begun. So take a look at the specific list of open/closed issues for each milestone before celebrating its completion !

Feel free to commit some unit tests about syntax recognition (like [this](https://github.com/TypeCobolTeam/TypeCobol/commit/7d2dfee5ce1a744ff3ad64105d3ddf63d12d9a99)) even before it is implemented, but please create the appropriate issue (if it isn't already created), and link the issue to the appropriate milestone ! This will better allow progress tracking.

#### To make things clear :

* If a rule implementation has not begun, its issue does not exist or has the label **To Analyze**.
* If a rule is implemented, but not tested, or tests coverage is not sufficient, its issue has the label **To Test**.
* If the tests for a rule exist, but if it is yet not implemented (test don't "pass" when run), its issue has the label **To Fix**.
* If a rule has enough tests, and if these tests "pass" when run, its issue can be closed.

When you commit tests or code for a specific rule, don't forget to reference the appropriate issue by writing ``issue #<issue number>`` in your code comment.