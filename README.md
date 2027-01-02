# QuantaColony

QuantaColony measures yeast and other microbial colonies from photographs of petri dishes, and keeps every measurement linked to the strain, generation or treatment it came from. It is a Python desktop application for Windows, macOS and Linux.

**[Try the demo](https://anava13.github.io/QuantaColony-External-Testing/demo/)** (needs a computer) · **[Explore the code](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html)** · **[Read the architecture overview](ARCHITECTURE.md)** · [Product site](https://quantacolony.showit.site)

![Colony Detection with a plate of 168 colonies open. Colonies the software found are circled in teal, and colonies added by hand are circled in green.](docs/images/colony-detection.png)

*One plate in Colony Detection. Teal circles came from automatic detection, and green circles were added by hand. Merged clusters are left unmarked because their colonies cannot be told apart.*

## Why it measures colony size

When a yeast strain cannot maintain the ends of its chromosomes, its colonies shrink a little with each generation. Plates like these are often scored by eye as healthy, sick or dead, which hides the steps in between. Seeing a gradual change takes the sizes of thousands of colonies, with a record of which strain and generation each one came from.

Detecting those colonies automatically is unreliable when lighting, color and crowding change from photo to photo, and circling each one by hand is slow. QuantaColony divides the work: the software proposes colonies, and the researcher adds, removes or corrects them before anything is measured.

## What it does

| Step | What happens |
|---|---|
| **New Project** | The researcher adds plate photos and names the variables of the experiment, such as genotype and passage. |
| **Cropping** | Each region of a photo is assigned to one combination of those variables. |
| **Colony Detection** | The software finds colonies, and the researcher corrects the result. Edits can be undone, and the ones that remain are saved with the result. |
| **Stats** | The measurements are compared across any of the variables, with density, box and violin plots, per-plate statistics, mixture models and plate quality checks. |

One project is one file. It holds the original photos, settings, corrections and results, so another person can open it, see what was counted and rerun the analysis.

## Checked against known biology

**Crowded colonies should be smaller.** In a wild-type dilution series (ten plates, 1,835 colonies), median colony radius rises from 572 µm on the densest plate to 1,682 µm on the sparsest. The densest plate falls below the program's 25% cutoff for plates too crowded to measure.

![Box plots of colony radius for ten dilutions from 100X to 128000X. Radius rises as plates become sparser.](docs/images/dilution-series.png)

**A known mutant should shrink over generations.** In photos published by Anbalagan and colleagues in 2011, median radius of *cdc13-2* colonies falls from 551 to 367 µm, while wild type goes from 507 to 494 µm.

More results are on the [validation page](https://quantacolony.showit.site/validation).

## How the code is organized

Each step above is its own module, split into a model (data and calculations), a view (what is drawn) and a controller (what each click does). These four modules never import each other. They share one data manager, which is the only code that opens a project file. Optional add-ons extend the program, and the core never imports one.

- **[ARCHITECTURE.md](ARCHITECTURE.md)** explains the structure and the reasons for it, and follows one action through the code.
- **[The code explorer](https://anava13.github.io/QuantaColony-Python/QuantaColony-code-explorer.html)** is an interactive map of the source. It has a guided lesson, a page for every file and function, and step-by-step walkthroughs of what runs when a user clicks something.

Built with Python, PySide6 (Qt), NumPy, SciPy, scikit-image, scikit-learn, pandas, Matplotlib and SQLite.

## Install it

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/), which provides Python and the libraries.
2. Download [QuantaColony-source.zip](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/QuantaColony-source.zip) and extract it. It holds the full source code.
3. Double-click `Install QuantaColony.bat` on Windows or `Install QuantaColony.command` on macOS. On Linux, or if macOS blocks the file, run `sh "Install QuantaColony.command"` in a terminal from that folder. The first install takes a few minutes.
4. On Windows, open QuantaColony from its Desktop icon. On macOS and Linux, run `quantacolony` in a terminal. If the command is not found, run `uv tool update-shell` and open a new terminal.

To run the source without installing it, use `uv run quantacolony` in the extracted folder.

### Add-ons

| Add-on | What it brings |
|---|---|
| [Teaching](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/QuantaColony-Teaching-add-on.zip) | The dilution series above as a practice project, with guided tours. Recommended for a first look. |
| [Dissertation](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/QuantaColony-Dissertation-add-on.zip) | Tours of the dissertation projects, and export of the dissertation's figures. Needs Teaching. |
| [Filamentous Fungi](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/QuantaColony-Slime-Mold-add-on.zip) | Measures the growing networks of slime molds and filamentous fungi over a time series of photos. |

Extract an add-on's zip and double-click its `Install add-ons` file.

### Example projects

Import these from the home page to see finished work: [Crowding](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/Crowding.qcproj) (the dilution series), [Anbalagan](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/Anbalagan.qcproj) (the 2011 photos, 1,287 colonies) and [Historical](https://github.com/Anava13/QuantaColony-Python/releases/download/Website/Historical.qcproj) (earlier published photos, 301 colonies).

`REFERENCE.md`, inside the source zip, describes every screen, setting, file format and add-on socket.

## How to cite

If you use QuantaColony in your work, or build on its code, please cite:

> Navarro A. (2026). *QuantaColony: Quantitative Analysis of Microbial Colonies and Studies of CST Function at Replication Origins*. Doctoral dissertation, University of California, Riverside. [PDF](https://anava13.github.io/Resume/Alejandro-Navarro-Dissertation.pdf)

[CITATION.cff](CITATION.cff) holds the same citation for reference managers.

## Who made it

Alejandro Navarro, PhD, a geneticist. QuantaColony began in 2017 as a MATLAB application for my dissertation at UC Riverside. I designed the Python version and led its development, using Claude for AI-directed software development. More of my work is on my [portfolio](https://alejandronavarrogenetics.showit.site).
