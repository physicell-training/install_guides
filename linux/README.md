# Linux setup (Ubuntu/Debian, x86-64)

[All platforms](../README.md)

## Compiler and terminal

Open a terminal and install GCC, GNU Make and Git:

```sh
sudo apt update
sudo apt install build-essential git
g++ --version
make --version
git --version
```

GNU GCC provides the OpenMP support used by PhysiCell. These package names are
for Ubuntu/Debian on x86-64; other distributions and architectures may require
package or compiler-flag changes. An old `PHYSICELL_CPP` environment variable
overrides the compiler in
the Makefile: check `printenv PHYSICELL_CPP` if the build selects an unexpected
compiler, and use `unset PHYSICELL_CPP` for the default `g++` in this terminal.

Continue with [Build and run your first project](../README.md#build-and-run-your-first-project).

## Optional Python and Jupyter

Python is not required to compile or run the template simulation. For notebooks,
install virtual-environment support, then run these commands from the PhysiCell
directory:

```sh
sudo apt install python3 python3-venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab
python -m jupyterlab
```

Repeat the activation command in a new terminal; `deactivate` leaves the
environment. Install each notebook's additional dependencies in this environment
as specified by its author.

## Optional images and movies

```sh
sudo apt install imagemagick ffmpeg
```

Check `magick -version` before running the shared image-conversion commands.
If the distribution installed ImageMagick 6, follow the
[version-7 note](../README.md#optional-images-and-movies) or keep using SVG output.

## References

- [PhysiCell Linux power-user setup PDF](https://github.com/physicell-training/ws2023/blob/main/setup/physicell_setup_poweruser_linux_v20250227a.pdf)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
- [Jupyter installation](https://jupyter.org/install)
