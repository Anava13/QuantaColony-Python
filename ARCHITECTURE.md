# QuantaColony architecture

QuantaColony has to let a person correct every measurement and let someone else check it later. Those two requirements, and the others in the table below, set how the code is divided. Links open the matching page of the [code explorer](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html), where every file and function can be read.

## The requirements behind the structure

| The program has to | So the code |
|---|---|
| Let a person correct what the software found, and keep a record of it | Gives each plate a private working copy with undo and redo, and stores both the automatic result and the corrected one |
| Let someone else check a result later | Keeps photos, settings, corrections and results in one project file that only one module can open |
| Change its screens without changing how a colony is measured | Keeps calculations in models that never load the window library |
| Fit experiments its author did not plan for | Stores the experiment's variables as data, and lets analyses and add-ons plug in |

## Modules

```mermaid
flowchart TD
    subgraph host[Host modules]
        direction LR
        shell[Shell] ~~~ tours[Tours]
    end
    subgraph feature[Feature modules]
        direction LR
        np[New Project] ~~~ crop[Cropping] ~~~ det[Colony Detection] ~~~ stats[Stats]
    end
    dm[Data manager]
    socket[Add-on socket]
    file[(Project file)]
    addons[Installed add-ons]
    host --> feature
    feature --> dm
    dm --> file
    dm --> socket
    addons -. register with .-> socket
```

Arrows mean "uses". A module may use any module below it, and never one above it.

| Module | Job |
|---|---|
| [Shell](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=shell) | Startup, the main window, the home page, and moving between screens |
| [Tours](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=tours) | Guided tours that run across the other screens |
| [New Project](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=new_project) | The wizard that builds an experiment: photos, variables, scale |
| [Cropping](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=cropping) | Assigns each region of a photo to one combination of variables |
| [Colony Detection](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=detection) | Finds colonies and takes the researcher's corrections |
| [Stats](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=stats) | Chooses plates, runs analyses and draws figures |
| [Data manager](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=data_manager) | The only code that opens a project file |
| [Add-on socket](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=addons) | Finds add-ons and holds what they contribute |
| [Shared](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=shared) | Code that two or more modules use, such as geometry, scale and growth measurement. It imports no module |

Three rules keep the modules separate:

- **Feature modules never import each other.** Cropping and Colony Detection communicate through what they save in the project, so either can change without the other.
- **Each module has one front door.** Its `__init__.py` lists the names other modules may import. Everything else inside is private.
- **The core never imports an add-on by name.** Removing an add-on removes its features and nothing else.

`tests/test_architecture.py` holds the map and the rules, and reports any import that breaks them.

## Inside a module: model, view, controller

| Part | In Colony Detection |
|---|---|
| **Model** | [`detect.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/model/detect.py) finds colonies in an image. [`session.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/model/session.py) holds the working copy of one plate, with its undo history. |
| **View** | [`window.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/view/window.py) draws the plate and reports clicks. It makes no decisions about colonies. |
| **Controller** | [`controller.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/controller/controller.py) turns a click into a command on the session, then has the window show the result. |

No model loads Qt, the window library. Detection can therefore run from a script with no screen, and a reviewer can read how a colony is measured without reading any window code.

## Following one action: finishing a plate

1. The researcher clicks **Finish image**. The window emits a signal, and the controller receives it.
2. The controller asks the session for its result: the final colonies, the automatic result they started from, the settings, and the list of edits.
3. The data manager writes all of it in one SQLite transaction, as a new revision. If any part fails, nothing is saved and the previous revision stays.
4. The data manager measures growth coverage for the plate, and writes a CSV of the plate's colonies.
5. The controller opens the next plate that is waiting.

The explorer shows [the same action with the code for every step](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#process=detection.finish), and has [walkthroughs for the other actions](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#processes=all).

## Data

**One project is one SQLite file.** It stores the photos as uploaded and the decisions people made about them: variables, regions, settings, colonies and edits. Crops, measurements and statistics are calculated from those.

**Saved calculations carry a fingerprint.** Growth coverage takes seconds per plate, so its result is kept in the project. The fingerprint identifies the inputs and the version of the calculation. If a colony, a region or the code version changes, the fingerprint no longer matches and the value is calculated again.

**Any number of variables.** Variables and their levels are rows in the file, not columns, so an experiment can have genotype and passage, or medium, dose and day, without a change to the file's structure.

**Screens receive packets.** The data manager hands each screen a read-only package of what it needs, and the screen sends a result back. No screen holds a connection to the file.

See the [data manager](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#module=data_manager) and the [table definitions](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/data_manager/schema.py).

## The calculations

| Calculation | Method | Where |
|---|---|---|
| Finding colonies | Brightness threshold, connected regions, then limits on area and elongation. A Hough transform is available for circular colonies. | [`detect.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/model/detect.py) |
| Splitting touching colonies | Distance transform and watershed. A cluster is split only if every piece passes the test for a single colony. | [`detect.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/detection/model/detect.py) |
| Colony size | The pixels a colony's outline encloses, and the radius of a circle with that area. | [`geometry.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/shared/model/geometry.py) |
| Growth and crowding | A logistic regression trained on each plate's own marked colonies labels every pixel as growth or agar. The capture ratio is the share of growth that formed separate colonies. Below 25%, Stats counts the plate as too crowded and can leave it out. | [`growth.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/shared/model/growth.py) |
| Subpopulations | LogNormal mixtures with one to four components per plate, chosen by the Bayesian information criterion. | [`fitting.py`](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/stats/model/subpopfig/fitting.py) |

On the test image, the Python detection returns the same 33 colonies as the original MATLAB version. Circular detection uses a different algorithm from MATLAB's, so its counts differ.

## Two ways to extend it

**An analysis** declares which variables it can plot, a function that computes and a function that draws. Stats builds the controls from that declaration. The 14 built-in analysis folders use the same contract as one a user drops into the library's `Analyses` folder. [Read the contract](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/stats/analyses/api.py).

**An add-on** is a separate Python package found at startup. It can add analyses, measures, kinds of variable, photo sources, tools, tours or a whole screen. It can store data in a project file, but only in tables named with its own prefix. An add-on that fails to load is skipped and named, and the program starts without it. [Read the contract](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/addons/api.py).

The Filamentous Fungi add-on uses this contract for a whole screen: it replaces Colony Detection with its own screen for slime molds and fungi, and its measurements appear in Stats beside the built-in ones.

## Keeping the window responsive

Opening a large project or drawing a figure can take seconds. That work runs on a background thread, the window shows progress, and only one thread uses the project at a time. [Read how a job runs](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html#file=core:quantacolony/shared/controller/background.py).

## Limits

- Crowded or low-quality photos need more manual correction than clear ones.
- The default settings for splitting touching colonies were chosen on one dilution series and have not been scored on other corrected projects.
- A project can be open in one window at a time, and the library cannot sit on a network drive or in a synced folder such as OneDrive, because both can damage an open SQLite file.
