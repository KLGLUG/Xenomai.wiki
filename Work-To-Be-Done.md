Work to be done:

    1 Installation steps of Porting Xenomai in x86 architecture
 
 Specifications :
   Architecture : x86
   Processor    : i5 3rd generation
   RAM            :  4GB
 
Requirements :
•  Machine running any Debian based GNU/Linux Distribution.
•  Linux Kernel  http://www.kernel.org/
•  Xenomai Kernel               
   Version 2 https://xenomai.org/downloads/xenomai/stable/xenomai-2.6.5.tar.bz2
 
2.Preparing the Linux Kernel and Xenomai
 
   First we have to download the require kernel and xenomai versions.
     Xenomai:
        (wget http://xenomai.org/downloads/xenomai/stable/latest/xenomai-2.6.4.tar.bz2)
        Extract the compressed file
        (tar xfvj xenomai-2.6.4.tar.bz2)
     Kernel:  
       (wget  https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.14.17.tar.gz)
       Extract the compressed file
       (tar xfvj linux-3.14.17.tar.gz)
 
After extracting the xenomai and kernel we need to Configure Xenomai Kernel.Before configure the kernel we require some Prerequisites that packages installed by terminal.then we have to Patch the Linux kernel with Xenomai ipipe patch.Here we want to change directory
              ($cd linux-3.14.17)
              ($../xenomai-2.6.4/scripts/prepare-kernel.sh)
then Configure the linux kernel by make menuconfig
    