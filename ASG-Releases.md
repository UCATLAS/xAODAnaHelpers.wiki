# ASG Release for trunk development

Please refer to the following [webpage](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisBase) to know the current status of ASG Base releases.

   * xAODAnaHelpers/trunk : for new developments, use *Base,2.1.31* (Firstly, remember to check if patches/package tags are needed! See below)
# Current tags

Analysis-specific tags ;
   * [xAODAnaHelpers-00-02-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date) (tag for DC14 ttH to multileptons analyis. Base,2.1.31)
   * [xAODAnaHelpers-00-02-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date)
   * [xAODAnaHelpers-00-02-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date)
   * [xAODAnaHelpers-00-01-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-02?order=date) (tag for mc15 dijet analysis)
   * [xAODAnaHelpers-00-01-01](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-01?order=date) (tag for dijet analysis)
   * [xAODAnaHelpers-00-01-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-00?order=date)
General tags ;
   * [xAODAnaHelpers-00-00-04](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-04?order=date) (Base,2.1.29; Base,2.1.30)
   * [xAODAnaHelpers-00-00-03](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-03?order=date) (Base,2.1.29; Base,2.1.30)
   * [xAODAnaHelpers-00-00-02](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-02?order=date) (Base,2.1.27)
   * [xAODAnaHelpers-00-00-01](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-01?order=date) (Base,2.0.23)
   * [xAODAnaHelpers-00-00-00](https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-00?order=date)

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

**NB: at the moment (19/04/2015) the python script is available only for the trunk. For the currently available tags, you need to manually checkout:

```
rc checkout_pkg atlasoff/Reconstruction/egamma/egammaMVACalib/tags/egammaMVACalib-01-00-43%ENDCOLOR%
rc checkout_pkg atlasoff/Control/xAODRootAccess/tags/xAODRootAccess-00-01-04%ENDCOLOR%
source xAODAnaHelpers/scripts/ElectronEfficiencyCorrectionPatch_Base.X.Y.Z.sh (make sure matches with the ASG used to build that tag)
```