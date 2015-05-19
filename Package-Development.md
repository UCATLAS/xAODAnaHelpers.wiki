<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Package Development](#package-development)
  - [Outstanding Items](#outstanding-items)
  - [Development Workflow](#development-workflow)
    - [New User](#new-user)
    - [Trusted Dev User](#trusted-dev-user)
- [Changing Author Info](#changing-author-info)
- [Renaming lots of tags](#renaming-lots-of-tags)
- [Tagging and releasing on svn](#tagging-and-releasing-on-svn)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Package Development

## Outstanding Items

| *Status* | *Name* | *Description* | *Assignee* |
|----------|--------|---------------|------------|
| :red_circle: | Tau Related Helpers | If necessary | |
| :red_circle: | MET | if necessary | |
| :black_circle: | Overlap removal | wrapper of AssociationUtils ASG O.R. tool | Marco |
| :black_circle: | Jet Reclustering | A helper to recluster jets using Asg_FastJet | Giordon |
| :large_blue_circle: | Track Related Helpers | | John Alison |
| :red_circle: | SkimmyDumping | Event Skimming and xAOD Outputs | Giordon |
| :red_circle: | HelpTreeBase::HelpTreeBase | Use xAOD::TEvent* event | |
| :red_circle: | HelpTreeBase::FillElectrons | Fill it in | |
| :red_circle: | HelpTreeBase::FillFatJets | Fill it in | |
| :black_circle: | Helpers for Muon Efficiency SF tool | | Marco |
| :red_circle: | Muon associated systematics | | Marco |
| :black_circle: | JetCalibrator | | Marco |
| :black_circle: | MuonSelector | | Marco |
| :black_circle: | ElectronSelector | | Marco |
| :large_blue_circle: | HelperFunctions | | Marco, Giordon |
| :black_circle: | Pileup Reweighting | | |
| :red_circle: | Trigger Decision and Trigger Object-Matching | no trigger stuff in DC14 | Marco |
| :red_circle: | Trigger efficiency SFs (and syst) | | Marco |
| :red_circle: | Add EventInfoContainerName configuration | CxAODs have them named "EventInfo__Nominal" | Giordon |
| :red_circle: | Remove initializeUser and executeUser from histogram stuff | Shouldn't be there | Giordon |
| :red_circle: | Update all histogram classes to use StatusCode | EL::StatusCode does not have an isSuccess() method and would be helpful to wrap this in RETURN_CHECK | Giordon |

If you are interested in lending a hand - please let us know!

## Development Workflow

Changes should be tested properly ( "it compiles" is not sufficient ). We use the `git rebase` workflow.

### New User

Fork the repository. Clone it. Set the upstream.

```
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

where `N` is the number of commits to rebase. Then you just follow the instructions. Take care not to rebase through commits that are already on master of the upstream repo. Then submit a pull-request!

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

and then submit a pull request. When it's been merged, you can run

```
git fetch upstream
git rebase upstream/master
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