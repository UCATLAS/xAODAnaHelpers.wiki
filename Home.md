<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Helpers Available](#helpers-available)
  - [Event Selection](#event-selection)
    - [BasicEventSelection](#basiceventselection)
  - [Jet Related](#jet-related)
    - [JetCalibrator](#jetcalibrator)
      - [Example Configuration Files](#example-configuration-files)
    - [JetSelector](#jetselector)
      - [Example Configuration Files](#example-configuration-files-1)
    - [JetHists and JetHistsAlgo](#jethists-and-jethistsalgo)
      - [Example Configuration Files](#example-configuration-files-2)
  - [Muon Related](#muon-related)
    - [MuonCalibrator](#muoncalibrator)
      - [Example Configuration Files](#example-configuration-files-3)
    - [MuonEfficiencyCorrector](#muonefficiencycorrector)
    - [MuonSelector](#muonselector)
      - [Example Configuration Files](#example-configuration-files-4)
    - [MuonHists and MuonHistsAlgo](#muonhists-and-muonhistsalgo)
  - [Electron Related](#electron-related)
    - [ElectronCalibrator](#electroncalibrator)
      - [Example Configuration Files](#example-configuration-files-5)
    - [ElectronEfficiencyCorrector](#electronefficiencycorrector)
    - [ElectronSelector](#electronselector)
      - [Example Configuration Files](#example-configuration-files-6)
    - [ElectronHists and ElectronHistsAlgo](#electronhists-and-electronhistsalgo)
  - [HelperFunctions](#helperfunctions)
  - [HelperClasses](#helperclasses)
  - [NTuple Creation](#ntuple-creation)
- [Working Demonstrations](#working-demonstrations)
  - [MultiAlgoExample](#multialgoexample)
  - [Scaffolding Code](#scaffolding-code)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Welcome to the xAODAnaHelpers wiki! This is an xAOD Analysis framework built for Run 2 of ATLAS. Our original twiki is here: https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/XAODAnaHelpers

# Introduction

The xAOD EDM is sophisticated enough that to do an analysis one only needs modules to plug and play to pull the pieces of the EDM together.This package is a collection of tools exactly for that purpose.A separate area was created to demonstrate how to use this idea.

```
setupATLAS
rcSetup Base,X.Y.Z
git clone https://github.com/UCATLAS/xAODAnaHelpers
```

or for a specific tag

```
rc checkout_pkg atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ xAODAnaHelpers
```

An analysis is done in steps with a `EL::Algorithm` running for each. For example, one algo is used to calibrate the jet collection, another to apply some selection cuts, and then a third algorithm can contain your analysis code to calculate something with the jets or one of the general plotting algorithms that will fill a configurable set of plots. A second jet calibrator and selector can be added to have a second jet collection at the same time. A base class for a tree has also been created with some standard branches and a way for the user to add more as well. The tree is configurable with the same options as the histograming classes. Each algorithm can be configured via a text file read by TEnv. Example for all are given and one can look for the "configure" function to see what options are available (also noted below). Development changes and help requests can be obtained on the e-group "atlas-sw-xAODAnaHelpersFW"



# Helpers Available

Each algorithm will retrieve a container from either TEvent or TStore and if an output container is specified, it is saved to the TStore object such that the following algorithms can access the container. TStore will manage the memory for the user.

## Event Selection

### BasicEventSelection

This algorithm starts a cut flow histogram which can be picked up in downstream algorithms and applies the following selection:
   * GRL ( configurable, default : "$ROOTCOREBIN/data/xAODAnaHelpers/data12_8TeV.periodAllYear_DetStatus-v61-pro14-02_DQDefects-00-01-00_PHYS_StandardGRL_All_Good.xml" )
   * Pileup reweighting
   * Retrieve Metadata (e.g., the number of events of the file from which a DxAOD file was made)
   * Event cleaning ( LAr, Tile, Core )
   * Requires the leading sum pT PV to have N tracks ( number of tracks configurable, default : N=2 )

## Jet Related

### JetCalibrator

This creates a shallow copy of a jet collection in order to calibrate the user specified collection.The jet cleaning tool is also run with each jet being decorated with the output of the cleaning tool.The decoration is an int named "cleanJet".The following configurable parameters are available:
   * InputContainer : Input jet container name ( i.e. AntiKt4EMTopoJets )
   * OutputContainer: Name of shallow copy container holding the calibrated jet collection decorated with the jet cleaning tool decision
   * Sort: Sort in pT order after calibration

The following parameters control the [JetCalibrationTool](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/ApplyJetCalibration2014)
   * JetAlgorithm : Jet Algorithm name ( i.e. AntiKt4TopoEM )
   * CalibSequence: Calibration Sequence ( default : "JetArea_Residual_Origin_EtaJES_GSC" with "_Insitu" added to the end for data )
   * ConfigFileData: Data calibration file ( default : "JES_Full2012dataset_Preliminary_MC14.config" )
   * ConfigFileFullSim: Full Sim MC calibration file ( default : "JES_Full2012dataset_May2014.config" )
   * ConfigFileAFII: AFII MC calibration file ( default : "JES_Full2012dataset_AFII_January2014.config" )

The following parameters control the [JetCleaningTool](https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetMissingEtID/JetSelectorTools/trunk/README.rst)
   * JetCalibCutLevel: cut level ( default : "MediumBad" )

#### Example Configuration Files
   * jetCalib_AntiKt4TopoEMCalib.config

### JetSelector

This algorithm does a basic jet selection.The following are the basic configuration variables:
   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of jets to process ( default : -1 which is all )
   * PassMax /PassMin: Max or min number of jets required to pass the selection ( default : no cut )

The following are the parameters used to select jets:
   * CleanJets: Fail jets that did not pass the jet cleaning criteria (evaluated in the JetCalibrator) (values: True/False, default: True)
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * massMax/massMin: Min/Max mass ( default: no cut )
   * rapidityMax/rapidityMin: Min/Max rapidity cut ( default: no cut )

#### Example Configuration Files
   * jetSelect_clean.config
   * jetSelect_signal.config

### JetHists and JetHistsAlgo

JetHists is a class of histograms for jet variables. In the constructor one gives a name which is used as the first half of the name of all the histograms in the class and the detail string which determines which plots are made. One can declare a JetHists object in the event selection algorithm and fill the hists with every jet in a collection or pick jets by hand to fill histograms.This is done in the example event selection described below. JetHistsAlgo is a algorithm that holds a JetHists object and fills it with every jet in the user specified container.

#### Example Configuration Files
   * jetPlots_all.config
   * jetPlots_signal.config


## Muon Related

### MuonCalibrator

This creates a shallow copy of a muon collection in order to calibrate the user specified collection.The following configurable parameters are available:
   * InputContainer : Input muon container name
   * OutputContainer: Name of shallow copy container holding the calibrated muon collection.
   * Apply systematics on muon calibration
   * Sort: Sort in pT order after calibration
#### Example Configuration Files
   * muonCalib.config

### MuonEfficiencyCorrector

### MuonSelector

This algorithm does a basic muon selection.See [[%SCRIPTURL{"view"}%auth/AtlasProtected/MCPAnalysisGuidelinesDC14][here]] for more information.The following are the basic configuration variables:

   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of muon to process ( default : -1 which is all )
   * Sort : Sort objects before selecting ( default : False )
   * PassMax /PassMin: Max or min number of muons required to pass the selection ( default : no cut )

The following are the parameters used to select muons:
   * MuonQuality: Muon Quality required (values: Tight, Medium, Loose, VeryLoose, default: Medium)
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * d0sigMax: cut on magnitude of transverse impact parameter significance ( default: no cut )
   * z0sinthetaMax: cut on magnitude of `z_{0}*sin(\theta)` ( default: no cut )

#### Example Configuration Files
   * muonSelect_signal.config

### MuonHists and MuonHistsAlgo

Not available but should follow the same structure as JetHists and JetHistsAlgo

## Electron Related

### ElectronCalibrator

This creates a shallow copy of a electron collection in order to calibrate the user specified collection.See [ElectronPhotonFourMomentumCorrection](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronPhotonFourMomentumCorrection) for more information. The following configurable parameters are available:
   * InputContainer : Input electron container name.
   * OutputContainer: Name of shallow copy container holding the calibrated electron collection
   * Systematics on electron calibration
   * Sort: Sort in pT order after calibration

#### Example Configuration Files
   * electronCalib.config

### ElectronEfficiencyCorrector

This algorithm applies efficiency scale factors to each electron. Systematics variations are accounted for as additional xAOD SF decorations saved for each electron

### ElectronSelector

This algorithm does a basic electron selection.For more information see [ElectronPhotonSelectorTools](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronPhotonSelectorTools) and [ElectronIsolationSelectionTool](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronIsolationSelectionTool). The following are the basic configuration variables:
   * InputContainer : Name of input container
   * DecorateSelectedObjects : Decorate passing objects with 1 and failing with 0 with int named ="passSel" ( default : True )
   * CreateSelectedContainer : Create an output container of objects passing selection using "SG::VIEW_ELEMENTS" ( default : False )
   * OutputContainer : Name of output container if one is requested
   * NToProcess : Number of electrons to process ( default : -1 which is all )
   * Sort : Sort objects before selecting ( default : False )
   * PassMax /PassMin: Max or min number of electrons required to pass the selection ( default : no cut )

The following are the parameters used to select electrons:
   * pTMax/pTMin: Min/Max pT cut to be specified in MeV ( default: no cut )
   * etaMax/etaMin: Min/Max eta cut ( default: no cut )
   * d0sigMax: cut on magnitude of transverse impact parameter significance ( default: 4.0 )
   * z0Max: cut on magnitude of &lt;latex&gt; z_{0}*sin(\theta)&lt;/latex&gt; ( default: 10.0 )
   * VetoCrack: veto objects in the crack region ( default : true )

The following are used for isolation selection:
   * UseRelativeIso: If true then cut on relative isolation i.e. "ptcone20 / pt" ( default : true )
   * CaloBasedIsoType: Calculation method and cone size for calorimeter based isolation ( default : etcone20 )
   * CaloBasedIsoCut: ( default : 0.05 )
   * TrackBasedIsoType: Calculation method and cone size for ID based isolation ( default : ptcone20 )
   * TrackBasedIsoCut: ( default : 0.05 )

#### Example Configuration Files
   * electronSelect_signal.config

### ElectronHists and ElectronHistsAlgo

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
   * HelpTreeBase: A basic tree interface. The user makes a class derived from this one and can add custom branches. Common branches are already defined and can be turned on and off as needed.

# Working Demonstrations

## MultiAlgoExample

This is all put together in this example:

```
svn co svn+ssh://svn.cern.ch/reps/atlas-gfacini/gfacini/MultiAlgoExample/trunk MultiAlgoExample
```

Looking in MultiAlgoExample /util/testMulti.cxx you will see each algorithm being setup starting at line 45

```c++
  // Add jet calibrator
  JetCalibrator* jetCalib = new JetCalibrator("jetCalib_AntiKt4TopoEM","./MultiAlgoExample/data/jetCalib_AntiKt4TopoEMCalib.config");
```

then the algorithms are given to the job after line
```c++
   // ADD ALGOS TO JOB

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
  }
```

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
  --force               force overwrite of existing files, default=False
```

The following table dictates the positional arguments for the scaffolding code

| *Positional Arguments* | *Description* |
|------------------------|---------------|
| package name | Input the package you want to insert code into, such as MyFirstPackage. It will only allow available packages it can see.  |
| name | The name of the set of files you wish to attach. For example, if you choose to scaffold plotting code, setting the name Jet will produce files such as JetHists and JetHistsAlgo across the board. It will automatically append to this name to match with the naming conventions set through xAODAnaHelpers.  |
| type | This is the formula you wish to scaffold, such as plotting. The formulas are defined in the python file: xAODAnaHelpers/scripts/config.  |
| *Optional Arguments* | *Description* |
| --force | This tells the script to force an overwrite of potential existing files when scaffolding. By default, the scaffolder will be protective of your code and not remove anything it doesn't have to. |
