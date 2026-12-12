# PhysiCell Install Guides

Set up an OpenMP-enabled C++ compiler and build a first PhysiCell simulation.
Start with the guide for your operating system, then follow the shared first-run
steps below. Python/Jupyter and image/video tools are optional for this example.

- [Windows 10/11 (x86-64, MSYS2 UCRT64)](windows/README.md)
- [macOS (Homebrew GCC)](macos/README.md)
- [Linux (Ubuntu/Debian, x86-64)](linux/README.md)

These instructions cover the base simulator. Intracellular examples using
libRoadRunner, MaBoSS or other external libraries need additional setup; see
their documentation in [sample_projects_intracellular](https://github.com/MathCancer/PhysiCell/tree/master/sample_projects_intracellular).
For the graphical editor, follow the [PhysiCell Studio guide](https://github.com/PhysiCell-Tools/Studio-Guide).

## Build and run your first project

Use the terminal configured in your platform guide (MSYS2 UCRT64 on Windows).
The commands below select the stable **1.14.2** release. See the
[release page](https://github.com/MathCancer/PhysiCell/releases/latest) for release
notes and newer versions; the validation described below applies to 1.14.2.

```sh
mkdir -p ~/src
cd ~/src
git clone --branch 1.14.2 --depth 1 https://github.com/MathCancer/PhysiCell.git PhysiCell-1.14.2
cd PhysiCell-1.14.2
make template
make -j2
```

Use a new directory for this example. `make template` replaces the working
Makefile, configuration and custom code; keep an existing model in its own
directory. Git's detached-HEAD message is expected when checking out a release
tag. `make -j2` uses two compilation jobs; use `make` if memory is limited.

For a short first run, edit `config/PhysiCell_settings.xml`: set the existing
`max_time` value to `60` and `omp_num_threads` to `2`. These are simulation
minutes and OpenMP threads, respectively. Then run:

```sh
./project
```

In MSYS2, `./project.exe` is also accepted. Successful execution prints simulation
progress, exits normally, and creates files such as `output/initial.svg` and
`output/final.svg`. Open the SVG files in a browser. Run the executable from the
PhysiCell directory so it can find its configuration. Keep output from earlier
runs elsewhere if you want to retain it.

## Optional images and movies

SVG output needs no extra tools. For `make jpeg` / `make gif`, install ImageMagick
7 and confirm `magick -version` works; `make movie` additionally needs FFmpeg
and JPEG frames. Package instructions are in the platform guides.

```sh
make jpeg
make gif
make movie
```

Some Linux distributions package ImageMagick 6, whose `convert` command does not
provide the `magick` executable expected by the 1.14.2 Makefiles. If `magick` is
missing, use SVG output or follow the official [ImageMagick installation guide](https://imagemagick.org/script/download.php)
for version 7 before running these optional targets.

## Validation and reporting problems

The Linux first-run example was checked with PhysiCell 1.14.2 on x86-64 Zorin OS
18.1 (Ubuntu 24.04 base), using GCC 13.3.0. Native macOS and Windows verification
is pending; the platform instructions cite the relevant
package-manager documentation. Python/Jupyter, image conversion, video creation
and intracellular integrations are separate from the simulator smoke check.

When reporting a problem, include your operating system/architecture, PhysiCell
release, terminal, compiler version, the exact command and its error output.
The [2023 workshop materials](https://github.com/physicell-training/ws2023/tree/main/setup)
also contain later power-user setup PDFs by Elmar Bucher, which informed these
guides. Their version-specific commands may need adjustment for newer tools.
