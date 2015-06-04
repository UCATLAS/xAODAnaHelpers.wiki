<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[ElectronCalibrator.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronCalibrator.h)](#electroncalibratorhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelperselectroncalibratorh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Private](#private)
  - [Member methods](#member-methods)
    - [Notes](#notes)
  - [Handling of systematics](#handling-of-systematics)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [ElectronCalibrator.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronCalibrator.h)

A.k.a., the algorithm class to calibrate electrons.

## Background

In a nutshell, this algorithm performs the following actions:

- retrieves an `xAOD::Electron` container from either `TEvent` or `TStore`
- makes a Shallow Copy (SC) container and fills it with energy-and-direction calibrated electrons using the [ElectronPhotonFourMomentumCorrection/EgammaCalibrationAndSmearingTool.h](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/ElectronPhotonFourMomentumCorrection) 
- saves the SC container to `TStore`, from where it can be retrieved by algorithms downstream via name string lookup. 

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/ElectronCalibrator.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

Note that this algorithm derives from [xAH::Algorithm](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h), whose data members are thus visible in the class scope.

### Public

These are variables that are meant to be publicly configurable. They are streamable (no `//!` at the end).

Type | Variable | Default |  Streamable | Description
-----|----------|---------|-------------|------------
std::string | m_inContainerName | "" | yes |
std::string | m_outContainerName | "" | yes |
bool | m_sort | true | yes |
std::string | m_inputAlgoSystNames | "" | yes |
std::string | m_outputAlgoSystNames | "ElectronCalibrator_Syst" | yes |
bool | m_runSysts | "false" | yes |
bool | m_runAllSyst | | yes | Gets set to `true` if found "All" in m_systName

### Private

Private member variables are accessible only inside the algorithm itself. 
The ones that do not get initialised in `configure()` must not be streamable (`//!` at the end).

Type | Variable | Default | Streamable | Description
-----|----------|---------|------------|------------
int | m_numEvent | | no |
int | m_numObject | | no |
std::string | m_outAuxContainerName | | yes |
std::string | m_outSCContainerName | | yes |
std::string | m_outSCAuxContainerName | | yes |
std::vector<CP::SystematicSet>* | m_systList | | no |       
CP::EgammaCalibrationAndSmearingTool* | m_EgammaCalibrationAndSmearingTool | | no |


## Member methods

These are the functions inherited from Algorithm                                                                                        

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

These are the functions not inherited from Algorithm                                                                                     

Return Type | Function | Args | Description
------------|----------|------|------------                 
virtual EL::StatusCode | configure | |


### Notes

At the moment, the intialisation of the calibration tool (see [here](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/ElectronCalibrator.cxx#L203)) takes the following hard-coded parameters:

```
m_EgammaCalibrationAndSmearingTool->setProperty("ESModel", "es2012c")
m_EgammaCalibrationAndSmearingTool->setProperty("ResolutionType", "SigmaEff90")
```

This will be soon out of date, and will most likely become configurable in the future.

## Handling of systematics

To be added