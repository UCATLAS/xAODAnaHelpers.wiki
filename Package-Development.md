# NEVER PUSH TO MASTER

Always create a new branch for changes, rebase your branch with master `git pull --rebase origin master` and use the branch for creating a pull-request to merge with master. This keeps master mergeable for everyone for all development

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Package Development](#package-development)
  - [Development Workflow](#development-workflow)
    - [New User](#new-user)
    - [Trusted Dev User](#trusted-dev-user)
- [Changing Author Info](#changing-author-info)
- [Renaming lots of tags](#renaming-lots-of-tags)
- [Tagging and releasing on svn](#tagging-and-releasing-on-svn)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Package Development

## Development Workflow

Changes should be tested properly ( "it compiles" is not sufficient ). We use the `git rebase` workflow.

### New User

This is for users who do not have write access to `UCATLAS/xAODAnaHelpers` to make branches. Instead, they fork and write their changes to their own repository and submit pull-requests.

    * For *very* new users, you may want to setup SSH key access to your personal repository. To do this, follow the instructions at [Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)

So you go here: https://github.com/UCATLAS/xAODAnaHelpers/ and just click the 'Fork' at top right. This forks a copy into your account (`yourAccount/xAODAnaHelpers`). Next, clone it. Set the upstream.

```
git clone git@github.com:yourAccount/xAODAnaHelpers
git remote add upstream git@github.com:UCATLAS/xAODAnaHelpers
```

Make your changes, and when you are ready to submit a pull-request, do the following first:

```
git fetch upstream
git rebase upstream/master
```

to make sure your code is up to date with the forked repository. You will want to rebase all of your changes into a single commit if you wish, and that can be done via

```
git rebase -i HEAD~N
```

where `N` is the number of commits to rebase. Then you just follow the instructions. Take care not to rebase through commits that are already on master of the upstream repo. Then submit a pull-request! See https://help.github.com/articles/creating-a-pull-request/ for information on this.

After the pull-request has been merged, you can bring yourself up to date with

```
git fetch upstream
git rebase upstream/master
```

### Trusted Dev User

In this case, you have write access to this repository. Any new feature you wish to add will need to be in a new branch

```
git checkout -b newFeature
```

and then make your commits... then maybe rebase all commits into a few good ones

```
git rebase -i HEAD~N
```

and then rebase with master to make sure your branch is as up-to-date as possible when making the pull-request

```
git pull --rebase origin/master
```

and push your commits to the remote (setting upstream)

```
git push -u origin newFeature
```

and then submit a pull request by going to [xAODAnaHelpers](https://github.com/UCATLAS/xAODAnaHelpers), finding your branch, and making a pull request (usually shiny green buttons). When it's been merged, you can run

```
git fetch origin
git rebase origin/master
git branch -d newFeature
```

to delete your local copy of the branch after bringing your local copy up to date.

# Changing Author Info

See https://help.github.com/articles/changing-author-info/ for more information.

# Renaming lots of tags

```bash
git tag -l "xAODAnaHelpers*" |
cut -d "-" -f 2-4 |
while read ref
do
  git tag "$ref" "xAODAnaHelpers-$ref"
  git tag -d "xAODAnaHelpers-$ref"
  git push origin ":refs/tags/xAODAnaHelpers-$ref"
  git push --tags
done
```

# Tagging and releasing on svn

Only a few people should be doing this. Encourage folks to checkout tags using git. Here are my general steps:

```
git clone git@github.com:UCATLAS/xAODAnaHelpers
cd xAODAnaHelpers
git checkout tags/XX-YY-ZZ
cd ../
```

then I need to force an `svn co` via

```
svn co --force svn+ssh://gstark@svn.cern.ch/reps/atlasinst/Institutes/UChicago/xAODAnaHelpers/trunk xAODAnaHelpers
```

which will put `E` by each file that already exists. Then all I need to do is copy to a new tag

```
cd xAODAnaHelpers
svn copy . svn+ssh://gstark@svn.cern.ch/reps/atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ
```

and I should be good to do.