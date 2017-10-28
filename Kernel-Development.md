What Is a Kernel? <br>

In short, it’s a vital part of your operating system, if not the most important. An operating system is responsible for letting your programs function, by allowing them access to your hardware. However, it’s the kernel which actually carries all these jobs out.<br>

What Is Compiling?<br>

Generally, programs are written in a human readable format. This makes it easier for people to create software. For example, the Linux kernel is written mainly in a programming language called C. However, computers can’t understand this. They only recognize a complicated language called machine code. To do so, the lines of text need to be translated using a special piece of software called a compiler.
Different compilers are used to convert different programming languages. For example, GCC is a compiler which translates C code into machine code (among others). But that’s not all they do — compilers can also optimize the translated code for specific machines. Along with this, they can also remove unwanted features from programs whilst doing so.<br>

Obtaining Kernel Sources <br>

You can’t make a fire without fuel. Likewise, you can’t compile programs if you don’t have the code for it in the first place. The method is generally the same for most Linux operating systems with a few exceptions. Many of them supply their own custom kernel sources. You should try and use that if you can. For example, if you’re using a Debian-based operating system such as Ubuntu, you should install the sources using these commands:
sudo apt-get update <br>

sudo apt-get install linux-source <br>

You’ll see a file that ends with .tar.bz2. This is the source you’ll be using. Extract it with this command: <br>

sudo tar xjvf linux-source-4.4.0.tar.bz2 <br>


Alternative Method <br>
If you like, you may obtain your sources from the official Linux Kernel website. I recommend this only if your Linux operating system doesn’t provide them. Select the version you want and download away. If you go through this route, you should download it to an empty folder. This way, if you want to compile more kernels in the future, you’ll have a nice folder to keep them organized in.


Having done this, extract the file with this command:
tar xJvf linux-4.9.11.tar.xz

customize the Kernel
This is the step where you can choose what parts of the kernel you want to get rid of. For example, the kernel ships with a lot of different drivers for a variety of devices. If you don’t need that support, getting rid of them can yield some speed benefits, along with a smaller kernel.

Prerequisites
Before you proceed, you must install some programs that will let you customize and compile it.
On Debian-based systems, you need the build-essential package, among others:
sudo apt-get install build-essential gcc libncurses5-dev libssl-dev
The libncurses5-dev package will make it easier to configure the kernel, so make sure to install it. Other Linux operating systems will have a similar program, but this may be under a different name. For example, if you’re using Fedora, it’s called ncurses.
Kernel Configuration File
Before compiling the kernel, you need to tell GCC how you want it done. You do this using a command line tool called make. Type in this command:
sudo make localmodconfig
This creates a file called .config, which tells GCC what to compile from the kernel sources. The make localmodconfig command detects currently running kernel components, and marks them for compilation. If the kernel is inside a folder you own, you won’t need sudo for it to work.
You may come across some messages like the one below. Just press the Enter key to skip them — they’re usually just new kernel features.
However, localmodconfig is not perfect! If you’re not currently using some parts of your computer, it may not detect all the things it supports. As such, you need to enable them manually. Alternatively, you can skip this step entirely and use the next command instead. This will compile the new kernel with the same options as the one you’re currently using.
If you’d prefer that, but used the localmodconifg command before, do this:
sudo make clean
This will give you a clean build. You should also use this command if you’ve compiled a kernel with these sources before.
Inside the kernel source folder, there’s a file called .config. This is what GCC will use to choose what to compile. Instead of editing it manually (not recommended), you’ll instead use a few terminal tools. This will make selecting compile options much easier.
Having done this, fine tune it further:
sudo make nconfig

Compiling & Installing the Kernel
Now that you’ve created a custom make file, you’ll need to compile the kernel. Type in this command:
sudo make -j$(nproc --all)
You will not need sudo if you downloaded the kernel sources off the web. The second part of the command helps speed up the kernel compile time, by taking advantage of all your CPU cores. You may get rid of this, or change the number to something else (e.g. -j2), if you want to use your computer for other tasks without too many hiccups. However, this will also make the compiling slower!
This process can and will take a very long time. The less you chose to compile, the shorter it will be. Even so, you’ll probably need to be patient.
Afterwards, type this command in to finish compiling the rest of the kernel:
sudo make modules_install
To actually use this kernel, you’ll need to enter this command:
sudo make install
This will automatically copy the kernel to your /boot folder and generate the appropriate files to make it work.


