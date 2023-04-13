# How it works

Abstractly, the When All Tests Were Green algorithm can be thought of as a sequence of guard clauses:

1. _[WATWG]_ Return early unless every possible test in the project actually ran.
2. _[WATWG]_ Return early if any of the tests were red.
3. _[pre-commit]_ Skip the test run if they all passed recently enough.

Concretely, (1) and (2) are handled by test-framework callbacks that update the last-modified timestamp on a particular file, so that (3) your team can decide what "recently enough" means to you.

# How it doesn't work

Introducing a time window long enough to write a commit message also introduces the risk of committing code that changed since the tests passed.

- An ill-intentioned teammate could prepare a change that would turn tests red, stash it, run tests green, pop the stash, and commit before the pre-commit hook would stop them. I don't think WATWG adds new attack surface; our bad-actor teammate would probably prefer to simply disable the pre-commit hook.
- A test-infected teammate, seeing tests green, might suddenly remember one more thing they wanted to include in the commit and rush to get it in before the time window. Our well-intentioned teammate would hopefully have learned by then that commits are fast and we can just make two of them.

# Integrating with another JVM-hosted test framework

1. Write a `MyThingyPlanner` that discovers all tests in a project the same way `MyThingy` itself would. (See `JUnit5Planner` for an easy example, since JUnit 5 lets us call its test-discovery API. Your `MyThingy` implementation may prove more difficult.)
1. Write a `MyThingyListener` that registers callbacks for each test and the entire test run, then compares two `MyThingySummary` objects: one for the tests we were expecting to run, and one for the tests that actually ran. (See `JUnit5Listener` for an example.)

# Desired integrations

- JUnit 4
- TestNG
- Maven
- IntelliJ
- Eclipse
- VSCode
- Jest
- CMake
- GoogleTest
- Unity
- CppUTest
- Check
- ?

Please make sure we're aware of what's on your wishlist. And we'd be grateful, of course, for code contributions.