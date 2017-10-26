INTRODUCTION:
    
                                          
The basic idea of making standard Linux hard real-time is that a small high priority real-time kernel runs between the hardware and standard Linux.
                                   
 The real-time scheduler of the real-time kernel treats the standard Linux kernel as an idle task, which when given a chance to run, executes its own scheduler to schedule normal Linux processes.
                                       
Interrupt management is another factor handled by the real-time kernel. When an interrupt gets triggered during the execution of a real-time task, it is first received by the real-time kernel and stored.
                                   
Different mechanisms are used to pass the interrupts from real-time kernel to normal Linux kernel. Xenomai uses an Interrupt pipeline from the ADEOS Project.
                                   
Xenomai is about making various real-time operating system APIs available to Linux-based platforms. When the target Linux kernel cannot meet the requirements with respect to response time constraints, Xenomai can also supplement it for delivering stringent real-time guarantees.
