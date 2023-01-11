## Labels (hint)

Choose the obligatory labels:
- "cat" (category): _bug-fix_, _enhancement_, _refactoring_, etc.
- "comp" (component): _symbolic-engine_, _fuzzing_, _codegen_, etc.

Feel free to apply more labels to your PR, e.g.: _lang-java_, _priority-minor_, _spec-performance_

## Title (hint)

Describe what you've changed or added in terms of functionality. 

E.g.:

> Add summaries for the nested classes

> Support test generation for paths with spaces in JavaScript

> Remove packageName property not defined in Java 8

Check that the title contains
* no branch name
* no GitHub nickname
* no copy-pasted issue title

## Description

- Mention the related issue (_**"Fixes #..."**_) or describe why you've made the changes.
- Add useful info for your reviewer or another contributor.

## Type of change

Choose one, both or nothing:

_The proposed changes_

- [ ] _add the new functionality_
- [ ] _break the existing functionality_

## How to test

### Automated tests

Please specify the _automated tests_ for your code changes: you should either mention the existing tests or add the new ones. If you don't do that, the reviewer can and highly likely **_will reject_** the PR. It is the contributor's responsibility to provide such tests or to reason why they are missing.

E.g.:

> To verify the proposed changes, the following tests were run:
> `utbot-sample/src/main/java/org/utbot/examples/algorithms/BinarySearch.java`

### Manual tests

If it is impossible to provide the automated tests, please reason why. Usually, it is relevant only for UI- or documentation-related PRs.
If this is your case, share the detailed _manual scenarios_ that help to verify your changes.

## Self-check list

Check off the item if the statement is true. Otherwise, go back to your PR and get the work done.

1. [ ] I've set the proper **labels** for my PR.
2. [ ] PR **title** and **description** are clear and intelligible.
3. [ ] I've added enough **comments** to help people understand my code.
4. [ ] The functionality I've repaired, changed or added is covered with **automated tests**. Manual tests have been added 
5. [ ] For user-facing functionality, **manual tests**. 
5. [ ] The **documentation** for the functionality I've been working on is up-to-date.