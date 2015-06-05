<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[BasicEventSelection.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h)](#basiceventselectionhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelpersbasiceventselectionh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Protected](#protected)
  - [Member methods](#member-methods)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [BasicEventSelection.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h)


## Background
As the name says - basic event selection.  This should be the first algo in the algo chain.  It can create weighted and unweighted cutflow objects to be picked up downstream by other xAH algos, and your own. The selection applied in data **only** is: 

 1. GRL ( can be turned off )
 2. LAr Error
 3. Tile Error
 4. Core Flag

For **MC** only, the pileup reweight can be applied.  This has not been tested too much since we do not have Run II data just yet but will be exercised soon.

In **both** data and simulation the following cuts are applied
 1. the highest sum pT^2 PV has 2 or more tracks
 2. trigger requirements

The parameters to control the trigger are described below.  If one wants to write out some of the trigger information into a tree using HelpTreeBase, flags must be set here.


## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/BasicEventSelection.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

### Public

These are variables that are meant to be publicly configurable. They are streamable (no `//!` at the end).

Type | Variable | Default
-----|----------|---------


### Protected

Protected member variables are accessible to algorithms that derive from us. Most of these exist because of repetitive usage. These should not be streamable (`//!` at the end).

Type | Variable | Default
-----|----------|---------


## Member methods

Return Type | Function | Args
------------|----------|------
