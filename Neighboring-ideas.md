# test && commit || revert

AKA [“TCR”, Kent Beck’s idea](https://medium.com/@kentbeck_7670/test-commit-revert-870bbd756864) about manually deciding when to run the tests and automatically deciding the rest: auto-commit if green, auto-revert if red.

Compared to TCR, WATWG is less interesting, but also a less radical step from most folks’ existing workflow. TCR might be an experiment that only a small subset of developers are positioned to try; WATWG might be a small optimization to many developers’ existing process.

Can you add WATWG to your TCR setup? Probably not with a pre-_commit_ hook, but could fit nicely in cahoots with pre-_push_.

# Infinitest

[Infinitest](https://infinitest.github.io/) is an IDE plugin that observes the code being changed, deduces which tests could be affected, and continuously runs those.

Infinitest provides more timely code-writing feedback than running tests manually later. WATWG doesn’t do anything to shorten that feedback loop, but it does shorten the slightly broader loop that includes commits, and it accomplishes this by avoiding a redundant (i.e., feedback-free) step.

Can you use WATWG and Infinitest together? Definitely. They’re orthogonal: Infinitest will (probably) never run all the tests, but if it does, WATWG will (probably) save you a little time.

# `make`

The job of a build tool like `make` (or `gradle`, et al.) is to hold a single complete map of the dependencies between source files and generated files, along with instructions for turning the former into the latter. With a well-written `Makefile`, you can define a target that runs the tests if and only if any source files have changed.