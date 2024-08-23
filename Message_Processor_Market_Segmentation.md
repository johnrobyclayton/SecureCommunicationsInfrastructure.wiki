A [[Message_Processor]] can provide different [[Public_Encryption_Key]]s to different market segments. This allows them to prioritize different markets. It can process the instructions of a [[Data_Header_Block_File]] that was [[Decrypt]]ed using the [[Private_Decryption_Key]] of high priority markets before processing the instructions of a [[Data_Header_Block_File]] that was decrypted using the [[Private_Decryption_Key]] of a lower priority market. It also allows them to measure the size of different market segments with respect to their products.

The [[Public_Encryption_Key]]s are supplied to [[Secure_Communicator]]s to enable them to [[Encrypt]] [[Data_Header_Block_File]]s. 

These [[Data_Header_Block_File]]s are [[Encrypt]]ed using the [[Public_Encryption_Key]] so that they may be [[Decrypt]]ed by [[Message_Processor]]s using their [[Private_Decryption_Key]]. 

A [[Message_Processor]] can provide different [[Public_Decryption_Key]]s to different market segments so that the different market segments can be given different sets of information about a [[Message_Processor]]'s services.

The [[Public_Decryption_Key]]s are supplied to [[Secure_Communicator]]s to enable them to [[Decrypt]] [[Data_Header_Block_File]]s on the [[Storage_Server]]s that the [[Message_Processor_OS_Creator]] has selected that they have [[Encrypt]]ed using their [[Private_Encryption_Key]].

