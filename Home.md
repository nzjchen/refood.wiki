![refood logo](https://user-images.githubusercontent.com/25401837/233521098-bd4a2f5d-eaa5-4d9f-bec1-8f4350591ee6.png)

# User manual
[User Manual PDF](https://github.com/nzjchen/refood/files/11291601/ReFood_User_Manual.pdf)

# Team guide
## Links and references
- [Design Decisions](https://github.com/nzjchen/refood/wiki/Design-Decisions)
- [Wireframes](/Wireframes-Designs) // broken link
- [Spikes](/Spikes) // broken link

## Coding conventions
- [Java](https://google.github.io/styleguide/javaguide.html) (4 spaces indentation instead of 2)
- [JavaScript](https://google.github.io/styleguide/jsguide.html)
- [HTML/CSS](https://google.github.io/styleguide/htmlcssguide.html)

## Decision making
Our team has agreed that when making important decisions, we will have a vote. As there are 5 of us in the team a choice can always be made.

## Yellow card policy:
There are few rules that should not be broken, they are:-
1. Putting off work for more than 7 days without any explanation.
2. Ignoring/ghosting the team for more than 3 days without any explanation.
3. Not attending a meeting without explanation
4. Breaking the team's code convention rules more than 3 times.

With that being said, each broken rule gets three strikes.
First strike: Verbal warning.
Second strike: Must bring snacks for the team in the next meeting.
Third strike: SENG302 teaching staff will be contacted.

Strikes and breach of rules can be overruled by the team if the offender in question had justifiable reasons to break the rules.

# Test driven-development references

# Manual testing procedure
Before checking that a user story passes, we finally check if they by manual testing each Acceptance Criteria of a user story, using the checklist below.

## Manual tests archive
[Where manual tests log lives](/Manual-tests-archive) // broken link

# Manual testing procedure
Before checking that a user story passes, we finally check if they by manual testing each Acceptance Criteria of a user story, using the checklist below. [Step format](https://github.com/nzjchen/refood/files/11291623/Manual.testing.procedure.pdf)

[Testing example](https://github.com/nzjchen/refood/files/11291624/Example.testing.pdf)

# Reviewing tasks
When you are assigned to review a feature branch, ensure all of the following criteria are met before merging.

- Manual test pass: Test against relevant parts of ACs and make sure to cover Blue sky scenario, Boundary, and exceptional scenario. Also make sure to test the UX/UI of the feature, and how well it works in mobile/tablet view. [Please make sure to log your tests here](/Manual-tests-archive) // broken link

- It has been tested: Ensure there are good test coverage, by both unit tests and acceptance tests. (jUnit/jest and Cucumber) Additionally, test the quality of the tests and ensure each test is atomic and the tests cover all possible scenarios (Blue sky, boundary, exceptional)

- The written code has Javadoc comments: Make sure it covers the expected behaviour of the method or class, and has preconditions and postconditions where relevant.

- SonarQube does not fail the branch for code smells: Ensure the code smells are minimal, and it helps the reviewer and the reviewee to have SonarLint plugin installed.

- Ensure the code aligns with the Google code conventions: Install google-java-format plugin 

# Definitions of done:
## Story:
- Before a story is marked ‘Done’ on Jira it must have been pushed to ‘master’ branch.
- Master’ branch must always be green (i.e. all tests pass, and the project can be built and run from
master).
- All tasks are in Done column on Jira and have been reviewed by a team member
- All ACs are passing
- Manual tests completed and documented on team wiki [here](/Manual-tests-archive) // broken link
- Cucumber tests are written for appropriate ACs
- Code must follow coding conventions listed in Wiki
- Design must follow our UI guidelines (not added yet)

## Sprint:
- Sprint must be correctly tagged 
- All stories must be marked done on Jira (If stories we're deferred or not completed PO should already know before the end of sprint)
- Pipeline on master branch must be green
- Website must successfully be deployed on prod