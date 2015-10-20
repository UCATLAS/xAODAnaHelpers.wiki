<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[BasicEventSelection.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h)](#basiceventselectionhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelpersbasiceventselectionh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Protected](#protected)
  - [Member methods](#member-methods)
  - [Trigger Information into HelpTreeBase](#trigger-information-into-helptreebase)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [BasicEventSelection.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h)


## Background
This algorithm performs the very basic event selection.
This should be the first algo in the algo chain.  It can create weighted and unweighted cutflow objects to be picked up downstream by other xAH algos, and your own. The selection applied in **data** only is: 

 1. GRL ( can be turned off )
 2. LAr Error
 3. Tile Error
 4. Core Flag

For **MC** only, the pileup reweight can be applied.

In **both** data and simulation the following cuts are applied
 1. the highest sum pT^2 PV has 2 or more tracks
 2. trigger requirements

For derivations the MetaData can be accessed and added to the cutflow for normalization

The parameters to control the trigger are described below.  If one wants to write out some of the trigger information into a tree using HelpTreeBase, flags must be set here.

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

### Public

These are variables that are meant to be publicly configurable. They are streamable (no `//!` at the end).

Config Option | Type | Variable | Default | Purpose
--------------|------|----------|---------|---------------
Debug | bool | m_debug | false | debug
TruthLevelOnly | bool | m_truthLevelOnly | false | protection when running on truth xAOD
**GRL** | | |
    ApplyGRL | bool | m_applyGRLCut | true | Apply GRL selection
    GRL | std::string | m_GRLxml | GRL file | path to xml
    GRLExclude | std::string | m_GRLExcludeList | Run numbers to skip GRL
**[PU Reweighting](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/ExtendedPileupReweighting)** | | |
    DoPileupReweighting | bool | m_doPUreweighting | false | re-weight pile-up profile (`<mu>`)
    LumiCalcFiles | std::string | m_lumiCalcFileNames | empty string | comma separated list of files (see TWiki) 
    PRWFiles | std::string | m_PRWFileNames | empty string | comma separated list of files (see TWiki)
    PUDefaultChannel | int | m_PU_default_channel | 0 | DefaultChannel  for PU tool (see TWiki)
**MetaData** | | |
    UseMetaData | bool | m_useMetaData | true | retrieve and save information on DAOD selection | 
    DerivationName | std::string | m_derivationName | "" | name of derivation
**Trigger Requirements ** | | |
    Trigger | std::string | m_triggerSelection | "" | Regexp expression to chose triggers to consider
    ApplyTriggerCut | bool | m_applyTriggerCut | false | skip events in which any trigger matching m_triggerSelection does not fire
**Trigger Info** | | | passed to HelpTreeBase via EventInfo
    StoreTrigDecision | bool | m_storeTrigDecisions | false | save string of fired triggers matching m_triggerSelection 
    StorePassL1 | bool | m_storePassL1 | false | save if any L1 trigger fired ("L1_.*")
    StorePassHLT | bool | m_storePassHLT | false | save if any HLT trigger fired ("HLT_.*")
    StoreTrigKeys | bool | m_storeTrigKeys | false | save master, L1, and HLT key
**Vertex** | | |
    VertexContainer  | std::string | m_vertexContainerName | "PrimaryVertices" | name of container
    ApplyPrimaryVertexCut | bool | m_applyPrimaryVertexCut | true | apply the cut or not
    NTrackForPrimaryVertex | int | m_PVNTrack | 2 | min number of tracks from *the* PV (Harmonized Cut)


### Protected

Protected member variables are accessible to algorithms that derive from us. Most of these exist because of repetitive usage. These should not be streamable (`//!` at the end).

Type | Variable | Default | Purpose
-----|----------|---------|---------
    GoodRunsListSelectionTool* |   m_gr | nullptr |
    CP::PileupReweightingTool* |  m_pileuptool | nullptr |
    TrigConf::xAODConfigTool*  |  m_trigConfTool | nullptr |
    Trig::TrigDecisionTool*    |  m_trigDecTool | nullptr |
    bool | m_isMC | set from EventInfo in initialize |
    int | m_eventCounter | 0 | 
    TH1D* m_histEventCount | nullptr | 
    uint64_t m_MD_initialNevents | N/A |
    uint64_t m_MD_finalNevents | N/A |
    double m_MD_initialSumW | N/A |
    double m_MD_finalSumW | N/A |
    double m_MD_initialSumWSquared | N/A |
    double m_MD_finalSumWSquared | N/A | 
    TH1D* m_cutflowHist | nullptr | holds histogram using event if desired 
    TH1D* m_cutflowHistW | nullptr  | holds histogram using event if desired 
    int m_cutflow_all | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_grl | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_lar | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_tile | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_core | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_npv | N/A set when cutflow setup | holds bin in cutflow for cut
    int m_cutflow_trigger | N/A set when cutflow setup | holds bin in cutflow for cut

## Member methods

No additional methods exists just for this class.

<!-- Return Type | Function | Args -->
<!-- ------------|----------|------ -->

## Trigger Information into HelpTreeBase
In order to get the trigger information into the output TTree please see HelpTreeBase documentation.
