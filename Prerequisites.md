On Debian-based systems, you need the build-essential package, among others:

sudo apt-get install build-essential gcc libncurses5-dev libssl-dev
    
The libncurses5-dev package will make it easier to configure the kernel, so make sure to install it. Other Linux operating systems will have a similar program, but this may be under a different name. For example, if you’re using Fedora, it’s called ncurses.
GNU Compiler Collection (GCC). This is the tool responsible for translating the raw source code into something understandable to computers. That is to say, compiling.
