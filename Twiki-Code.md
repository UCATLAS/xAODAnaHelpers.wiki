# Introduction

The xAOD EDM is sophisticated enough that to do an analysis one only needs modules to plug and play to pull the pieces of the EDM together.This package is a collection of tools exactly for that purpose.A separate area was created to demonstrate how to use this idea.

```
setupATLAS
rcSetup Base,X.Y.Z
rc checkout_pkg atlasinst/Institutes/UChicago/xAODAnaHelpers/trunk xAODAnaHelpers
```

or for a specific tag
```
rc checkout_pkg atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ xAODAnaHelpers
```

An analysis is done in steps with a `EL::Algorithm` running for each. For example, one algo is used to calibrate the jet collection, another to apply some selection cuts, and then a third algorithm can contain your analysis code to calculate something with the jets or one of the general plotting algorithms that will fill a configurable set of plots. A second jet calibrator and selector can be added to have a second jet collection at the same time. A base class for a tree has also been created with some standard branches and a way for the user to add more as well. The tree is configurable with the same options as the histograming classes. Each algorithm can be configured via a text file read by TEnv. Example for all are given and one can look for the "configure" function to see what options are available (also noted below). Development changes and help requests can be obtained on the e-group "atlas-sw-xAODAnaHelpersFW"

# ASG Release for trunk development

Please refer to the following [[AnalysisBase][webpage]] to know the current status of ASG Base releases.

   * xAODAnaHelpers/trunk : for new developments, use *Base,2.1.31* (Firstly, remember to check if patches/package tags are needed! See below)
# Current tags

Analysis-specific tags ;
   * :black_circle:% [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date][xAODAnaHelpers-00-02-02]] (tag for DC14 ttH to multileptons analyis. Base,2.1.31)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date][xAODAnaHelpers-00-02-00]]
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-02-00?order=date][xAODAnaHelpers-00-02-00]]
   * :black_circle:% [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-02?order=date][xAODAnaHelpers-00-01-02]] (tag for mc15 dijet analysis)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-01?order=date][xAODAnaHelpers-00-01-01]] (tag for dijet analysis)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-01-00?order=date][xAODAnaHelpers-00-01-00]]
