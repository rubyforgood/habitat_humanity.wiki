# Git Workflow

## Fork-Based Workflow

![Fork-based GitHub workflow](http://imgur.com/01wn08d.png)

On this project, we follow a fork-based workflow. Here are the steps for contributing:

1. Claim an issue on [our issue tracker][open issue] by assigning it to yourself
   (core team member) or commenting. If the issue doesn't exist yet, open it.

[open issue]: https://github.com/rubyforgood/habitat_humanity/issues

2. Fork the repo and check out a new branch for your issue: `git checkout -b <concise issue desc>`

3. Run `./bin/setup`.

4. Run the tests. We only take pull requests with passing tests, and it's great
   to know that you have a clean slate: `bundle exec rake`

5. Add a test for your change. If you are adding functionality or fixing a
   bug, you should add a test!

6. Make the test pass.

7. Push to your fork and submit a pull request. See [Pull Requests](#pull-requests) below for details.


### Core Team Members

Members of the core team (i.e. people with repository access) should follow a branching workflow. To start working on an issue, open a new branch with your name/identifier and a short scope description (ex. `robb/fix-buttons`). Follow the rest of the workflow (pull request, code review, merge) as outlined above.

![Branching Workflow](http://imgur.com/Kx4CQI8.png)

## Pull Requests

Open a pull request if 1) you're ready for code review/merge, or 2) you want feedback on your progress. Include "wip" in the title if it's not yet ready for merge (ex. `[wip] Fix email format`). A PR will only be accepted if the build is passing.

For tips on getting your pull request accepted quickly, check out [Pull Request Tips].

[Pull Request Tips]: https://github.com/rubyforgood/habitat_humanity/wiki/Before-Submitting-Your-PR



## Commandments

:-1: **Do not** push to `habitat_humanity/master`

:-1: **Do not** merge your own pull request without review

:-1: **Do not** merge in a pull request with a failing build

:+1: **Do** use concise, descriptive branch names

:+1: **Do** write helpful commit messages that describe intent and reasoning