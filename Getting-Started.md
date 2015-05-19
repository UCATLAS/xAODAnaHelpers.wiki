So you're here. How do you start getting the code? First, let's clone the repository locally

```
git clone https://github.com/UCATLAS/xAODAnaHelpers
```

At this point, you have the FULL state of the code. You can run `git log` to view the recent changes (no more ChangeLog!). You can run `git tag` to view all current tags.

## Getting tag XX-YY-ZZ

So now you want to check out a specific tag. We will provide tags on the svn as well as on github. If you are using git, then you can switch between tags in the same folder in seconds. If you are using svn, you need to redownload the full tag.

### With git
```
git checkout -b XX-YY-ZZ tags/XX-YY-ZZ
```
This switches you from master to a branch of the given version.

### With svn

```
svn co svn+ssh://svn.cern.ch/reps/atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ xAODAnaHelpers
```
This will download the full tag from svn for you.

### With RootCore

```
rc checkout_pkg atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ
```
This uses the svn call, but it is a little less verbose :smile: 