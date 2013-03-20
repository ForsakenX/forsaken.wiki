h2. Getting your code into Node

The only "official" node repository is "https://github.com/joyent/node":https://github.com/joyent/node. For code, docs, tests, or anything else, joyent/node is the repository that reflects the official state of the Node.js project. That's where all patches have to end up if they are going to be in the release, website, or API docs. To submit a patch fork the repository and send a pull request via github to joyent/node.

h2. Some participation guidelines
* Discuss large changes on the mailing list before coding
* Javascript code style should follow "Google's JavaScript style guide":http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml and be run through the linter.  `make jslint` to validate.
* C++ code should follow "Google's C++ style guide":http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml and be run through cpplint with `make cpplint`.
* Agree to "the contributor agreement":http://nodejs.org/cla.html
* Node follows the even/odd version numbering for changes:
** API changes, including new APIs will usually *not* go into even version numbers
** Bug fixes and documentation changes *may* go into even versions
** Most development happens on the "master" branch, which is always an odd version
** Applicable changes to the current stable version will usually be backported from master
* _A pull request on github is the easiest way to get code into node_ -- it allows the core developers to keep a track of the changes

h2. Testing

Node uses an automated test suite run via "make test". To create a new test file, select an appropriate subdirectory of "test/" and create a file named "test-&lt;something>.js" - where the "&lt;something>" indicates what is being tested. See the other tests in those directories for examples of how to write tests. Generally this involves calling "assert.equal()" to check things match your expected outcome. Every new feature MUST have tests or it will not be accepted into the node core.

h2. Git commits/patches
# the first line should be maximum 50 columns
# the second line should be blank
# any additional lines should not exceed 80 columns.
# should have the author field properly filled out with your full
name and email address.

To generate patch files:

# clone the "git repository":https://github.com/joyent/node
# make your change. Remember to update tests and docs as well as code!
# commit your change
# Use the <code>git format-patch</code> command to generate patch files.

For more detailed information on managing a git repo, please visit the [[Contributing for Dummies]] page.

h2. A note about your patch

These are some things to consider before thinking about patching node core:

* Does the concept match the general goals of Node? Your patch needs to be aligned with Node's core goals - to provide a fast, lightweight framework for building networked applications. 
* Is your patch backwards compatible? Breaking backwards compatibility is never done lightly.
* Is your patch cross platform? Will it work on Windows as well as Unix-like OS's?
* Could your patch be a module? Node intends to keep the core as lightweight as possible. Consider creating a module and uploading to npm instead.  See <a href="https://github.com/joyent/node/wiki/node-core-vs-userland">node-core vs. userland</a>.
* Is the feature broadly useful? There's no point adding features to Node that only you or a few people will use.
* Have you tested it? See the note about tests above.
* Have you documented it? Documentation is in the "docs" directory.
* Will this patch create more work for the Node developers? In short, is it adding to complexity?

The simplest way to contribute to Node.js is by using GitHub's pull request system. This guide will walk you through from creating a fork to having your first pull request accepted.

## First steps

Go to the repository page and hit that big **Fork** button in the top right. This will create your very own personal copy of the repository to which you can commit. Now `clone` the repository to your machine:

```bash
git clone git@github.com:seriousu/node.git
cd node
```

To receive the latest changes we need to let the repository know where the `upstream` repository lives. _Pull requests that don't stay up-to-date don't get pulled_.

```bash
git remote -v add upstream https://github.com/joyent/node.git
git fetch upstream
```

Now you're setup and anxious to start hacking away with some awesome ideas. **STOP**. If you want a snowball's chance in hell of having your changes pulled, they need to be self contained. To do this, start by creating and checking out a new branch from `master`:

```bash
git checkout master
git checkout -b my_awesome_idea
```

Now you can begin to make changes and commit them to your hearts content.

## Your first commit

Quick note on committing and commit messages. First, make sure each commit contains only the relevant code changes for that commit. Don't change a single important line, then pollute it with random syntax and white space changes. If you find yourself in that circumstance read up on [git interactive staging](http://git-scm.com/book/en/Git-Tools-Interactive-Staging).

Now that you have staged an appropriate number of changes for a single commit, don't screw it up by using a useless commit message. Such as: 'fixed a small bug'. To prevent yourself from creating these useless commit messages, get in the habit of not using the `-m` parameter with `git commit`.

Node has a very standard commit message style. Here's a great example:

```txt
child_process: don't `resume()` created socket

Calling `resume()` on a stream switches it to the old mode which causes
piping stdio from a child process to fail.

Fixes joyent/node#4510.
```

This demonstrates three key things:

* First line is prepended with area of functionality and followed by a short and descriptive message.
* Followed by descriptive text explaining what caused the bug.
* Ended by referencing the bug in question.

GitHub automatically links to bugs in commit messages in the form of `<usr>/<repo>#<issue>` or `GH-<issue>`. Use it, please.

