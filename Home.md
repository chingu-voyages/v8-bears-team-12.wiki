Welcome to the v8-bears-team-12 Wiki!

This is an embryonic Wiki, to be developed and added to as we develop more protocols. Everything here is subject to change and discussion. Please note that these protocols are borrowed from elsewhere (with permission), and the Git workflow needs to be modified to include a `development` branch.

## Coding guidelines

Read this article about the broken window theory (https://pragprog.com/the-pragmatic-programmer/extracts/software-entropy).

To counter that:
- use `TODO:` and `FIXME:` comments in your code where you've done something you're not proud of, or didn't have time to do (sometimes we need to rush, and we can't do a perfect job, but at least marking it as such means we're aware of the problem).
- in an ideal world, each of the above would link to an issue on the tracker, but this is probably overkill at this stage
- follow the coding style (see below)

## Coding style

We use a slightly loose version of airbnb's coding style. You can run a test to find problems with:

`$ node_modules/eslint/bin/eslint.js -c .eslintrc - ext .js src/*`

or this one to automatically correct most of the problems found:

`$ node_modules/eslint/bin/eslint.js -c .eslintrc - ext .js --fix src/*`

Please run the linter on your code before committing, to get a more consistent code base, and avoid errors.

Sometimes you just can't figure out how to fix an error, or it would take too long. If there's really no better way, you can turn off eslint for a specific error by following https://eslint.org/docs/user-guide/configuring.html#configuring-rules

You should also setup your code editor to automatically highlight errors and warnings found by eslint. It's not just that it make syntax more homogenous, it will also help you catch bugs as you write them. How you do this depends on what editor you use, search for something like `<editor_name> eslint javascript syntax hightlighting`.

# Git Workflow

We use a slightly modified version of [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html).

All development happens off the `master` branch, in `feature branches`. For any non-trivial work, we create a branch as explained below.

The `production` branch holds the code that is currently in production (either in the latest app release or running on the server).

## Issues

All work that takes more than a few minutes of coding should be linked to an issue on Github.

Create an issue with a title explaining what the goal of the feature is, `Prevent users from taking photos of their dog` rather than `Dog photos are annoying` if possible.

## Releases

When we prepare a release, we merge all the needed feature branches into `master`, then create a new release branch off `master`. The release branch marks the "feature freeze". We test code in this branch (see [Testing](Testing)) and commit bugfixes to a branch off of the release branch (that has an issue and MR). Once all tests are ok, we merge the feature branch into `production`, which is then deployed. At this point, all bugfixes in there are also merged back in `master`, so we can abandon this branch (but don't delete it, so we can keep a history of deployments).

When merging into `production` use `--no-ff` to prevent fast forwards.

The app deployment script `git tag`s the code that it uses to build the release, which will help keep track of what exact code is in production (and roughly since when).

## Hotfixes

If a bug is found in production (and requires urgent fix), we commit the fix to `production`, deploy the code, and merge the fix back into `master`.


## Feature branch workflow

Let's assume a gitlab issue is assigned to you, #123. You grab the latest changes to `master`:
```
git checkout master
git pull
```
and create a new feature branch for this specific issue:
```
git checkout -b 123-some-cool-feature
```
You now work in the new branch `123-some-cool-feature`, and commit your changes there. When you're happy with it, you share your work with the team for review. Start by rebasing your branch on top of the latest `master ` and resolve any conflicts that arise:
```
git checkout master
git pull
git checkout <your branch>
git rebase master
# resolve merge conflicts if needed
git push
```
(The following paragraph references the Gitlab workflow and may need to be modified for Github.)
Then go to Github's webpage, and create a `pull request` (PR) for your branch. On the webpage, use your branch as the `source branch` on the left, and leave `master` as the target branch.
Write some comments for the reviewer (if needed), and assign it to whoever should review it.
Check `Remove source branch when merge request is accepted.` to help keep the repository clean, and then `submit`.

From here, the reviewer gets notified of your OR, will write a few comments about the code. Let's assume something needs improving.
You go back to your branch, fix the change, commit, **rebase** and push again. Notify the reviewer, either by commenting on the PR, or outside gitlab.

**Note:** when you modify your branch after the first `push`, you will need to update your copy of `master`:
```
git checkout master
git pull
git checkout <your-branch>
```
and rebase your feature branch on top of it:
```
git checkout <your-branch>
git rebase master
```
You can do this any number of times before you push again, but be sure to do it at least once just before you push. This way, you are in charge of resolving merge conflicts, which should be easier as you wrote the code and know what it's supposed to do.

When you push your feature branch, if `git` complains, you probably need to use `--force`.

> If somebody else has been committing/pushing to the same branch as you, this workflow will break things if you're not careful.

If the reviewer is happy with your code, the MR gets approved, and your work is merged into `master`. If you checked the `remove source branch` when you created the MR, your feature branch is deleted. For consistency, we use `--no-ff` when merging feature branches into `master`. 

Now you can look at the next issue :)

# Commits

Atomic commits should be the rule:
- Keep your commits small (to a reasonable extent). If a commit covers 2 different functionalities, it can probably be split in 2 smaller commits. If a few lines are changed for a related reason, they can be committed together.
- Use a short 80 characters commit message. Use imperative style: "Remove logo from login screen" instead of "Removed/removes...". If you need more space to express yourself, skip a line, and add more details below. If you expect people to read what you're writing in there later, it's probably best to move that text to comments in the code.
- Please start the commit message with "#123 remove logo from login screen" where 123 is the issue number. When you push your commits, gitlab will link them to the issue. It helps in documenting design decisions, etc...

# Linting / Unit tests

Please run a linter on your code before committing it. See the project's docs for the relevant coding style guidelines, etc...

Linting often helps to pick up typos and bugs due to mistyped variables, etc... See Coding Style, above.