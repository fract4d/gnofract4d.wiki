These instructions are courtesy of JB Langston. I don't own a Mac personally, so new releases are not always tested on the Mac, and I can't really help if there's a problem, but do post your issue to the forum and someone may be able to help you out. 

1) Install XCode. 

An installer for XCode is included on the Operating System DVD that ships with every Mac, and the latest version is also available for download from [[http://developer.apple.com/tools/down.../.](http://developer.apple.com/tools/download/|http://developer.apple.com/tools/download/.)] I last tested these instructions using XCode 2.4.1. 

2) Install Apple X11. 

An installer for X11 is included on the Operating System DVD that ships with every Mac. Run the Installer, select the X11 option, and follow the instructions. 

3) Install MacPorts. 

You can download an installer for the latest verison from http://www.macports.org/. I last tested these instructions using MacPorts 1.4.0. 

4) Build py-gtk2. 

This is the library that gnofract4d uses for its GUI. To build and install py-gtk2 using MacPorts, run the following command from a Terminal: 

sudo port install py27-gtk2 (on OS X Lion; older ones should maybe use py-gtk) 

Sudo will prompt you for your username and password and you must be an administrator on your computer in order to use sudo. After you enter your password, MacPorts will automatically download and compile py-gtk2 and all its many dependencies. This will take a very long time, so do something else for an hour or so while the software compiles in the background. 

5) Build gnofract4d 

Download the latest gnofract4d source file from gnofract4d.sf.net and extract the file. Open a Terminal and go to the extracted directory. Type the following command to build: 

./setup.py build 

6) Make necessary changes 

Edit the file gnofract4d file in the root of the extracted gnofract4d directory. Change the first line from: 

  1. !/usr/bin/env python 

to: 

  1. !/opt/local/bin/python2.7 (or try /opt/local/bin/python if that was not found) 

This forces gnofract4d to use the version of python that MacPorts installed, which is already configured to work correctly with py-gtk2. 

7) Run and enjoy 

Start X11.app, and in the xterm that appears, change to the extracted gnofract4d directory. Run gnofract4d using the command: 

./gnofract4d 

gnofract4d should come up and you should be able to use it just as you would on Linux. 

  
On Mountain Lion, you may need to edit ~/.gnofract4d and change 
    
    [compiler]
    name = gcc
    

to 
    
    [compiler]
    name = llvm-gcc-4.2
    
