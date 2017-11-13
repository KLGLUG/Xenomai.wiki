


       First we search for added xenomai features in our compiled linux kernel
                 dmesg grep | xenomai 
                 dmesg grep | xenomai-i
  
      Next we perform functional testing on the kernel
                      
                      ./switchtest
                      ./latencytest
                      ./clocktest 