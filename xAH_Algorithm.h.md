<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [[Algorithm.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h)](#algorithmhhttpsgithubcomucatlasxaodanahelpersblobmasterxaodanahelpersalgorithmh)
  - [Background](#background)
  - [Member variables](#member-variables)
    - [Public](#public)
    - [Protected](#protected)
  - [Member methods](#member-methods)
    - [Notes](#notes)
  - [Inheriting](#inheriting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# [Algorithm.h](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h)

The base algorithm class for all `xAODAnaHelpers` algorithms.

## Background

All xAH algorithms will inherit from this one. We are trying to make our algorithm structures uniform and after developing with xAH, we have noticed some design patterns. This class is the response to those repetitive patterns and an effort to remain [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

## Member variables

For all variables below, we specify their type, their name, and the default value. See the [header file](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/xAODAnaHelpers/Algorithm.h) for their description. If there is a special circumstance or situation involving a particular variable, we will elaborate below the table.

### Public

These are variables that are meant to be publicly configurable. They are streamable (no `//!` at the end).

Type | Variable | Default
-----|----------|---------
std::string | m_name | ""
bool | m_debug | false
std::string | m_systName | ""
float | m_systVal | 0.0
std::string | m_eventInfoContainerName | "EventInfo"


### Protected

Protected member variables are accessible to algorithms that derive from us. Most of these exist because of repetitive usage. These should not be streamable (`//!` at the end).

Type | Variable | Default
-----|----------|---------
std::string | m_configName | ""
xAOD::TEvent* | m_event | nullptr
xAOD::TStore* | m_store | nullptr

## Member methods

Return Type | Function | Args
------------|----------|------
Algorithm*  | setName  | std::string name
Algorithm*  | setConfig | std::string configName
std::string | getConfig | bool expand=false
Algorithm*  | setDebug | bool debug
Algorithm*  | setSyst | std::string systName
Algorithm* | setSyst | std::string systName, float systVal

### Notes

- `getConfig` has an `expand` parameter that will return the raw, unexpanded path to the configuration (if `expand=false`) or will expand it based on the system's path (if `expand=true`)
- `setSyst` can be set with just the `systName` and will automatically set the `systVal=0` for you

## Inheriting

So you want to write an xAH algorithm and use it? Add the following to your header

```c++
// algorithm wrapper
#include "xAODAnaHelpers/Algorithm.h"
```

and then the algorithm skeleton looks like

```c++
class MyAlgorithm : public xAH::Algorithm
{
  ...
}
```

***

If you were already using an `EL::Algorithm` that needs to be updated, have no fear! Find the line that includes the EventLoop version

```
#include "EventLoop/Algorithm.h"
```

and replace with `xAODAnaHelpers/Algorithm.h`. Then replace `EL::Algorithm` with `xAH::Algorithm` and you're set!