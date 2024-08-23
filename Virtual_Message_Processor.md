A [[Message_Processor]] is identified to the rest of the secure communication infrastructure by the [[Public_Encryption_Key]] that is used to [[Encrypt]] [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s that are intended for it that it uses its [[Private_Decryption_Key]] to [[Decrypt]] and subsequently processes. 

A [[Message_Processor]] can have more than one [[Decryption_Key]]. This means that a single [[Message_Processor]] can appear to be more than one [[Message_Processor]].

A [[Message_Processor_OS_Creator]] can distribute [[Encrypted_Message_Processor_OS_Component_File]]s for multiple [[Message_Processor_OS]]es across multiple [[Message_Processor_Platform]]s across multiple [[Message_Processor_Platform_Host]]s. 

These different [[Message_Processor_OS]]es can share [[Decryption_Key]]s. 

Once loaded on different [[Message_Processor_Platform]]s, hosted by different [[Message_Processor_Platform_Host]]s these [[Message_Processor_OS]]es can form, what appears to be a single [[Message_Processor]].

Different [[Message_Processor_Platform]]s may have different capabilities. There would also be common groups of capabilities across different [[Message_Processor_Platform]]s. These can be combined and differentiated through the use of shared and separate [[Decryption_Key]]s.

[[Message_Processor]]s that share [[Decryption_Key]]s will need to have a mechanism to co-ordinate their actions. They would use a [[Storage_Server]] that provides a low latency, low cost for small files service to exchange control information with each other.