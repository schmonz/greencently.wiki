## 1. What problem are you trying to solve?

A small one: running the same tests on the same code a second time offers no marginal benefit, costs twice as much, interrupts flow, discourages frequent small well-tested commits, and engenders learned helplessness.

## 2. Why are you trying to solve it?

Hm, I guess it's not that small. Plus it's experienced frequently by many people.

## 3. What's this scenario where tests are getting run twice on the same code?

1. A conscientious developer runs them just before committing, to check their work
2. A pre-commit hook runs them just before committing, to check their work

## 4. How does When All Tests Were Green help?

It gives your pre-commit hook a way to see when your tests most recently ran all green.

## 5. Why not just turn off the pre-commit hook?

Because we're people, every now and then we might forget to run the tests at the right time. And because we're conscientious, we use tools to change our environment so that the damage from our forgetfulness is contained.

## 6. What's so bad about running the tests twice?

What's so good about it? Is there honor in waiting longer for no additional feedback? Or do we only trust our tests after they've been green several times in a row?

## 7. Why aren't you telling people to make their tests faster?

Are we worried that if tests are slow only once per commit, we won’t care enough to do anything about it?

In my experience as a [software development coach](https://latentagility.com), most teams and codebases don't have very fast tests, for entirely understandable reasons, and couldn't easily have them by tomorrow. Everyone likes fast tests, once they've experienced them. Improving the situation takes time, attention, and shared expertise.

By contrast, spend a few minutes adding a tiny JUnit extension to your project in the morning, and by the end of the day you'll probably have saved more minutes than that. Multiply over time and teammates, and maybe now you can afford to invest in the cost-effectiveness of your test designs.

## 8. Doesn't this introduce risk?

Yes. A time window long enough to write a commit message is a time window long enough to commit something new without running the tests on it. A well-intentioned test driver might very occasionally do this by mistake. A bad actor doesn't need to win this race condition when they can just turn off the pre-commit hook. Either way, if your build pipeline also runs the tests, there's nothing new to worry about here. (And if it doesn't, fix that pronto, then come back and consider optimizing your developers' commit flow.)

_Not_ speeding up your safe commits is also risky:

- If commits are safe because they're automatically tested, but the tests are (doubly) slow, people will tend to make commits that are bigger and riskier
- If commits are fast because nothing causes tests to get run, people might make mistakes they wish they hadn't
- If commits are fast _and_ safe, then decisions are being made to invest in cost-effective tests, but those decisions rarely persist as long as the tests do

I think any way developers can break the false dichotomy between safety and speed in software development is a good way. Multiple options provide defense in depth that is more likely resilient to inevitable organizational and cultural change.

I hope When All Tests Were Green is a useful option.