<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Managing Plots](#managing-plots)
  - [HistogramManager](#histogrammanager)
  - [ObjectHists](#objecthists)
  - [ObjectHistsAlgo](#objecthistsalgo)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Welcome to the xAODAnaHelpers wiki! This is an xAOD Analysis framework built for Run 2 of ATLAS. Our original twiki is here: https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/XAODAnaHelpers

# Managing Plots

There are three generic levels to include when building up an analysis that involves plotting:
   * <literal>HistogramManager</literal>
   * <literal>JetHists, ElectronHists, MuonHists, etc...</literal>
   * <literal>JetHistsAlgo, ElectronHistsAlgo, MuonHistsAlgo, etc...</literal>

In order: _HistogramManager_ should rarely be changed. This manages the histograms for you in *EventLoop* algorithms by initializing histograms and adding it to the worker. _JetHists_, etc are plotting classes to pre-define the set of plots you want to use for a given set of objects -- as well as how to plot them. Finally, <u>JetHistsAlgo</u>, etc... are *EventLoop* algorithms that you would include in your jobs and run to actually apply those plots.

Feel free to scaffold a copy of what you need into a RC package

```
make_skeleton
```

## HistogramManager

This is the base class from which all histogram management classes are made for Muons, Jets, Electrons, etcetera. It is meant to be flexible enough for someone to use it to create their own set of histograms to produce for an algorithm from scratch using the class.

In particular, the `book()` functions are overloaded for good reason - they all do the same thing except the number of arguments supplied tells us what kind of histogram you want to make: 1D, 2D, or 3D. All histograms take in a `name` and a `title` which get concatenated to provide the `stored name` of the histogram `(name+title)`. If you wish to use TDirectoryFiles automagically, append a forward-slash to the end of the `name`, such as `"AntiKt10/"`. The `book()` function will create the histogram, set up the title, the labels, append it to `m_allHists`, and returns a pointer to the newly created histogram. The last argument is `sumw2` which tells the function whether to enable `sumw2()` for the histogram or not, this defaults to `true`. The order of the arguments are listed in the table.

| Functions | Description |
|-----------|-------------|
| HistogramManager(std::string name, std::string detailStr) | Initialization of class |
| virtual ~HistogramManager() | Destructor |
| virtual EL::StatusCode initialize() | _See ObjectHists.h (the generic subclass)._ You provide a list of all histograms you want to record in *m_allHists* inside this function. |
| virtual EL::StatusCode execute() | _See !ObjectHists.h (the generic subclass)._ You provide the logic for computing the variables you wish to *Fill* in the histograms with. |
| virtual EL::StatusCode finalize() | _See !ObjectHists.h (the generic subclass)._ You provide any closing logic that is needed for more complicated histograms, not usually needed. |
| void record(EL::Worker* wk) | Record all histograms from *m_allHists* to the worker, usually by *wk()-&gt;addOutput(histogram)*. |
| `TH1F* book( std::string name, std::string title, std::string xlabel, int xbins, double xlow, double xhigh, bool sumw2 = true)` | Initialize a !TH1F histogram and record it in `m_allHists`. Inputs are the name, hist title, an x-axis label, xbins, xmin, and xmax. |
| `TH2F* book( std::string name, std::string title, std::string xlabel, int xbins, double xlow, double xhigh, std::string ylabel, int ybins, double ylow, double yhigh, bool sumw2 = true)` | Initialize a !TH2F histogram and record it in `m_allHists`. Inputs are the name, hist title, an x-axis label, xbins, xmin, xmax; y-axis label, ybins, ymin, and ymax. |
| `TH3F* book( std::string name, std::string title, std::string xlabel, int xbins, double xlow, double xhigh, std::string ylabel, int ybins, double ylow, double yhigh, std::string zlabel, int zbins, double zlow, double zhigh, bool sumw2 = true)` | Initialize a TH3F histogram and record it in `m_allHists`. Inputs are the name, hist title, an x-axis label, xbins, xmin, and xmax; y-axis label, ybins, ymin, ymax; z-axis label, zbins, zmin, and zmax. |

| *Variables* | *Description* |
|-------------|---------------|
| std::string m_name | Name of the group of plots being made |
| std::string m_detailStr | A list of options to specify what kinds of things to plot, such as _kinematic_ or _resolution_, etc. See a specific documentation such as <b>JetHists.h/cxx </b>for more information. |
| std::vector<TH1*> m_allHists | A container holding all of the generated histograms, we loop over this to record it to the EL::worker output. |
| std::string name | Name of the group of plots being made, most people write *book(m_name, ...)* but we allow flexibility if it needs it. |
| std::string title | The title of the plot, such as *jetPt*, etcetera. |
| std::string xlabel | The label of the x-axis, sets it via *hist-&gt;GetXaxis()-&gt;SetTitle(xlabel)* |
| int xbins | The number of bins between *xlow* and *xhigh* |
| double xlow | The minimum value of the histogram along the x-axis |
| double xhigh | The maximum value of the histogram along the x-axis |
| std::string ylabel | The label of the y-axis, sets it via *hist-&gt;GetYaxis()-&gt;SetTitle(ylabel)* |
| int ybins | The number of bins between *ylow* and *yhigh* |
| double ylow | The minimum value of the histogram along the y-axis |
| double yhigh | The maximum value of the histogram along the y-axis |
| std::string zlabel | The label of the z-axis, sets it via *hist-&gt;GetZaxis()-&gt;SetTitle(zlabel)* |
| int zbins | The number of bins between *zlow* and *zhigh* |
| int zlow | The minimum value of the histogram along the z-axis |
| int zhigh | The maximum value of the histogram along the z-axis |
| bool sumw2 | *DEFAULT: true*. This will run *hist-&gt;Sumw2()* if true, else it doesn't. |

## ObjectHists

 This is a class that predefines all the histograms, defines the *execute* function which fills in the histograms for you, given an object or a collection of objects, and handles a lot of other logic. This class extends *HistogramManager*.

| *Functions* | *Description* |
|-------------|---------------|
| ObjectHists(std::string name, std::string detailStr) | Initialization of class, calls *HistogramManager(name, detailStr)* |
| ~ObjectHists(); | Destructor |
| EL::StatusCode initialize(); | Builds a list of histograms for plotting, using detailStr, call this in *EL::histInitialize()* |
| EL::StatusCode execute(const xAOD::ObjectContainer * objects, float eventWeight); | Fill in the histograms using a container of objects, usually just calls *execute(object, eventWeight)* inside a loop |
| EL::StatusCode execute(const xAOD::Object* object, float eventWeight); | Fill in the histograms for the given object |
| *Variables* | *Description* |
| std::string name | Name of the group of plots being made |
| std::string detailStr | A list of options to specify what kinds of things to plot, such as _kinematic_ or _resolution_, etc. See a specific documentation such as <b>JetHists.h/cxx </b>for more information. |
| const xAOD::ObjectContainer* objects | A container of objects that you pass in to plot information about. In most cases, this ends up being *DataVector&lt;const xAOD::Object*&gt;* which is like a *std::vector*. |
| const xAOD::Object* object | An object that you want to plot information about. |

## ObjectHistsAlgo

 This is an EL Algorithm.
