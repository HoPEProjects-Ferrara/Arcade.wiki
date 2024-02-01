### WORK IN PROGRESS  
Reference:  
https://lektiondestages.art.blog/2020/03/18/compiling-sdl2-image-mixer-ttf-for-the-raspberry-pi-without-x11/

These are the steps followed for a Raspberry Pi 4 with 2 GB of memory running Raspberry OS "**bookworm**" as the user "**pi**".  
* Work is done in the directory "**install_dir**".  
* Compiled libraries will be written to “**/usr/local/lib**”.    

# Prepare directory
`sudo apt update`  
`sudo apt full-upgrade`  
`sudo apt install cmake`  
`cd ~/Documents`  
`mkdir install_dir`  
`cd install_dir`  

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
`sudo make install_dir`  
`cd ..`  

# Build and install SDL_image
`sudo apt install libpng-dev libjpeg-dev`  
`wget https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.6.3.tar.gz`  
`tar zxf SDL2_image-2.6.3.tar.gz`  
`cd SDL2_image-2.6.3`  
`./autogen.sh`  
`./configure --disable-bmp --disable-gif --disable-lbm --disable-pcx --disable-pnm --disable-svg --disable-tga --disable-tif --disable-xcf --disable-xpm --disable-xv --disable-webp`  
`make -j $(grep -c '^processor' /proc/cpuinfo 2>/dev/null)`  
`sudo make install`  
`cd ..`  

# Build and install SDL_ttf
`sudo apt install libfreetype6-dev`  
`wget https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.20.1tar.gz`  
`tar zxf SDL2_ttf-2.20.1.tar.gz`  
`cd SDL2_ttf-2.20.1`  
`./autogen.sh`  
`./configure --without-x`  
`make -j $(grep -c '^processor' /proc/cpuinfo 2>/dev/null)`    
`sudo make install`  
`cd ..` 

# Build and install SDL_mixer
`sudo apt install libflac-dev libogg-dev libmpg123-dev libmodplug-dev`  
`wget https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.6.2.tar.gz`  
`tar zxf SDL2_mixer-2.6.2.tar.gz`  
`cd SDL2_mixer-2.6.2`  
`./autogen.sh`  
`./configure --disable-music-midi --disable-music-opus`  
`make -j $(grep -c '^processor' /proc/cpuinfo 2>/dev/null)`    
`sudo make install`  
`cd ..`