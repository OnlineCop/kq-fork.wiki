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
* Support for multiple tilesets per map.
