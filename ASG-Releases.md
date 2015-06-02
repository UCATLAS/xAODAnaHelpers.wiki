<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [ASG Release for trunk development](#asg-release-for-trunk-development)
- [Current tags](#current-tags)
- [SVN Patches for buggy packages](#svn-patches-for-buggy-packages)
  - [Python Helper](#python-helper)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# ASG Release for trunk development

Please refer to the following [webpage](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisBase) to know the current status of ASG Base releases.

[master](https://github.com/UCATLAS/xAODAnaHelpers) for new developments, use **Base,2.1.32+** and **Base,2.3.12+**

# Current tags

tag | short description | releases
----|-------------------|---------
[00-03-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-03-00?order=date) | Run 2 base release | 2.3.12
[00-02-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-02?order=date) | DC14 ttH to multileptons analyis | Base,2.1.31
[00-02-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date) | |
[00-01-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-02?order=date) | mc15 dijet analysis |
[00-01-01](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-01?order=date) | dijet analysis |
[00-01-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-00?order=date) | |
[00-00-04](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-04?order=date) | general | Base,2.1.29; Base,2.1.30
[00-00-03](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-03?order=date) | general | Base,2.1.29; Base,2.1.30
[00-00-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-02?order=date) | general | Base,2.1.27
[00-00-01](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-01?order=date) | general | Base,2.0.23
[00-00-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-00?order=date) | general |

# SVN Patches for buggy packages

Sometimes it can happen to spot bugs in the ASG tools in a given release.

In case you find any (and you made sure they are actually bugs of the tools and not of your code!), please contact the xAODAnaHelpers developers via the mailing list.

If the bugs are easily fixable (i.e., change of few lines of code), then the recommended strategy to work around them (until they get fixed and made available in a following release) is to apply svn patches to locally checked out packages. The .diff files will be placed in `xAODAnaHelpers/data/`.

NOTE to the package developers: the naming convenition for the .diff files is `PACKAGE_NAME_Base.X.Y.Z.diff`. 

In some other cases, the CP tools people might release a new, fixed tag of their package, which however won't be included in the release until an updated one is deployed. So you'd need to now which packages to manually checkout.

## Python Helper

We made a python script to automatically checkout the needed packages and apply the patches (if there are any):

```
xAODAnaHelpers/scripts/checkoutASGtags.py
```

It must be executed *right after setting up the ASG release (remember to do rc find_packages afterwards!)*.

```
rcSetup Base,X.Y.Z.
python xAODAnaHelpers/scripts/checkoutASGtags.py X.Y.Z
rc find_packages
rc compile
```

If you do not need to switch to another release, there's no need to repeat the procedure after the first time. 

19/04/2015 -- At the moment the python script is available only for the trunk. For the currently available tags, you need to manually checkout:

```
rc checkout_pkg atlasoff/Reconstruction/egamma/egammaMVACalib/tags/egammaMVACalib-01-00-43
rc checkout_pkg atlasoff/Control/xAODRootAccess/tags/xAODRootAccess-00-01-04
source xAODAnaHelpers/scripts/ElectronEfficiencyCorrectionPatch_Base.X.Y.Z.sh
```

Make sure matches with the ASG used to build that tag.