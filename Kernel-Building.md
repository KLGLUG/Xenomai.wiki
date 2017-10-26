Kernel Configuration File:

Before compiling the kernel, you need to tell GCC how you want it done. You do this using a command line tool called make.("sudo make localmodconfig")
This creates a file called .config, which tells GCC what to compile from the kernel sources. The make localmodconfig command detects currently running kernel components, and marks them for compilation. If the kernel is inside a folder you own, you won’t need sudo for it to work.

Further Configuration:
    
Inside the kernel source folder, there’s a file called .config. This is what GCC will use to choose what to compile. Instead of editing it manually (not recommended), you’ll instead use a few terminal tools. This will make selecting compile options much easier.("sudo make nconfig")

Compiling and installation:

("sudo make -j$(nproc --all)")

You will not need sudo if you downloaded the kernel sources off the web. The second part of the command helps speed up the kernel compile time, by taking advantage of all your CPU cores. 
You may get rid of this, or change the number to something else (e.g. -j2), if you want to use your computer for other tasks without too many hiccups. However, this will also make the compiling slower!.


Command: ("sudo make modules_install")

sudo make install

This will automatically copy the kernel to your /boot folder and generate the appropriate files to make it work.
