Obtain copy of the git repo:

  `git clone https://github.com/MycroftAI/mimic.git`

## Linux 

### Build Dependencies

`make`

`gcc`

`pkg-config`

`libasound2-dev` (ubuntu)

### Compilation Instructions
  Navigate to the mimic directory:

  `cd mimic`

  Setup configuration files for your machine:

  `./configure`

  Build mimic:

  `make`

  Note: When rebuilding, often you will only need to run `make`.
  If you make changes to compile flags you will probobly want to
  run `make clean` before recompiling with `make`.

## Mac 
    todo: add mac specific build instructions

## Windows
    todo: add windows specific build instructions

# Common Issues

- Out of memory while compiling `vid_gb_ap`:

    Make sure to build with a single core
    `make -j1`

    Change CONF_SWAPSIZE=1024 by changing /etc/dphys-swapfile
 