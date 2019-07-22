# How to build your own games
This is an small guide to start making games for Bittboy/PocketGo (Not for beginners). Thanks to **Jonathan Holmes** _(crait#2411)_ for this guide.

## Step 1

Since we're working with Linux-based devices, you're going to need to run Linux. So, if you're on Windows, you'll need to install a Virtual Machine or Cyqwin or something like that. I installed VirtualBox and Xubuntu 18.04. I am terrible with Linux, so I'm not sure how compatible this would be for other Linux



## Step 2 
The BittBoy uses a custom firmware, so to build games for this firmware, we'll need to install the buildroot in your /opt/ folder as buildroot-bittboy. This does not come pre-compiled, so, install the source code, here: https://github.com/bittboy/buildroot You may also need to set permissions to allow writing to this directory and such.

## Step 3
Navigate to /opt/buildroot-bittboy/ in the terminal and run make menuconfig . After that, just save and exit the menuconfig.



## Step 4
Next, run make . This will take a LONG time, so go to the movies or call your mother or do something wholesome while you wait.

**Note:** If this doesn't go through, it's likely that it's halting because you don't have all the packages installed that you need. If the terminal outputs that certain commands are not found, you need to apt-get install them.

## Step 5
Create a folder for your project with your game's source code and create a makefile for it. Here's the one we used for _Midnight Wild_ game:

```
CHAINPREFIX=/opt/buildroot-bittboy/output/host
CROSS_COMPILE=$(CHAINPREFIX)/bin/arm-miyoo-linux-musleabi-

CC = $(CROSS_COMPILE)gcc
CXX = $(CROSS_COMPILE)g++
STRIP = $(CROSS_COMPILE)strip
SYSROOT     := $(shell $(CC) --print-sysroot)
SDL_CFLAGS  := $(shell $(SYSROOT)/usr/bin/sdl-config --cflags)
SDL_LIBS    := $(shell $(SYSROOT)/usr/bin/sdl-config --libs)

OUTPUTNAME = midnightwild/midnightwild.elf

DEFINES = -DHAVE_STDINT_H -DVERSION_BITTBOY
INCLUDES = -Iinclude $(SDL_CFLAGS)
OPT_FLAGS  = -Ofast -fdata-sections -fdata-sections -fno-common -fno-PIC -flto
EXTRA_LDFLAGS = -lasound -lmikmod -lmodplug -Wl,--as-needed -Wl,--gc-sections -flto -s

CFLAGS = $(DEFINES) $(INCLUDES) $(OPT_FLAGS) -std=gnu11 
CXXFLAGS = $(DEFINES) $(INCLUDES) $(OPT_FLAGS) -std=gnu++11 
LDFLAGS = -Wl,--start-group -lSDL -lSDL_image -lpng -ljpeg -lSDL_mixer -lfreetype -lSDL_ttf -logg -lvorbisidec -lmikmod -lmodplug -lm -pthread -lz -lstdc++ $(EXTRA_LDFLAGS) -Wl,--end-group

# Redream (main engine)
OBJS =  \
	src/main.o

.c.o:
	$(CC) $(CFLAGS) -c -o $@ $< 

.cpp.o:
	$(CXX) $(CXXFLAGS) -c -o $@ $< 

all: $(OBJS)
	$(CC) -o $(OUTPUTNAME) $(OBJS) $(CFLAGS) $(LDFLAGS)

clean:
	rm -f $(OBJS) $(OUTPUTNAME)
```

## Step 6

Build your software with make in the terminal and you should be good to go!

Do you want to find a good example of some source code for the BittBoy? Check out pingflood's IOTester: https://github.com/pingflood/iotester

If you want more support or questions join our **Discord** chat server [here](https://discord.me/retrogamehandhelds)