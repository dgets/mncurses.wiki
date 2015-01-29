# mncurses
## _My Ncurses_ routines
Just in case you had problems putting that together.

## Synopsis
I'm just going to keep this really simple for now, since this project is just getting cobbled together haphazardly.  Right now I'm trying to push this through to the point where I can make a console-based flashcards program for my son to practice his multiplication with, where he's gotten a little bit behind due to illness.  So for now I'm just pushing this library through to the point where I can center stuff on the screen and pull input back without destroying the screen format too terribly much.

## Structure
### Defines
* _MAX_LEN_ - set to 78 for a standard 80 column terminal to avoid issues with wrapping
* _DEBUGGING_ - currently set (derp)
* _VERBOSE_ - set to 1 (used in conjunction with _DEBUGGING_ for now)

### Typedefs
* _pauseType_ - __enum__: _FULL_, _HALF_ -- this is as per standard ncurses pause functionality

### Basal functions
* **bool** `init_ncurses(WINDOW *priscr)` - setup for init utilizing a screen w/half second pause when displaying any error message regarding any inability to init curses mode/capability
* **void** `end_ncurses(WINDOW *priscr)` - self-explanatory, I hope
* **int** `ypos_for_center(int my, int ln)` - determines the _y_ position to begin printing a block of text at for vertical centering purposes
* **int** `xpos_for_center(int mx, int col)` - same for _x_
