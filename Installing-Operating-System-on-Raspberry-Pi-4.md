### Raspberry Pi OS with desktop (previously called "Raspbian")
Release date: December 5th 2023  
System: 64-bit  
Kernel version: 6.1  
Debian version: 12 (bookworm)  

### Which SDL2 packages are included by default

https://packages.debian.org/bookworm/libsdl2-2.0-0  
Package: libsdl2-2.0-0 (2.26.5+dfsg-1)  
Simple DirectMedia Layer
SDL is a library that allows programs portable low level access to a video framebuffer, audio output, mouse, and keyboard.  
This version of SDL is compiled with X11 and Wayland graphics drivers and OSS, ALSA, sndio and PulseAudio sound drivers.


`pi@raspberrypi:~ $ sudo apt list --installed | grep sdl2`  
`WARNING: apt does not have a stable CLI interface. Use with caution in scripts.`  
**`libsdl2-2.0-0/stable,now 2.26.5+dfsg-1 arm64 [installed,automatic]`**  
`libsdl2-image-2.0-0/stable,now 2.6.3+dfsg-1 arm64 [installed,automatic]`  
`libsdl2-mixer-2.0-0/stable,now 2.6.2+dfsg-2 arm64 [installed,automatic]`  
`libsdl2-ttf-2.0-0/stable,now 2.20.1+dfsg-2 arm64 [installed,automatic]`  




### Which backend windowing manager to use
* $ sudo raspi-config
  * 6: Advanced Options -> A6: Wayland
    * X11
    * Wayland (default) 