General tags ;
   * :black_circle:% [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-04?order=date][xAODAnaHelpers-00-00-04]] (Base,2.1.29; Base,2.1.30)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-03?order=date][xAODAnaHelpers-00-00-03]] (Base,2.1.29; Base,2.1.30)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-02?order=date][xAODAnaHelpers-00-00-02]] (Base,2.1.27)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-01?order=date][xAODAnaHelpers-00-00-01]] (Base,2.0.23)
   * [[https://svnweb.cern.ch/trac/atlasinst/browser/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-00-00-00?order=date][xAODAnaHelpers-00-00-00]] <p> </p>
# SVN Patches for buggy packages

Sometimes it can happen to spot bugs in the ASG tools in a given release.

In case you find any (and you made sure they are actually bugs of the tools and not of your code!), please contact the xAODAnaHelpers developers via the mailing list.

If the bugs are easily fixable (i.e., change of few lines of code), then the recommended strategy to work around them (until they get fixed and made available in a following release) is to apply svn patches to locally checked out packages. The .diff files will be placed in:
```xAODAnaHelpers/data/```

NOTE to the package developers: the naming convenition for the .diff files is :
```PACKAGE_NAME_Base.X.Y.Z.diff ```

In some other cases, the CP tools people might release a new, fixed tag of their package, which however won't be included in the release until an updated one is deployed.

So you'd need to now which packages to manually checkout.

We made a python script to automatically checkout the needed packages and apply the patches (if there are any):
```xAODAnaHelpers/scripts/checkoutASGtags.py```

It must be executed *right after setting up the ASG release (remember to do rc find_packages afterwards!)*.

   * ```rcSetup Base,X.Y.Z.```
   * ```python xAODAnaHelpers/scripts/checkoutASGtags.py X.Y.Z  ```
   * ```rc find_packages```
   * ```rc compile``` <p> </p> If you do not need to switch to another release, there's no need to repeat the procedure after the first time. <p>%RED%NB: at the moment (19/04/2015) the python script is available<b> only for the trunk</b>. For the currently available tags, you need to manually checkout:%ENDCOLOR%</p> <p> </p>
   * %RED%rc checkout_pkg atlasoff/Reconstruction/egamma/egammaMVACalib/tags/egammaMVACalib-01-00-43%ENDCOLOR%
   * %RED%rc checkout_pkg atlasoff/Control/xAODRootAccess/tags/xAODRootAccess-00-01-04%ENDCOLOR%
   * %RED%source xAODAnaHelpers/scripts/ElectronEfficiencyCorrectionPatch_Base.X.Y.Z.sh (make sure matches with the ASG used to build that tag)%ENDCOLOR%
#
# Helpers Available

Each algorithm will retrieve a container from either TEvent or TStore and if an output container is specified, it is saved to the TStore object such that the following algorithms can access the container. TStore will manage the memory for the user.

## Event Selection
### :black_circle:% BasicEventSelection

This algorithm starts a cut flow histogram which can be picked up in downstream algorithms and applies the following selection:
   * GRL ( configurable, default : "$ROOTCOREBIN/data/xAODAnaHelpers/data12_8TeV.periodAllYear_DetStatus-v61-pro14-02_DQDefects-00-01-00_PHYS_StandardGRL_All_Good.xml" )
   * Pileup reweighting
   * Retrieve Metadata (e.g., the number of events of the file from which a DxAOD file was made)
   * Event cleaning ( LAr, Tile, Core )
   * Requires the leading sum pT PV to have N tracks ( number of tracks configurable, default : N=2 ) <p> </p>
## Managing Plots

There are three generic levels to include when building up an analysis that involves plotting:
   * <literal>HistogramManager</literal>
   * <literal>JetHists, ElectronHists, MuonHists, etc...</literal>
   * <literal>JetHistsAlgo, ElectronHistsAlgo, MuonHistsAlgo, etc...</literal> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> In order: <u>HistogramManager</u> should rarely be changed. This manages the histograms for you in *EventLoop* algorithms by initializing histograms and adding it to the worker. <u>JetHists</u>, etc are plotting classes to pre-define the set of plots you want to use for a given set of objects -- as well as how to plot them. Finally, <u>JetHistsAlgo</u>, etc... are *EventLoop* algorithms that you would include in your jobs and run to actually apply those plots. <p> </p> Feel free to scaffold a copy of what you need into a RC package <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p>
```
make_skeleton```

### :black_circle:% !HistogramManager

This is the base class from which all histogram management classes are made for Muons, Jets, Electrons, etcetera. It is meant to be flexible enough for someone to use it to create their own set of histograms to produce for an algorithm from scratch using the class.

In particular, the *book()* functions are overloaded for good reason - they all do the same thing except the number of arguments supplied tells us what kind of histogram you want to make: 1D, 2D, or 3D. All histograms take in a *name* and a *title* which get concatenated to provide the *stored name* of the histogram *(name+title)*. If you wish to use TDirectoryFiles automagically, append a forward-slash to the end of the *name*, such as "<b>AntiKt10/</b>". The *book()* function will create the histogram, set up the title, the labels, append it to *m_allHists*, and returns a pointer to the newly created histogram. The last argument is *sumw2* which tells the function whether to enable *sumw2()* for the histogram or not, this defaults to *true*. The order of the arguments are listed in the table.

| *Functions* | *Description* |
| !HistogramManager(std::string name, std::string detailStr) | Initialization of class |
| virtual ~HistogramManager() | Destructor |
| virtual EL::StatusCode initialize() | _See !ObjectHists.h (the generic subclass)._ You provide a list of all histograms you want to record in *m_allHists* inside this function. |
| virtual EL::StatusCode execute() | _See !ObjectHists.h (the generic subclass)._ You provide the logic for computing the variables you wish to *Fill* in the histograms with. |
| virtual EL::StatusCode finalize() | _See !ObjectHists.h (the generic subclass)._ You provide any closing logic that is needed for more complicated histograms, not usually needed. |
| void record(EL::Worker* wk) | Record all histograms from *m_allHists* to the worker, usually by *wk()-&gt;addOutput(histogram)*. |
| !TH1F* book( <p>std::string name, std::string title,<br />std::string xlabel, int xbins, double xlow, double xhigh,<br />bool sumw2 = true</p> <p>)</p> | Initialize a !TH1F histogram and record it in *m_allHists*. Inputs are the name, hist title, an x-axis label, xbins, xmin, and xmax. |
| !TH2F* book( <p>std::string name, std::string title,<br />std::string xlabel, int xbins, double xlow, double xhigh,<br />std::string ylabel, int ybins, double ylow, double yhigh,<br />bool sumw2 = true</p> <p>)</p> | Initialize a !TH2F histogram and record it in *m_allHists*. Inputs are the name, hist title, an x-axis label, xbins, xmin, xmax; y-axis label, ybins, ymin, and ymax. |
| !TH3F* book( <p>std::string name, std::string title,<br />std::string xlabel, int xbins, double xlow, double xhigh,<br />std::string ylabel, int ybins, double ylow, double yhigh,<br />std::string zlabel, int zbins, double zlow, double zhigh,<br />bool sumw2 = true</p> <p>)</p> | Initialize a !TH3F histogram and record it in *m_allHists*. Inputs are the name, hist title, an x-axis label, xbins, xmin, and xmax; y-axis label, ybins, ymin, ymax; z-axis label, zbins, zmin, and zmax. |
| *Variables* | *Description* |
| std::string m_name | Name of the group of plots being made |
| std::string m_detailStr | A list of options to specify what kinds of things to plot, such as _kinematic_ or _resolution_, etc. See a specific documentation such as <b>JetHists.h/cxx </b>for more information. |
| std::vector&lt; TH1* &gt; m_allHists | A container holding all of the generated histograms, we loop over this to record it to the EL::worker output. |
| std::string name | Name of the group of plots being made, most people write *book(m_name, ...)* but we allow flexibility if it needs it. |
| std::string title | The title of the plot, such as *jetPt*, etcetera. |
| std::string xlabel | The label of the x-axis, sets it via *hist-&gt;GetXaxis()-&gt;SetTitle(xlabel)* |
| int xbins | The number of bins between *xlow* and *xhigh* |
| double xlow<b><br /></b> | The minimum value of the histogram along the x-axis |
| double xhigh | The maximum value of the histogram along the x-axis |
| std::string ylabel | The label of the y-axis, sets it via *hist-&gt;GetYaxis()-&gt;SetTitle(ylabel)* |
| int ybins | The number of bins between *ylow* and *yhigh* |
| double ylow | The minimum value of the histogram along the y-axis |
| double yhigh | The maximum value of the histogram along the y-axis |
| std::string zlabel | The label of the z-axis, sets it via *hist-&gt;GetZaxis()-&gt;SetTitle(zlabel)* |
| int zbins | The number of bins between *zlow* and *zhigh* |
| int zlow | The minimum value of the histogram along the z-axis |
| int zhigh | The maximum value of the histogram along the z-axis |
| bool sumw2<b><br /></b> | *DEFAULT: true*. This will run *hist-&gt;Sumw2()* if true, else it doesn't. |
### :black_circle:% !ObjectHists

 This is a class that predefines all the histograms, defines the *execute* function which fills in the histograms for you, given an object or a collection of objects, and handles a lot of other logic. This class extends *HistogramManager*.

| *Functions* | *Description* |
| !ObjectHists(std::string name, std::string detailStr) | Initialization of class, calls *HistogramManager(name, detailStr)* |
| ~ObjectHists(); | Destructor |
| EL::StatusCode initialize(); | Builds a list of histograms for plotting, using detailStr, call this in *EL::histInitialize()* |
| EL::StatusCode execute(const xAOD::ObjectContainer * objects, float eventWeight); | Fill in the histograms using a container of objects, usually just calls *execute(object, eventWeight)* inside a loop |
| EL::StatusCode execute(const xAOD::Object* object, float eventWeight); | Fill in the histograms for the given object |
| *Variables* | *Description* |
| std::string name | Name of the group of plots being made |
| std::string detailStr | A list of options to specify what kinds of things to plot, such as _kinematic_ or _resolution_, etc. See a specific documentation such as <b>JetHists.h/cxx </b>for more information. |
| const xAOD::ObjectContainer* objects | A container of objects that you pass in to plot information about. In most cases, this ends up being *DataVector&lt;const xAOD::Object*&gt;* which is like a *std::vector*. |
| const xAOD::Object* object | An object that you want to plot information about. |
### :black_circle:% !ObjectHistsAlgo

 This is an EL Algorithm.

## Jet Related
### :black_circle:% JetCalibrator

This creates a shallow copy of a jet collection in order to calibrate the user specified collection.The jet cleaning tool is also run with each jet being decorated with the output of the cleaning tool.The decoration is an int named "cleanJet".The following configurable parameters are available: %BR%
   * InputContainer : Input jet container name ( i.e. AntiKt4EMTopoJets )
   * OutputContainer: Name of shallow copy container holding the calibrated jet collection decorated with the jet cleaning tool decision
   * Sort: Sort in pT order after calibration <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following parameters control the JetCalibrationTool ( see [[ApplyJetCalibration2014][here]] )
   * JetAlgorithm : Jet Algorithm name ( i.e. AntiKt4TopoEM )
   * CalibSequence: Calibration Sequence ( default : "JetArea_Residual_Origin_EtaJES_GSC" with "_Insitu" added to the end for data )
   * ConfigFileData: Data calibration file ( default : "JES_Full2012dataset_Preliminary_MC14.config" )
   * ConfigFileFullSim: Full Sim MC calibration file ( default : "JES_Full2012dataset_May2014.config" )
   * ConfigFileAFII: AFII MC calibration file ( default : "JES_Full2012dataset_AFII_January2014.config" ) <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following parameters control the JetCleaningTool ( see [[https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetMissingEtID/JetSelectorTools/trunk/README.rst][here]] )
   * JetCalibCutLevel: cut level ( default : "MediumBad" ) <p> </p> <p> </p>
#### Example Configuration Files
   * jetCalib_AntiKt4TopoEMCalib.config <p> </p>
### :black_circle:% JetSelector

This algorithm does a basic jet selection.The following are the basic configuration variables: %BR%
   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of jets to process ( default : -1 which is all )
   * PassMax /PassMin: Max or min number of jets required to pass the selection ( default : no cut ) <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following are the parameters used to select jets:
   * CleanJets: Fail jets that did not pass the jet cleaning criteria (evaluated in the JetCalibrator) (values: True/False, default: True)
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * massMax/massMin: Min/Max mass ( default: no cut )
   * rapidityMax/rapidityMin: Min/Max rapidity cut ( default: no cut ) <p> </p> <p> </p>
#### Example Configuration Files
   * jetSelect_clean.config
   * jetSelect_signal.config <p> </p>
### :black_circle:% JetHists and JetHistsAlgo

JetHists is a class of histograms for jet variables. In the constructor one gives a name which is used as the first half of the name of all the histograms in the class and the detail string which determines which plots are made. One can declare a JetHists object in the event selection algorithm and fill the hists with every jet in a collection or pick jets by hand to fill histograms.This is done in the example event selection described below. JetHistsAlgo is a algorithm that holds a JetHists object and fills it with every jet in the user specified container.

#### Example Configuration Files
   * jetPlots_all.config
   * jetPlots_signal.config <p> </p>
#### Pre-defined Histograms

The following lists the available plots when given a detail string. Those that are defined as defaults will always be included, no matter what. You can add more groups of plots simply by adding the appropriate blob to the configuration line.

| *Detail String* | *Plots Available* |
| default | Pt, Eta, Phi, M, E, Rapidity |
| kinematic | Px, Py, Pz, N90Cell, N90Const, HECf, EMf, actArea, centroidR |
| clean | Time, LArQuality, hecq, negE, avLArQF, bchCorrCell, chf |
| resolution | GhostTruthPt, Pt vs Resolution, GhostTruthPt vs Resolution |
## Muon Related
### :large_blue_circle:% MuonCalibrator

This creates a shallow copy of a muon collection in order to calibrate the user specified collection.The following configurable parameters are available: %BR%
   * InputContainer : Input muon container name
   * OutputContainer: Name of shallow copy container holding the calibrated muon collection.
   * Apply systematics on muon calibration
   * Sort: Sort in pT order after calibration <p> </p>
#### Example Configuration Files
   * muonCalib.config <p> </p>
### :red_circle:% MuonEfficiencyCorrector

### :black_circle:% MuonSelector

This algorithm does a basic muon selection.See [[%SCRIPTURL{"view"}%auth/AtlasProtected/MCPAnalysisGuidelinesDC14][here]] for more information.The following are the basic configuration variables: %BR%

   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of muon to process ( default : -1 which is all )
   * Sort : Sort objects before selecting ( default : False )
   * PassMax /PassMin: Max or min number of muons required to pass the selection ( default : no cut ) <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following are the parameters used to select muons: %BR%
   * MuonQuality: Muon Quality required (values: Tight, Medium, Loose, VeryLoose, default: Medium)
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * d0sigMax: cut on magnitude of transverse impact parameter significance ( default: no cut )
   * z0sinthetaMax: cut on magnitude of &lt;latex&gt; z_{0}*sin(\theta)&lt;/latex&gt; ( default: no cut ) <p> </p> <p> </p> <p> </p>
#### Example Configuration Files
   * muonSelect_signal.config
### :red_circle:% MuonHists and MuonHistsAlgo

Not available but should follow the same structure as JetHists and JetHistsAlgo

## Electron Related
### :black_circle:% ElectronCalibrator

This creates a shallow copy of a electron collection in order to calibrate the user specified collection.See [[%SCRIPTURL{"view"}%auth/AtlasProtected/ElectronPhotonFourMomentumCorrection][here]] for more information.The following configurable parameters are available: %BR%
   * InputContainer : Input electron container name.
   * OutputContainer: Name of shallow copy container holding the calibrated electron collection
   * Systematics on electron calibration
   * Sort: Sort in pT order after calibration <p> </p> <p> </p> <p> </p>
#### Example Configuration Files
   * electronCalib.config <p> </p> <p> </p>
### :black_circle:% [[ElectronSelector][Electron]] EfficiencyCorrector

This algorithm applies efficiency scale factors to each electron. Systematics variations are accounted for as additional xAOD SF decorations saved for each electron

### :black_circle:% ElectronSelector

This algorithm does a basic electron selection.For more information see [[%SCRIPTURL{"view"}%auth/AtlasProtected/ElectronPhotonSelectorTools][here for selector tool]] and [[https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronIsolationSelectionTool]here for isolation selection tool]].The following are the basic configuration variables: %BR%
   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of electrons to process ( default : -1 which is all )
   * Sort : Sort objects before selecting ( default : False )
   * PassMax /PassMin: Max or min number of electrons required to pass the selection ( default : no cut ) <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following are the parameters used to select electrons: %BR%
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * d0sigMax: cut on magnitude of transverse impact parameter significance ( default: 4.0 )
   * z0Max: cut on magnitude of &lt;latex&gt; z_{0}*sin(\theta)&lt;/latex&gt; ( default: 10.0 )
   * VetoCrack: veto objects in the crack region ( default : true ) <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> The following are used for isolation selection: %BR%
   * UseRelativeIso: If true then cut on relative isolation i.e. "ptcone20 / pt" ( default : true )
   * CaloBasedIsoType: Calculation method and cone size for calorimeter based isolation ( default : etcone20 )
   * CaloBasedIsoCut: ( default : 0.05 )
   * TrackBasedIsoType: Calculation method and cone size for ID based isolation ( default : ptcone20 )
   * TrackBasedIsoCut: ( default : 0.05 ) <p> </p> <p> </p> <p> </p>
#### Example Configuration Files
   * electronSelect_signal.config <p> </p>
### :red_circle:% ElectronHists and ElectronHistsAlgo

Not available but should follow the same structure as JetHists and JetHistsAlgo.

## HelperFunctions

A file of simple helper functions contains useful things that might be shared between analyses.The list of functions is small at the moment but will grow.Currently the available function are:
   * passPrimaryVertexSelection: used in BasicEventSelection to look if the largest sum pT vertex has the desired number of tracks
   * countPrimaryVerticies: returns the number of PVs with more than a given number of tracks
   * getPrimaryVertex: gets the largest sum pT primary vertex
   * sort_pt: sorts a collection of IParticles using "pt()"
## HelperClasses

A file of simple helper classes contains useful things that might be shared between analyses.The list of functions is small at the moment but will grow.Currently the available function are:
   * EnumParser: a class used to map strings to equivalent enums (useful to read in "literal" configuration flags from .config files)
## NTuple Creation
   * :black_circle:% HelpTreeBase: A basic tree interface. The user makes a class derived from this one and can add custom branches. Common branches are already defined and can be turned on and off as needed.
# Working Demonstrations

## MultiAlgoExample

This is all put together in this example:
```
svn co svn+ssh://svn.cern.ch/reps/atlas-gfacini/gfacini/MultiAlgoExample/trunk MultiAlgoExample```

Looking in MultiAlgoExample /util/testMulti.cxx you will see each algorithm being setup starting at line 45
```
  // Add jet calibrator
  JetCalibrator* jetCalib = new JetCalibrator("jetCalib_AntiKt4TopoEM","./MultiAlgoExample/data/jetCalib_AntiKt4TopoEMCalib.config");```

then the algorithms are given to the job after line
```   // ADD ALGOS TO JOB

  job.algsAdd( baseEventSel );
  job.algsAdd( jetCalib );
  job.algsAdd( muonCalib );
  job.algsAdd( electronCalib );
  job.algsAdd( jetSelect_signal );
  job.algsAdd( bjetSelect_signal );
  job.algsAdd( muonSelect_signal );
  job.algsAdd( electronSelect_signal );
  job.algsAdd( alg );
  if(m_runPlots) {
    job.algsAdd( jetPlots_all );
    job.algsAdd( jetPlots_signal );
  }```

## Scaffolding Code

Scaffolding is available in xAODAnaHelpers. It is a python script that allows a user to drop in pieces of our package into their package with very little effort. Below, we copy/paste the output help description you get when you execute xAH_scaffold.py -h. This comes with a config python script which details which files are being used for each particular formula defined. This will also check that your cmt/Makefile.RootCore and your Root/LinkDef.h files are correct based on what is being put in the package.
```
$ xAH_scaffold.py -h
usage: xAH_scaffold.py [-h] [--force]

                       {xAODAnaHelpers, (other packages)}
                       name {plot, (other formulas)}

Scaffolding for xAOD Analysis Helpers

positional arguments:
  {xAODHelpers,JetSubStructureUtils,xAODAnaHelpers,xAODDumper}
                        what package to scaffold into, e.g. xAODAnaHelpers
  name                  the name of the file & class, e.g. Jet or Track. We
                        automatically append appropriate names to the end to
                        be consistent with xAODAnaHelpers naming scheme.
  {plot}                what kind of file to scaffold, e.g. plots

optional arguments:
  -h, --help            show this help message and exit
  --force               force overwrite of existing files, default=False```

The following table dictates the positional arguments for the scaffolding code

| *Positional Arguments* | *Description* |
| package name | Input the package you want to insert code into, such as MyFirstPackage. It will only allow available packages it can see.  |
| name | The name of the set of files you wish to attach. For example, if you choose to scaffold plotting code, setting the name Jet will produce files such as JetHists and JetHistsAlgo across the board. It will automatically append to this name to match with the naming conventions set through xAODAnaHelpers.  |
| type | This is the formula you wish to scaffold, such as plotting. The formulas are defined in the python file: xAODAnaHelpers/scripts/config.  |
| *Optional Arguments* | *Description* |
| --force | This tells the script to force an overwrite of potential existing files when scaffolding. By default, the scaffolder will be protective of your code and not remove anything it doesn't have to. |
# Package Development

## Outstanding Items

| *Status* | *Name* | *Description* | *Assignee* |
|----------|--------|---------------|------------|
| :red_circle:% | Tau Related Helpers | If necessary | |
| :red_circle:% | MET | if necessary | |
| :black_circle:% | Overlap removal | wrapper of AssociationUtils ASG O.R. tool | Marco |
| :black_circle:% | Jet Reclustering | A helper to recluster jets using Asg_FastJet | Giordon |
| :large_blue_circle:% | Track Related Helpers | | John Alison |
| :red_circle:% | SkimmyDumping | Event Skimming and xAOD Outputs | Giordon |
| :red_circle:% | HelpTreeBase::HelpTreeBase | Use xAOD::TEvent* event | |
| :red_circle:% | HelpTreeBase::FillElectrons | Fill it in | |
| :red_circle:% | HelpTreeBase::FillFatJets | Fill it in | |
| :black_circle:% | Helpers for Muon Efficiency SF tool | | Marco |
| :red_circle:% | Muon associated systematics | | Marco |
| :black_circle:% | JetCalibrator | | Marco |
| :black_circle:% | MuonSelector | | Marco |
| :black_circle:% | ElectronSelector | | Marco |
| :large_blue_circle:% | HelperFunctions | | Marco, Giordon |
| :black_circle:% | Pileup Reweighting | | |
| :red_circle:% | Trigger Decision and Trigger Object-Matching | no trigger stuff in DC14 | Marco |
| :red_circle:% | Trigger efficiency SFs (and syst) | | Marco |
| :red_circle:% | Add EventInfoContainerName configuration | CxAODs have them named "EventInfo__Nominal" | Giordon |
| :red_circle:% | Remove initializeUser and executeUser from histogram stuff | Shouldn't be there | Giordon |
| :red_circle:% | Update all histogram classes to use StatusCode | EL::StatusCode does not have an isSuccess() method and would be helpful to wrap this in RETURN_CHECK | Giordon |
If you are interested in lending a hand - please let us know!

## Development Workflow

Anyone wishing to edit the code will be granted SVN access granted to anyone, but please edit with care since many people are using this package.For developing, make a devbranch as described below. After the code is ready and structural changes have been vetted on the mailing list, merge the devbranch into the trunk.Changes should be tested properly ( "it compiles" is not sufficient ).

Before making any major changes, make a new devbranch based on the current trunk
```
 svn copy <path>/trunk <path>/devbranches/<username>```

Checkout the devbranch
```
svn co <path>/devbranches/<username> <package name>```

Now make your changes, committing code as you go along on a regular basis to your devbranch. When you think it is ready and tested to move to the trunk, make sure you've done a final commit, and then switch your local repository back to the trunk and merge in your devbranch
```
svn switch <path>/trunk
svn merge --reintegrate <path>/devbranches/<username>```

Resolve any merge conflicts, test again, and then commit to the trunk. At this point you'll need to rebase your branch if you want to keep using it:
```
svn delete <path>/devbranches/<username>
svn copy <path>/trunk <path>/devbranches/<username>```

## Optimizations

Below is an incomplete list of optimizations one should take care to use in the code.

### Decorations

As a follow-up on the discussions in yesterday's meeting, xAOD decorations can be assigned and read more efficiently defining an decorators/accessors, since auxdata requires a string-comparison search for the correct branch on every call, whereas the static accessor finds this once and then no longer has the overhead.

You can define an AuxElement::Decorator like this:
```
static SG::AuxElement::Decorator<char> dec_baseline("baseline");```

which then can be used as follow:
```
dec_baseline(input) = isbaseline;```

and then in your code you can replace:
```
input.auxdecor<char>(?baseline");```

by
```
dec_baseline(input);```

These are the relevant lines of code inside SUSYObjDef _xAOD:

   * https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-14/Root/SUSYObjDef_xAOD.cxx#L17
   * https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-14/Root/SUSYObjDef_xAOD.cxx#L595 <p> </p> In SUSYToolsTester there is also an example of an AuxElement::Accessor like this: <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p> <p> </p>
```
static SG::AuxElement::Accessor<int> acc_truthType("truthType");
if (acc_truthType.isAvailable(*trackParticle)  ) muonTruthType = acc_truthType(*trackParticle);```

in:

   * https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/SUSYPhys/SUSYTools/tags/SUSYTools-00-05-00-14/util/SUSYToolsTester.cxx#L428 <p> </p> <p> </p> Note that the difference between accessors and decorators is that accessors are for auxdata branches in general but will not let you modify a const object, whereas Decorators permit adding information to const collections. <p> </p>
### TString versus std::string

I've noticed that TString slows us down a little bit, so try to use std::string where possible. Code changes and equivalencies look like
```
m_inContainerName.IsNull()
m_inContainerName.empty()

m_event->retrieve(jets, m_inContainerName.Data());
m_event->retrieve(jets, m_inContainerName);

Info("%s", m_inContainerName.Data());
Info("%s", m_inContainerName.c_str());```
