<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[JetCalibrator.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/JetCalibrator.h)](#jetcalibratorhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelpersjetcalibratorh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Private](#private)
  - [How to define sample MetaData for Simulation Flavour ( Full Sim vs AFII )](#how-to-define-sample-metadata-for-simulation-flavour--full-sim-vs-afii-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [JetCalibrator.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/JetCalibrator.h)


## Background
A wrapper to a few JetETMiss packages. By setting the configuration parameters detailed in the header documentation one can:

Calibrate a given jet collection
Apply systematic variations for JES
Apply systematic variations for JER
Decorate the jet with the decision of the Jet Cleaning tool
When considering systematics, a new xAOD::JetColletion is created for each systematic variation. The names are then saved in a vector for downstream algorithms to use.

Tools used:
  * JetCalibrationTool
  * JetCleaningTool
  * JetUncertaintiesTool
  * JERTool
  * JERSmearingTool
  * JetVertexTaggerTool

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/JetCalibrator.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

### Public

These are variables that are meant to be publicly configurable. They are streamable (no `//!` at the end).

Config Option | Type | Variable | Default | Purpose
--------------|------|----------|---------|---------------
Debug | bool | m_debug | false | debug
  **Basic Configuration Variables** ||||
  InputContainer | std::string | m_inContainerName | "" | Input Container name
  OutputContainer | std::string | m_outContainerName | "" | Name out container holding calibrated jets and 1st part of name for containers holding systematically varied jets 
  Sort | bool | m_sort | true | Sort calibrated collections by pT
  -- | bool | m_runSysts | false | set to true if systematics asked for and exist
  **Parameters for Multiple Tools** ||||
  JetAlgo | std::string | m_jetAlgo | "" | i.e. AntiKt4EMTopo for AntiKt4EMTopoJets
  OutputAlgo | std::string | m_outputAlgo | "" | name of vector holding names of jet systematics given by the JetEtmiss Tools
  SetAFII | bool | m_setAFII | false | With SampleHandler once can define sample metadata in job steering macro - if you do not want to do this to mark AFII samples this flag can be used to run AFII configurations
**Parameters for JetCalibrationTool** ||||
  CalibSequence | std::string | m_calibSequence | JetArea_Residual_Origin_EtaJES_GSC | List of calibration steps "Insitu" added automatically if running on data
  configNameData | std::string | m_calibConfigData | JES_MC15Prerecommendation_April2015.config | config for JetCalibrationTool for Data
  configNameFullSim | std::string | m_calibConfigFullSim | JES_Prerecommendation2015_AFII_Apr2015.config | config for JetCalibrationTool for Full Sim MC
  configNameAFII | std::string | m_calibConfigAFII | JES_MC15Prerecommendation_April2015.config | config for JetCalibrationTool for AFII MC
  -- | std::string | m_calibConfig | "" | config files actually passed to JetCalibrationTool chosen from the above depending on what information stored in the input file
**Parameters for JetUncertaintiesTool** ||||
  JESUncertConfig | std::string | m_JESUncertConfig | "" | config for JES Uncertainty Tool 
  JESUncertMCType | std::string | m_JESUncertMCType | "MC15" | JetUncertaintiesTool parameter
**Parameters for JERTool and JERSmearingTool** ||||
  JERUncertConfig | std::string | m_JERUncertConfig | "" | Config for JER Uncert Tool.  If not empty the tool will run
  JERFullSys | bool | m_JERFullSys | false | Set systematic mode as _Full_ (true) or _Simple_ (false)
  JERApplyNominal | bool | m_JERApplyNominal | false | Apply nominal smearing
**Parameters for JetCleaningTool** ||||
  JetCleanCutLevel | std::string | m_jetCleanCutLevel | LooseBad | Cut Level
  JetCleanUgly  | bool | m_jetCleanUgly | false | Do Ugly cleaning ( i.e. TileGap 3 )
  SaveAllCleanDecisions | bool | m_saveAllCleanDecisions | false | Save all cleaning decisions as decorators
  CleanParent | bool | m_cleanParent | false | Save decision of parent jet
**Parameters for JetVertexTaggerTool** ||||
  RedoJVT | bool | m_redoJVT | false | Recalculate JVT using the calibrated jet pT

### Private

## How to define sample MetaData for Simulation Flavour ( Full Sim vs AFII )
In your steering macro, set manually the "AFII" metadata to the relevant samples by doing something like:

```
// access a single sample
Sample *sample = sh.get ("mc14_13TeV. blahblahblah");
sample->setMetaString ("SimulationFlavour", "AFII");
```