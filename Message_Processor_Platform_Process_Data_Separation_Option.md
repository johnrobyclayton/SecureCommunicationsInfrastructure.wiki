# Message_Processor_Platform_Process_Data_Separation_Option

A [[Message_Processor]] only gets one chance.

A [[Message_Processor_OS]] only gets to run on a [[Hosted_Message_Processor_Platform]] until it stops running.

There is no rebooting.

So a [[Message_Processor_OS]] needs to be very stable and must be able to recover from any errors.

Using a hyper-visor architecture that runs virtual machines which can be restarted is a good answer to this requirement.

A [[Message_Processor_Platform]] that provides a dedicated processor and dedicated physical memory for the hyper-visor to run on while virtual machines run on separate physical processors using their own dedicated memory would be very robust. having a second dedicated processor and dedicated physical memory for a backup hyper-visor would be even better.

This would not be the only solution.

Another type of [[Message_Processor_Platform]] might be a cluster of system on chip devices like arduinos. One could handle downloading and decrypting, another encrypting and uploading, one could handle monitoring itself for tampering, another could be a central controller and a rack of them could be used for processing messages in parallel.

There will be a wide variety of [[Message_Processor_Platform]]s all providing different facilities and using different technologies.
