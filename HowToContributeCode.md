## Contributing is not a crime

**AndroidAnnotations** greatly welcomes any contribution. Here is a small guide on how to contribute code, such as _bug fixes_, new _features_, _javadoc_ or _refactoring_.

You should provide contributions by pushing changes on your fork of androidannotations, and letting us know by creating a pull request.

## General Steps

  * [Fork](https://github.com/excilys/androidannotations/fork) the repository (you must be signed in Github)
  * Create a local clone of your fork of `AndroidAnnotations`, create a branch based on the *develop* branch, commit some code on this branch, and push it on your own github repository.
  * Your branch names must start with the issue number. The branch name should not contain the developer name, it should only contain the id of the issue and a meaningful name. For instance: *123_fragment_support*.
  * **Do not** include in your commit message anything related to automatic issue closing, such as *Fixes issue 113*. We'll do that when merging your pull request.
  * Create a pull request, choose the right branch that should be integrated back in **AndroidAnnotations**.
  * If you pull request is merged, [update the wiki](https://github.com/excilys/androidannotations/wiki/HowToEditWiki) if needed with documentation about the new feature.

## Checklist for contributed code

  * All files should have an [Apache 2 License](http://www.apache.org/licenses/LICENSE-2.0) header. To do so, simply run this command in the **AndroidAnnotations** parent project: `mvn license:format`
  * **Do not put any `@author` comment**. Git keeps track of all your changes and `@author` does more harm then good.
  * All annotations should have proper **JavaDoc**. Describe the feature, how it can be used and what limitation the annotation have and code examples. You can look at existing annotations for examples.
  * **Commits** should be clear, traceable and grouped according to their intention as
outlined in the
[this style guide](https://github.com/agis-/git-style-guide/blob/master/README.md).
Commit messages should be clear and follow the
[standard git format](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).
  * Always test features on as many **IDEs** and **build environments** as possible. The main reason is IDEs handle annotation-processing differently, Eclipse for example even uses it's own Java compiler.
  * Every feature/fix should have at least a **functional-test**. **Compile-time** test (in the AA-core project) should also be considered.
  * Pay attention to **indentation and notation**. Formatting rules for this project can be found [here](https://github.com/excilys/androidannotations/blob/develop/AndroidAnnotations/eclipse-formatter.xml), if you [import](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-formatter.htm) it into Eclipse you can automatically format with `Ctrl + Shift + F`, or you can [import into IntelliJ](https://github.com/krasa/EclipseCodeFormatter#instructions) and format with `Ctrl + Alt + L`. We also have **Checkstyle rules** to keep the formatting consistent, the check will automatically run at build and in the CI, also the Checkstyle violations are shown in Eclipse, IntelliJ can be [configured](https://github.com/jshiell/checkstyle-idea) to show Checkstyle violations, too.

## Merging a pull request (Not up-to-date with move to Github)

Update the local *develop* branch
```
git checkout develop
git pull
```

### If the branch is on a clone

Add a remote if not already done 
```
git remote add xxxclone https://code.google.com/r/xxx-clone/
```

Fetch its latest changes
```
git fetch xxxclone
```

Merge the branch on your local develop
```
git merge xxxclone/xxxbranch
```

### If the branch is on the main repository

Merge the branch on your local develop
```
git merge origin/xxxbranch
```

### Check and push

Check and test the code changes, verify that **AndroidAnnotations** still builds :

```
mvn clean package
```

Check that the license headers are set :

```
mvn license:check
```

Deploy a new snapshot
```
mvn clean deploy
```

If anything went wrong, you can remove the merge commit :

```
git reset HEAD^1
```

Edit the merge message to add issue closing information (e.g. **Fixes issue 113**).
```
git commit --amend --allow-empty
```

Remove the remote branch

```
git push origin :xxxbranch
```