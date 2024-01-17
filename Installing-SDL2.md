Installing SDL2 on the RPi

[SDL2 Wiki](https://wiki.libsdl.org/SDL2)

### DEFAULT

[Default package in Raspbian OS](https://discourse.libsdl.org/t/solved-building-installing-sdl2-on-raspberrypi/22989)

"If you’re happy to use the X11 driver you don’t need to build SDL2 at all, you can simply use the version available from the Raspbian repository (on Raspbian Jessie it’s 2.0.2 but on the latest Raspbian Stretch it’s 2.0.5). It’s what I do and I’m very happy with that approach."

`sudo apt-get install libsdl2-2.0-0`

[Latest package for Bullseye](https://packages.debian.org/bullseye/libsdl2-2.0-0)

### PREBUILT

"Our buildbot tries to build for Raspberry Pi for each commit, and uploads successful builds to a public webserver. If you want to grab these, it can save you time, especially if you're building on the RPi itself. You can grab the prebuilt library [here](https://buildbot.libsdl.org/sdl-builds/sdl-raspberrypi/?C=M;O=D) ... the number represents the Buildbot build number; the bigger the number, the newer the build. These are built with a cross-compiler, with some version of Raspbian in mind, but should work with almost any RPi distro and in a cross-compiler environment, too. We don't promise anything about the quality of these builds, though, and welcome feedback to improve them. Unpack the tarball in the root of your filesystem and it'll install headers, libraries, and sdl2-config in /usr/local (or install wherever)."

[SDL2 GitHub repository](https://github.com/libsdl-org/SDL/actions?C=M;O=D)

### Cross-compiling

"If you want to build SDL on your Raspberry Pi directly, just build it "the Unix way," as the RPi is, more or less, a standard Linux system. It can be built with X11 support, and also can do OpenGL ES rendering directly to the screen without an X server, to save resources. In theory, Wayland could also be supported, but at the time of this writing it doesn't configure/compile correctly (send patches!)."

[Instructions](https://github.com/oxygine/SDL/blob/master/docs/README-raspberrypi.md)

