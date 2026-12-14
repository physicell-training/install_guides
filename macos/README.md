# macOS setup (Homebrew GCC)

[All platforms](../README.md)

## Compiler and terminal

Open Terminal. Install Apple's command-line developer tools if they are missing:

```sh
xcode-select --install
```

Finish the installer before continuing. Install [Homebrew](https://brew.sh/)
using its official instructions, including the displayed shell/PATH setup.
Then install GNU GCC:

```sh
brew install gcc
ls "$(brew --prefix gcc)"/bin/g++-*
```

Set `PHYSICELL_CPP` to the versioned GNU C++ compiler shown by `ls`. For example,
if the executable is `g++-16`, run the following; replace `16` with the installed
major version if different:

```sh
export PHYSICELL_CPP="$(brew --prefix gcc)/bin/g++-16"
"$PHYSICELL_CPP" --version
make --version
git --version
```

The compiler output should identify GNU GCC. Apple's `/usr/bin/g++` is Clang and
does not provide the default OpenMP setup expected by these Makefiles. Using
`brew --prefix gcc` avoids assuming an Intel or Apple Silicon installation path.

The export applies to this terminal. To persist it with the default zsh shell,
add the same export line (with your installed version) to `~/.zshrc`, then open a
new terminal and check `"$PHYSICELL_CPP" --version` again. Update that line after
a GCC major-version upgrade. If it names a missing executable, repeat `ls` above.

Continue in this terminal with
[Build and run your first project](../README.md#build-and-run-your-first-project).

## Optional Python and Jupyter

```sh
brew install python
```

From the PhysiCell directory:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab
python -m jupyterlab
```

Reactivate `.venv` in a new terminal before using it; `deactivate` leaves it.
Notebook-specific packages are installed separately in that environment.

## Optional images and movies

```sh
brew install imagemagick ffmpeg
magick -version
ffmpeg -version
```

Then follow the [shared image/movie steps](../README.md#optional-images-and-movies).
If ImageMagick reports `unable to read font`, see
[PhysiCell issue #418](https://github.com/MathCancer/PhysiCell/issues/418) for the
reported `imagemagick-full` workaround and its limitations.

## References

- [Homebrew GCC formula](https://formulae.brew.sh/formula/gcc)
- [PhysiCell macOS power-user setup PDF](https://github.com/physicell-training/ws2023/blob/main/setup/physicell_setup_poweruser_apple_v20250227a.pdf)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
- [Jupyter installation](https://jupyter.org/install)
