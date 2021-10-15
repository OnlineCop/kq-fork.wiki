# Convert from [Allegro 4](https://www.allegro.cc/files/?v=4.4) to [SDL2](https://www.libsdl.org/)
* Allegro 4 has been deprecated, so it can be difficult to get working on modern OS's.
* [DUMB](https://github.com/kode54/dumb) can also be difficult to get working on modern OS's.
  * [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/) may be a drop-in replacement.
* KQ appears laggy/choppy on modern hardware.
  * This could be due to the libraries.
  * The code calls redraw functions like `blit2screen` within scripts and when menus are displayed.
  * Running (holding the left CTRL button on the overworld map) makes screen redraw look choppy.

## Nice-to-haves if the engine was remade
* 32-bit colors.
* Support for sprites taller than tile size.
  * Many OGA sprites are at least 18px tall.
* Better window scaling for larger monitors.


## OnlineCop's SDL2-on-Windows notes:

I have attempted to install SDL2 on Windows. This is a bit of a flow-of-consciousness log of what appears to work, what doesn't, and general troubleshooting steps as I go along.

After I am able to get an environment set up, I should be able to clean up these notes for future (re)use.

### Setup

I am currently running Windows 10 Professional, with [Linux WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) previously installed (specifically, the WSL:Ubuntu distro).

### User account: `kqlives`

I created a new non-admin user account called *kqlives* to try to create as "clean" of a build environment as possible.
* Some programs, runtimes, and dependencies had been installed "for all users" under my main account, so there may be more steps needed here.

Unless otherwise specified, the remainder of the steps were done from within the `kqlives` account.

1. I ensured WSL2 was still [installed](https://www.windowscentral.com/how-install-wsl2-windows-10).
2. I cloned the [phinjensen/kq-fork](https://github.com/phinjensen/kq-fork) SDL2 repo and checked out the `master` branch.
3. I installed [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/).
4. I downloaded the VC Development Libraries for [SDL2](https://www.libsdl.org/download-2.0.php), [SDL_image](https://www.libsdl.org/projects/SDL_image/), and [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/).
    * I moved the extracted `lib/` and `include/` directories from each into a common location, as VS2019 struggled to locate everything properly.
    * Some of the source files expected an `SDL2/` directory, so I had to include that above the common `include/` directory.
5. I attempted to compile the `kq-fork` code as-is, but had multiple compiler errors (missing files, undeclared types, etc.)

### Other Attempts

I had also attempted to install SDL2 for MinGW and vscode, but did not seem to get anything working properly:

1. I installed [vscode](https://code.visualstudio.com/Download), along with the Remote Development (to work with WSL) and a few C++/CMake extensions.
2. I installed MinGW via [MSYS2](https://www.msys2.org)
3. I downloaded the source packages for [SDL2](https://www.libsdl.org/download-2.0.php), [SDL_image](https://www.libsdl.org/projects/SDL_image/), and [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/).
4. Within VSCode's terminal, I opened the WSL:Ubuntu terminal and ran the SDL2's `autoconf.sh && ./configure && make` in each of the three packages.
5. Unfortunately, even with `sudo make install`, I wasn't really able to get any SDL code examples to compile, nor any of the kq-fork stuff.
