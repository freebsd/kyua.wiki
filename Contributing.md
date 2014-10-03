If you want to submit patches or pull requests to Kyua, please follow the instructions provided here.  These will minimize the turnaround time required to get your changes incorporated.

# Legal notes

* You must sign the [Google Individual Contributor License Agreement](https://developers.google.com/open-source/cla/individual) or get your company to sign the [Google Software Grant and Corporate Contributor License Agreement](https://developers.google.com/open-source/cla/corporate).

* Please assign copyright of your changes to Google Inc. and use the 3-clause BSD license text included throughout the codebase (see `COPYING`).  Keeping the whole project owned by a single entity is important, particularly to avoid the problem of having to replicate potentially hundreds of different copyright notes in documentation materials, etc.

# Communication

* Subscribe to [kyua-log](https://groups.google.com/forum/#!forum/kyua-log) to get notifications on new commits, Travis CI results, or changes to bugs.

# Notes on the workflow

* Always work on a non-master branch.

* Make sure the history of your branch is clean.  (Ab)use `git rebase -i master` to ensure the sequence of commits you want pulled is easy to follow and that every commit does one (and only one) thing.  In particular, commits of the form `Fix previous` or `Fix build` should never ever exist; merge them into the relevant commits so that the history is clean.

* Always trigger Travis CI builds for your changes (hence why working on a branch is important).  Push your branch to GitHub so that Travis CI will pick it up and execute a build.  If you have forked the repository, you may need to enable Travis CI builds on your end.  Wait for a green build.

* It is OK and expected for you to `git push --force` on **non-master** branches.  This is required if you need to go through the commit-test cycle more than once for any given branch after you have done a rebase.

* Do not send pull requests that subsume other older pull requests.  Each major change being submitted belongs in a different pull request, which is trivial if you use one branch per change as recommended here.

# Notes on commit messages

* Follow standard Git commit message guidelines.  The first line has a maximum length of 50 characters, does not terminate in a period, and has to summarize the whole commit.  Then a blank line comes, and then multiple plain-text paragraphs provide details on the commit if necessary with a maximum length of 72–75 characters per line.  Vim has syntax highlighting for this and will tell you when you go above the maximum line lengths.

* Use the imperative tense.  Say `Add foo-bar` or `Fix baz` instead of `Adding blah` or `Added blah`.

# Notes on fixing issues

All of the above plus the following:

* Ideally, all your changes should have a cross-reference to one or more issues in the bug tracker.  This is particularly important for bug fixes, but also can be applied to major feature improvements.

* Unless you have a good reason to do otherwise, name your branch `issue-N` where `N` is the number of the issue being fixed.

* If the fix to the issue can be done in a single commit, terminate the commit message with `Fixes #N.` where `N` is the number of the issue being fixed and include a note in `NEWS` about the issue in the same commit.  Such fixes will be merged onto master using fast-forward.

* If the fix to the issue requires more than one commit, do *not* include `Fixes #N.` in any of the commit messages of the branch nor include any changes to the `NEWS` file.  These "announcement" changes belong in the merge commit onto master, which will be executed at merge time using `git merge --no-ff --no-commit your-branch`, followed by an edit of `NEWS`, and terminated with a `git commit -a` with the proper note on the bug being fixed.

# Notes on style

Very generic, non-exhaustive notes:

* Respect formatting of existing files.  Note where braces are placed, how continuation lines are indented, how docstrings are typed, etc.

* Indentation is *always* using spaces, not tabs.  The only exception are `Makefile`s, where any continuation line within a target must be prefixed by a *single tab*.

* Lines must not be over 80 characters.

* No trailing whitespace.

* Two spaces after end-of-sentence periods.

* Two blank lines between functions.  If there are two blank lines among code blocks, they usually exist for a reason; keep them.

* Use proper punctuation for sentences.  Always start with a capital letter and terminate with a period.

* In C++ code, prefix all C identifiers with `::`.