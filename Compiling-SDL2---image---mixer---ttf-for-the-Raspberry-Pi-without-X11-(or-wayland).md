### WORK IN PROGRESS  
Reference: 
https://lektiondestages.art.blog/2020/03/18/compiling-sdl2-image-mixer-ttf-for-the-raspberry-pi-without-x11/

These are the steps followed for a Raspberry Pi 4 with 2 GB of memory as the user "**pi**":

`sudo apt update`  
`sudo apt install cmake`  
`cd ~/Documents`  
`mkdir install`  
`cd install`  

# Uninstall all of the system-provided libraries
`sudo apt remove -y libsdl2*`  
`sudo apt autoremove -y`  
`sudo apt autoclean`  
# Install build tools  
`sudo apt install --no-install-recommends build-essential autoconf automake libtool`

# Build and install SDL2
`sudo apt install libasound2-dev libudev-dev libdbus-1-dev`  
`wget https://www.libsdl.org/release/SDL2-2.26.5.tar.gz`  
`tar zxf SDL2-2.26.5.tar.gz`  
`cd SDL2-2.26.5`  
`./autogen.sh`  
`./configure --disable-pulseaudio --disable-esd --disable-video-wayland --disable-video-opengl --disable-video-x11`  
`make -j $(grep -c '^processor' /proc/cpuinfo 2>/dev/null)`  
`sudo make install`  
`cd ..`  
