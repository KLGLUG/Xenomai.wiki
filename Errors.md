Xenomai errors:
        
                                              
1.First we configured our kernel: 
    
             We have downloaded the latest kernel version i.e linux-4.13.1 and configured that and compiled using commands like.These both are used for configuring. (sudo make localmodconfig),(sudo make nconfig)
This is used for compiling (sudo make -j$(nproc --all))
                                   
Later we compiled our kernel:
           During this compiling process we  built a kernel which displayed in the form of an image. Now to dis kernel we need to patch xenomai which is an other process.
                                                            
Patching kernel with xenomai:
          During this process  we have patched our xenomai with new kernel version i.e the xenomai version which we took  should approximately match with our kernel version which we built but here both the versions dint match that is why we got an error saying unable to patch kernel-4.13.1 with ipipe-core-3.18.20-x86 -7.patch.
                                         
Inorder to rectify this error we took the old linux version i.e linux-3.14.17 and downloaded that version and continued the same process of configuring and compiling. During that process we got error like  code model does not support kernel PIC mode.
     