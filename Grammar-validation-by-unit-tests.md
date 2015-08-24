Feel free to commit some unit tests about syntax recognition anytime (like [this](https://github.com/TypeCobolTeam/TypeCobol/commit/1b4dab93edf5807178e8c40024546a308589288f)), but please follow the recommandations below.

## Writing syntax analysis tests

The following process allows to write correct unit tests:

1. Write COBOL source code in one (or more) file(s), and put it in the directory **TypeCobol.Test/Compiler/Parser/Samples** or one of its subdirectories. Remember that you can test _valid_ syntax as long as _invalid_ syntax. Don't hesitate to comment the intention behind the code. You don't have to write a COBOL file that compiles, you can just write various statements.
 * If you are able to write an expected result file (see step **2**) all by yourself, give to your sample file the _.cbl_ extension and go to step **2**.
 * If you want someone else to write the expected result file, _DON'T_ give your file the _.cbl_ extension. You can put your file in a specific directory (named for example **TODO**), but it's not mandatory as long as you don't use the _.cbl_ file extension. What is mandatory however, is to **be clear** about wether the statements written in your sample test file should *PASS* or *FAIL*. For this, we suggest you simply give your file a clear extension, like _.ok_ (if you wrote appropriate syntax), and _.ko_ (if you wrote syntax errors). Then you can go to step **4**.
2. Write the expected result in one (or more) _.txt_ file(s) put in the directory **TypeCobol.Test/Compiler/Parser/ResultFiles**  or one of its subdirectories and go to step **3**.
3. Run all tests to be sure that your new test is a success and that you didn't broke any other test as a side effect.
5. Commit. When you commit sample and/or result files for a specific COBOL syntax (or a group thereof), don't forget to reference the appropriate issue(s) by writing ``issue #<issue number>`` in your commit comment. Your commit comment will then appear directly in the issue, sparing you the hassle of writing the same thing twice, and allowing everyone better progress tracking.
6. Optionally, comment your work in the corresponding issue.

You have some examples of language syntax test adding commit [[here, old style|https://github.com/TypeCobolTeam/TypeCobol/commit/7d2dfee5ce1a744ff3ad64105d3ddf63d12d9a99]] or [[here, new style|https://github.com/TypeCobolTeam/TypeCobol/commit/1b4dab93edf5807178e8c40024546a308589288f]].



## Track your progress

It is very important to allow your work to be tracked. This is dune on Github via [[issues|https://github.com/TypeCobolTeam/TypeCobol/issues]]. Depending of its current status, an issue must have a specific label.

* If a rule implementation has not begun, its issue does not exist or has the label **To Analyze**.
* If a rule is implemented, but not tested, or tests coverage is not sufficient, its issue has the label **To Test**.
* If the tests for a rule exist, but if it is not yet implemented (test don't "pass" when run), its issue has the label **To Fix**.
* If a rule has enough tests, and if these tests "pass" when run, its issue can be closed.

If you know a specific someone who can help you implementing / reviewing your unit test, feel free to assign the issue to this person. As an alternative, you can notify a group of people by referencing each one with ``@<github account>``.
