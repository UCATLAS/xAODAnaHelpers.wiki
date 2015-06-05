<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[ElectronSelector.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronSelector.h)](#electronselectorhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelperselectronselectorh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Private](#private)
  - [Member methods](#member-methods)
  - [Notes](#notes)
  - [Handling of systematics](#handling-of-systematics)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [ElectronSelector.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronSelector.h)

A.k.a., the algorithm class that selects electrons according to user's choice. 

## Background

In a nutshell, this algorithm performs the following actions:

- retrieves an `xAOD::Electron` container from either `TEvent` or `TStore`
- iterates over the input container, and if electron passes selection, copies it in a `ConstDataVector(SG::VIEW_ELEMENTS)` container. Otherwise, the electron is skipped. 
- saves the view container to `TStore`, from where it can be retrieved by algorithms downstream via name string lookup. 

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronSelector.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

Note that this algorithm derives from [xAH::Algorithm](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h), whose data members are thus visible in the class scope.

### Public

These are variables that are mostly meant to be publicly configurable. They are streamable (no `//!` at the end).

Type | Variable | Default |  Streamable | Description
-----|----------|---------|-------------|------------
std::string | m_inContainerName | "" | yes | The name of the input container for this algorithm read from `TEvent` or `TStore`.
std::string | m_outContainerName | "" | yes | The name of the nominal output container written by the algorithm on `TStore`. 
std::string | m_inputAlgoSystNames | "" | yes | The name of the vector containing the names of the systematically varied containers coming from the upstream algo, which will be processed by this module. This vector is retrieved from `TStore`. If left blank, it means there's no upstream algo which applies systematics. This is the case when processing straight from the original `xAOD/DxAOD`.              
std::string | m_outputAlgoSystNames | "ElectronSelector_Syst" | yes | The name of the vector containing the names of the *input* systematically varied containers, which have been resized in the selection process. When running on systematics, this needs to be `InputAlgoSystNames` for the first downstream algorithm which is processing electrons.
bool | m_decorateSelectedObjects | true | yes | Adds a `passSel` decoration for objects that pass selection.
bool | m_createSelectedContainer | false | yes | If `true`, saves view containers to `TStore`
int | m_nToProcess | -1 | yes | if only want to look at a subset of objects
int | m_pass_max | -1 | yes | skips **event** if there are more than a maximum number of selected objects  
int | m_pass_min | -1 | yes | skips **event** if there are less than a minimum number of selected objects  
float | m_pT_max | 1e8 | yes | maximum pT threshold (in MeV)  
float | m_pT_min | 1e8 | yes | minimum pT threshold (in MeV)  
float | m_eta_max | 1e8 | yes | maximum value for |eta| 
bool | m_vetoCrack | true | yes | vetoes electrons in crack region (using `caloCluster->eta()`) 
float | m_d0_max | 1e8 | yes | maximum transverse impact parameter (mm)
float | m_d0sig_max | 1e8 | yes | maximum transverse impcat parameter significance 
float | m_z0sintheta_max| 1e8 | yes | maximum longitudinal impact parameter (mm)  
bool | m_doAuthorCut | true | yes | perform author kinematic cut 
bool | m_doOQCut | true | yes | perform object quality cut   
std::string | m_confDirPID | "mc15_20150224" | yes | directory with configuration files (see [here](http://atlas.web.cern.ch/Atlas/GROUPS/DATABASE/GroupData/ElectronPhotonSelectorTools))  
bool | m_doLHPIDcut | false | yes | apply PID cut using likelihood-based algo (**recommended**)
std::string | m_LHOperatingPoint | "Loose" | yes | working point for LH (supported: VeryLoose, Loose, Medium, Tight, VeryTight) 
std::string | m_LHConfigYear | "2015" | yes | year of the configuration file used  
bool | m_doCutBasedPIDcut | false | yes | apply PID cut using cut-based algo
std::string | m_CutBasedOperatingPoint | "IsEMLoose" | yes | working point for cut-based (supported: IsEMLoose, IsEMMedium, IsEMTight)
std::string | m_CutBasedConfigYear | "2012" | yes | year of the configuration file used  
bool | m_doIsolation | false | yes | apply cut if object is not isolated
std::string | m_IsoWP  | "Tight" | yes | isolation WP definitions are defined [here](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronIsolationSelectionTool). A "CutBasedDC14" WP is available to apply DC14 and Run1-style isolation (**WARNING** this is broken, and deprecated)
std::string |  m_CaloIsoEff | "0.1*x+90" | yes |  ( effective only if isolation WP is "UserDefined")
std::string |  m_TrackIsoEff | "98" | yes | (effective only if isolation WP is "UserDefined")                                                                       
bool |  m_useRelativeIso | true | yes |
std::string |  m_CaloBasedIsoType | "topoetcone20" | yes | (effective only if isolation WP is "UserDefined")
float |  m_CaloBasedIsoCut | 0.05 | yes |
std::string |  m_TrackBasedIsoType | "ptvarcone20" | yes | (effective only if isolation WP is "UserDefined")
float |  m_TrackBasedIsoCut | 0.05 | yes |
std::string | m_passAuxDecorKeys | "" | yes
std::string | m_failAuxDecorKeys | "" | yes


### Private

Private member variables are accessible only inside the algorithm itself. 
The ones that do not get initialised in `configure()` must not be streamable (`//!` at the end).

Type | Variable | Default | Streamable | Description
-----|----------|---------|------------|------------
int | m_numEvent | | no |  keep track of the total number of events processed
int | m_numObject | | no | keep track of the total number of objects processed
int | m_numEventPass | | no | keep track of the number of passed events, and fill the cutflow (relevant only if using the algo to skim events: see ` m_pass_max` and ` m_pass_min` above) 
int | m_weightNumEventPass | | no | keep track of the number of *weighted* passed events, and fill the cutflow (relevant only if using the algo to skim events: see ` m_pass_max` and ` m_pass_min` above)                                                                                                                           
int | m_numObjectPass | | no | keep track of the number of selected objects                             
std::string | m_outAuxContainerName | | yes | the name of the auxiliary store for the output container
TH1D* | m_cutflowHist | | no | histogram for event cutflow
TH1D* | m_cutflowHistW | | no | histgram for *weighted* event cutflow
int | m_cutflow_bin | | no | index of bin corresponding to this step of the full cutflow
CP::IsolationSelectionTool* | m_IsolationSelectionTool | | no | MC15 ASG tool for isolation                                            
CP::ElectronIsolationSelectionTool* | m_ElectronIsolationSelectionTool | | no | DC14 tool for isolation (**WARNING** this is broken, and deprecated)                     
ElectronLHPIDManager* | m_el_LH_PIDManager | | no | class to manage LH PID selection/decorations - see ISSUE for explaination
ElectronCutBasedPIDManager* | m_el_CutBased_PIDManager | | no | class to manage cut-based PID selection/decorations - see ISSUE for explaination                        
std::vector<std::string> | m_passKeys | | no |                                                                                                               
std::vector<std::string> m_failKeys | | no |                                                                                                            

## Member methods

These are the functions inherited from `EL::Algorithm`. See [EventLoop](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/EventLoop) for documentation.

Return Type | Function | Args | Description
------------|----------|------|------------                  
virtual EL::StatusCode | setupJob | EL::Job& job |
virtual EL::StatusCode | fileExecute | |
virtual EL::StatusCode | histInitialize | |
virtual EL::StatusCode | changeInput | bool firstFile |
virtual EL::StatusCode | initialize | |
virtual EL::StatusCode | execute | |
virtual EL::StatusCode | postExecute | |
virtual EL::StatusCode |finalize | |
virtual EL::StatusCode |histFinalize | |

These are the functions not inherited from `EL::Algorithm`                                                                                     

Return Type | Function | Args | Description
------------|----------|------|------------                 
virtual EL::StatusCode | configure | | Sets the values for the public data members chosen by the user in the `.config` files. If the user is setting the variables directly in the steering macro, this method won't get called.
bool | executeSelection | const xAOD::ElectronContainer* inElectrons, float mcEvtWeight, bool countPass, ConstDataVector<xAOD::ElectronContainer>* selectedElectrons | (needed for internal logic)
virtual int | passCuts | const xAOD::Electron* electron, const xAOD::Vertex *primaryVertex | this methods checks for every electron if it passes the selection cuts 

## Notes

## Handling of systematics

To be expanded
