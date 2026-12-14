# Windows setup (Windows 10/11, x86-64)

[All platforms](../README.md)

## Compiler and terminal

Install [MSYS2](https://www.msys2.org/) using its official installer. Open
**MSYS2 UCRT64** from the Start menu. Run the compiler and simulator commands in
that shell; the Python section below uses PowerShell separately.

Update MSYS2:

```sh
pacman -Syu
```

If the update asks to close the terminal, follow that instruction, reopen
**MSYS2 UCRT64**, and run `pacman -Syu` again to finish the update. Then install
the UCRT64 compiler and OpenMP library with the MSYS shell's Make and Git:

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-libgomp make git
echo "$MSYSTEM"
which g++
g++ --version
make --version
```

Expect `UCRT64` and a compiler under `/ucrt64/bin/`. If another compiler is
selected, reopen the correct MSYS2 shell and check `printenv PHYSICELL_CPP` for
an old override; `unset PHYSICELL_CPP` selects the default `g++` in this terminal.

If linking fails with `cannot find -lgomp`, rerun the package command above
and then retry `make -j2`. The UCRT64 GCC 16.2.0 package lists the OpenMP
library (`libgomp`) as optional, and PhysiCell requires it.

UCRT64 is MSYS2's recommended environment for new installations. This guide
covers the base simulator; compatibility with separately distributed
intracellular-library binaries must be checked against those libraries' build
instructions before choosing their toolchain.

Continue with [Build and run your first project](../README.md#build-and-run-your-first-project).
Use a directory without spaces in its path. To find its Windows path from
MSYS2, run `cygpath -w "$PWD"` in the project directory.

## Optional Python and Jupyter (PowerShell)

Install Python from the [official Windows downloads](https://www.python.org/downloads/windows/).
Open PowerShell in your PhysiCell directory and check `py --version`. If the
command is missing, finish the Python installation and reopen PowerShell.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab
```

These commands use the environment's interpreter directly, so they do not
require changing PowerShell's execution policy. Install any notebook-specific
dependencies using the same interpreter. Use MSYS2 UCRT64 again for `make` and
the simulator.

## Optional images and movies (MSYS2 UCRT64)

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-imagemagick mingw-w64-ucrt-x86_64-ffmpeg
magick -version
ffmpeg -version
```

Follow the [shared image/movie steps](../README.md#optional-images-and-movies).
Keep the simulator in the MSYS2 shell so its compiler-runtime DLLs are available.

## References

- [MSYS2 environments](https://www.msys2.org/docs/environments/)
- [Updating MSYS2](https://www.msys2.org/docs/updating/)
- [MinGW-w64 GCC through MSYS2](https://www.mingw-w64.org/getting-started/msys2/)
- [PhysiCell Windows power-user setup PDF](https://github.com/physicell-training/ws2023/blob/main/setup/physicell_setup_poweruser_windows_v20250227a.pdf) (uses the older MINGW64 environment)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
- [Jupyter installation](https://jupyter.org/install)
