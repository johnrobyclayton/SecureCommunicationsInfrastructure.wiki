Contains a [[Decrypted_Message_Processor_OS_Component_File]]

A [[Signed_Message_Processor_OS_Block_File]] Is XORed with a [[Random_Data_Block]] to produce a second apparently [[Random_Data_Block]].

These two [[Random_Data_Block]]s are the [[Decrypted_Message_Processor_OS_Component_File]]s.

These [[Decrypted_Message_Processor_OS_Component_File]]s are then [[Encrypt]]ed with the [[Hosted_Message_Processor_Platform]]'s [[Public_Encryption_Key]] to form the [[Encrypted_Message_Processor_OS_Component_File]]

When the [[Message_Processor_OS_Carrier]] presents their collection of [[Encrypted_Message_Processor_OS_Component_File]]s to a [[Hosted_Message_Processor_Platform]] the [[Hosted_Message_Processor_Platform]] would attempt decryption of them all to produce potential [[Decrypted_Message_Processor_OS_Component_File]]s]].

The potential [[Decrypted_Message_Processor_OS_Component_File]]s are then XORed together in each pair combination. 

Each of the resulting files would be tested to see if they are a valid [[Signed_Message_Processor_OS_Block_File]] for the [[Hosted_Message_Processor_Platform]]