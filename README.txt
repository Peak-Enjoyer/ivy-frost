IVY FROST
=========

Version 4.2.0

New in 4.2: with the preset Sound Mountains, the cooler moves with your music in
the colors of your screen, linked with the lights in the PC ("Cooler: Color").
Or the mountains take the colors of the screen.

New in 4.1: IVY Touch, your Android phone in a window on the PC, over Wi-Fi.
It uses scrcpy, which it gets from its makers on your click.

New in 4.0: a new window with 34 themes, zoom, search, and parts you can pull
to the size you like.

New in 3.6: IVY Gear, software for the Inphic IN9 mouse.

New in 3.5: IVY Halo, the LED strip in the room, from the PC (Bluetooth).

New in 3.3: Spin, a turning ring in step with the lights in the PC.

The whole IVY Toolbox is included, so this version also has IVY Glow (the
RGB lights inside the PC) and the Sync Presets tab.


WHAT IT IS
----------

Shows loops, pictures, GIFs, videos and live PC numbers on the
screen of the water cooler. It replaces TRCC.

  - 27 loops made for it, five of them with a little pixel Claude
  - your own files: PNG, JPG, GIF, WebP, MP4, MOV, MKV and more
  - mirror, turn, zoom, move, speed, color shift and brightness
  - an overlay with temperature, load, speed, memory, time and date

IVY Frost is a part of IVY Toolbox. The apps are one program with one
home screen. This project has the whole program, so it can be built and
installed on its own.


WHAT YOU NEED FIRST
-------------------

  - Windows 11 (that is what it was made and tested on)
  - a Thermalright Frozen Warframe Pro 360 with its 320 x 320 screen
    (USB 87AD:70DB)


HOW TO INSTALL
--------------

  1. On GitHub, open this project, click "Releases" on the right and
     download the .zip file of the newest version.
  2. Unzip it into a folder where it can stay, for example
     Documents\IVY Toolbox. Keep all the files together.
  3. Open "IVY Toolbox.exe". Windows may warn about an unknown program,
     because it is home-made and not signed.
  4. Close TRCC. Only one program can use the cooler. Then pick
     IVY Frost on the home screen.

Your settings are kept in the folder app\data (in the zip: data), next to
the program.


HOW TO USE IT
-------------

  Pick a loop, or drop your own file into the window.
  Drag the parts of the overlay to where you want them.


UPDATE
------

Close the program (right-click its icon next to the clock, then quit).
Copy the new files over the old ones, but keep your "data" folder.


REMOVE
------

Switch off "start with Windows" in the program, close it and delete its
folder. If you let it read the CPU temperature, press "Stop reading the
temperature" in the program first: that removes the helper.


WHAT IS IN THIS PROJECT
-----------------------

  The files that belong to IVY Frost itself:
    src\cooler.rs                talks to the screen
    src\frost.rs                 plays and holds the library
    src\overlay.rs               draws the numbers
    src\loops.rs                 the loops made for it
    src\media.rs, src\video.rs   read pictures and videos
    app\media\ivy               the 27 finished loops
    app\data\frost              your own animations
  The rest is shared by all the apps. TECHNICAL.md has the details.

  To build it yourself: install Rust (https://rustup.rs), then run
      cargo build --release --bin ivy_light --bin ivy_heat --bin ivy_ram
  and copy target\release\ivy_light.exe to app\IVY Toolbox.exe and
  target\release\ivy_heat.exe to app\IVY Light Temperature.exe and
  target\release\ivy_ram.exe to app\IVY Glow Memory.exe.

  NOT in here: the videos and frames of TRCC. They belong to Thermalright.
