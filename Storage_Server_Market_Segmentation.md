The [[Public_Encryption_Key]]s are supplied to [[Secure_Communicator]]s to enable them to [[Encrypt]] [[Storage_Server_Upload_Block_File]]s so that they may be uploaded to [[Storage_Server]]s. The [[Storage_Server]] will the use its [[Private_Decryption_Key]]s to [[Decrypt]] the [[Storage_Server_Upload_Block_File]].

A [[Storage_Server]] can provide different [[Public_Encryption_Key]]s to different market segments. This allows them to prioritize different markets. It can attempt decryption using the [[Private_Decryption_Key]] of high priority markets more regularly than the [[Private_Decryption_Key]] of lower priority markets. It also allows them to measure the size of different market segments with respect to their products.

The [[Public_Decryption_Key]]s are supplied to [[Secure_Communicator]]s to enable them to [[Decrypt]] [[Data_Header_Block_File]]s on the [[Storage_Server]] that the [[Storage_Server_Maintainer]] has placed on the [[Storage_Server]] themselves that they have [[Encrypt]]ed using their [[Private_Encryption_Key]].

A [[Storage_Server]] can provide different [[Public_Decryption_Key]]s to different market segments so that the different market segments can be given different sets of information about a [[Storage_Server]]'s services.

Addresses are provided to [[Secure_Communicator]]s to enable them to upload data to and download data from the [[Storage_Server]]. 

A [[Storage_Server]] can provide different addresses to different market segments for load and value balancing can be performed.

