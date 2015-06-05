<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[ElectronEfficiencyCorrector.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronEfficiencyCorrector.h)](#electronefficiencycorrectorhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelperselectronefficiencycorrectorh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Private](#private)
  - [Member methods](#member-methods)
  - [Notes](#notes)
  - [Handling of systematics](#handling-of-systematics)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [ElectronEfficiencyCorrector.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronEfficiencyCorrector.h)

A.k.a., the algorithm class that applies generic corrections to electrons. At the moment, only the data/MC efficiency correction is included (electron trigger SF and others will follow...) 

## Background

In a nutshell, this algorithm performs the following actions:

- retrieves an `xAOD::Electron` container from either `TEvent` or `TStore`
- adds a SF attribute for each electron in the input container calculated via [ElectronEfficiencyCorrection/AsgElectronEfficiencyCorrectionTool](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/ElectronEfficiencyRun2) 
- the nominal SF and all the systematically varied ones are saved as a `vector<double>` decoration for each electron.  

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronEfficiencyCorrector.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

Note that this algorithm derives from [xAH::Algorithm](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h), whose data members are thus visible in the class scope.

### Public

These are variables that are mostly meant to be publicly configurable. They are streamable (no `//!` at the end).

Type | Variable | Default |  Streamable | Description
-----|----------|---------|-------------|------------
std::string | m_inContainerName | "" | yes | The name of the input container for this algorithm read from `TEvent` or `TStore`.
std::string | m_inputAlgoSystNames | "" | yes | The name of the vector containing the names of the systematically varied containers coming from the upstream algo, which will be processed by this module. This vector is retrieved from `TStore`. If left blank, it means there's no upstream algo which applies systematics. This is the case when processing straight from the original `xAOD/DxAOD`.              
bool | m_runAllSyst | | yes | Gets set to `true` if found "All" in m_systName
std::string | m_corrFileName1 | "" | yes | the name of the ROOT file containing the corrections to be applied

### Private

Private member variables are accessible only inside the algorithm itself. 
The ones that do not get initialised in `configure()` must not be streamable (`//!` at the end).

Type | Variable | Default | Streamable | Description
-----|----------|---------|------------|------------
int | m_numEvent | | no | not relevant for this algorithm
int | m_numObject | | no | not relevant for this algorithm
std::vector<CP::SystematicSet> | m_systList | | no | the list of the recommended systematics available for this tool      
AsgElectronEfficiencyCorrectionTool | *m_asgElectronEfficiencyCorrectionTool | | no | the ASG tool calculating the SF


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
virtual EL::StatusCode | executeSF | const xAOD::ElectronContainer* inputElectrons, unsigned int countSyst | (needed for internal logic)

## Notes

Bear in mind that this algorithm **must** be called after the [ElectronSelector.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronSelector.h). In fact, the configuration file passed to the algorithm (`m_corrFileName1`) must have the same electorn PID working point as the one chosen in the selector. 

## Handling of systematics

To be expanded