Usually userland pull requests won't be large enough for multiple commits. So if you've already made multiple commits, and would like to squash them into one (or a few) atomic changes, please use this technique:

```bash
git commit --amend
```

This will bring up the commit message box which can be edited and saved. Once this is done your commit history will be rewritten. So in order to push these new changes to the server they'll have to be forced. Force pushing changes will overwrite the remote history with what you currently have in your local repository:

```bash
# the + sign is for "clobber". This is better than --force
# because it will only clobber this one single thing.
# see `git help push` for more info.
git push origin +my_awesome_branch

# to clobber *everything* you can do this, but USE WITH CAUTION!
git push origin --all --force
```

## Staying up-to-date

It's highly unlikely that in the time you create a change, submit the pull request and have it accepted there will be no changes to the repository. So now it's time to get those changes into our repository. Do this with the following:

```bash
# this is usually the best way:

# move onto the master branch
git checkout master
# rebase my master onto upstream's
git pull --rebase upstream master

# However, if you have any commits "floating"
# on your master branch that you'd like to discard,
# you can do this.  IT WILL LOSE THOSE COMMITS!
# but sometimes that's what you want to do.

# move onto the master branch
git checkout master
# get all the refs from the upstream
git fetch -a upstream
# point the current branch at upstream's master
git reset --hard upstream/master

# you can omit the --hard to leave your floating commits
# in the working dir as just a bunch of changed files.
# I do this sometimes if I want to entirely start over with
# my commit messages.
```

And now to combine the latest from `master` to `my_awesome_idea`. How do we keep our changes up on the current `upstream` branch? If you're thinking `merge` you're mistaken. Merging your changes will make all kinds of ugly in the pull request, and nobody wants ugly.  (Typically, if you do this, a committer will ask you to "rebase onto the current master".  Here's how to do that.)

Instead of `merge`, we'll be using `rebase`. This will rewind your commits then reapply them to the latest. Do that with the following:

```bash
# update local master
git checkout master
git pull --rebase upstream master
git checkout my_awesome_branch
git rebase master
# or git rebase master -i if you also want to edit/squash commits
```

It's possible there will be conflicts with your changes. You can either fix the conflicts then `git rebase --continue` or just `git rebase --abort` to cancel the `rebase`. Afterwards force push your changes with the same `git push origin +my_awesome_idea`. Now when you check your pull request again all you'll see are the update SHA's of each commit. And GitHub has a very nice code commenting feature where any previous comments will only be rendered outdated if the section of code was changed by the `rebase`.

## Submission and review

If you're submitting a pull request, chances are you want your work accepted. Before that can happen you need to sign [the CLA](http://nodejs.org/cla.html). If it's your first time contributing to the project save everyone a step and mention in the comment box that you already have.

Now you're ready to submit! It's actually kind of anticlimactic. Go to your repo page and click the **Pull Request** button in the top right. Now **STOP**. Have you? Yes. Ok, now look at this page. Look at it again. It's very important to understand what's on this page.

On the top left you'll see `base repo` and `base branch`. This defines where you want the pull request to go. The `base repo` should automatically select the `upstream` or cloned repository. If you've branched from `master` (which is all we've discussed) then make sure `base branch` is also set to `master`.

On the top right you'll see `head repo` and `head branch`. Your fork should automatically be selected in `head repo`. Now the really important field. Make sure `head branch` is the branch you've put all your blood sweet and tears into. If your pull request is only a single commit then the text fields should fill with the commit message. In any case make sure you fully explain why your pull request is so important. Now, you can hit **Send pull request**. There, submitted. Feel better now? Me too.

Everybody is interested in getting the best result possible, so you should be ready to respond to questions or concerns about your pull request. Don't take offense to what other developers say. Especially the [core development team](https://github.com/joyent/node/wiki/Project-Organization). If they bring something up it's for a good reason. Listen, learn and try to understand why their suggestion works. In the case you disagree with them, provide empirical reasons why (e.g. benchmarks, test cases, etc.). The community has a tendency to ignore developers who are too attached to their work.

From your pull request users can either leave general comments or code review comments. Code reviews will be set as **outdated** when the specific line of code reviewed are changed as you update the pull request branch. Use these comments to improve your pull request. Make changes, `rebase` your commit(s), continue to take feedback. Be prepared to consistently revisit and revise your work. Don't be surprised if it takes longer to manage the pull request than it did to make the code change.

For a more extreme example of a pull request see [joyent/node#4348](https://github.com/joyent/node/pull/4348). Isaacs worked on this pull request for months, continued to `rebase` the commits against `master` and finally put it up for code review. This was a truly amazing amount of work that once was ready, seamlessly merged.

On a final note: Don't get discouraged. Node is held to high standards, and it can take months to begin to feel comfortable with how the workflow operates and why things are done the way they are. Jump on IRC. Chances are someone is there ready to help.

Welcome to the community, and thanks for helping!