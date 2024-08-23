A [[Storage_Server]] is one of the central components of the [[Secure_Communication_Infrastructure]].

A Storage Server]] is managed and maintained by a [[Storage_Server_Maintainer]].

A [[Storage_Server]] acts as a dead drop for encrypted packets. [[Encrypt]]ed packets in the form of [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s are uploaded by [[Encrypted_File_Uploader]]s, stored on the [[Storage_Server]]s and wait to be downloaded by [[Encrypted_File_Downloader]]s. 

[[Message_Processor]]s and [[Secure_Communicator]]s both act as [[Encrypted_File_Uploader]]s and [[Encrypted_File_Downloader]]s.

[[Encrypted_File_Downloader]]s that have the appropriate [[Decryption_Key]]s can utilize the information in the [[Encrypt]]ed packets.. 

All [[Storage_Server]]s receive data from [[Encrypted_File_Uploader]]s in the form of [[Encrypted_Storage_Server_Upload_File]]s. These files have been [[Encrypt]]ed with one of the [[Storage_Server]]s [[Public_Encryption_Key]]s.

The [[Storage_Server]]s then make available for download any [[Data_Body_Block_File]]s or [[Data_Header_Block_File]]s to [[Encrypted_File_Downloader]]s according to their [[Storage_Server_Policies]].

To upload data to a [[Storage_Server]] in [[Storage_Server_Upload_Block_File]]s the [[Encrypted_File_Uploader]] must have a [[Storage_Server_Upload_Account]] with the [[Storage_Server_Maintainer]]. 

To download data from a [[Storage_Server]] the [[Encrypted_File_Downloader]] must have a [[Storage_Server_Download_Account]] with the [[Storage_Server_Maintainer]]. 

A [[Storage_Server]] needs to be able to process incoming files that have been encrypted using any of the [[Storage_Server]]'s [[Public_Encryption_Key]]s.

A Single [[Storage_Server]] will use multiple encryption keys across multiple encryption methods to achieve the following goals:

*Change encryption methods in response to new technologies or discovery of flaws in current technologies.

*Change keys to avoid over use of a single [[Encryption/Decryption_Key_Pair]].

*Extending the size of keys used to increase the strength of encryption.

*[[Storage_Server_Market_Segmentation]].

*[[Storage_Server_Product_Prioritization]].

Hence it will need to be able to process files using multiple encryption methods and keys.

A [[Storage_Server]] receives a variety of [[Encrypted_Storage_Server_Upload_File]]s from [[Encrypted_File_Uploader]]s. Once received it attempts [[Decrypt]]ion of it using the available [[Decryption_Key]]s. 

*If the [[Decrypt]]ed file is a valid [[Storage_Server_Upload_Block_File]] then the contained [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s will be stored awaiting download by [[Encrypted_File_Downloader]]s.

*An [[Encrypted_Storage_Server_Payment_Block_File]], once [[Decrypt]]ed can pay for [[Storage_Server_Upload_Account]] renewal, [[Storage_Server_Download_Account]] renewal, [[Data_Body_Block_File]] storage time extension. and [[Data_Header_Block_File]] Storage time extension.

*An [[Encrypted_Disposal_Instruction_File]]s, once [[Decrypt]]ed, contains instructions for the [[Storage_Server]] to dispose of stored files before their paid for Storage time runs out.

The [[Storage_Server]] disposes of [[Data_Header_Block_File]]s when their paid for storage time expires, when [[Storage_Server_Policies]] require the disposal or when an [[Encrypted_Disposal_Instruction_File]] is received containing an instruction to dispose of this file.

The [[Storage_Server]] disposes of [[Data_Body_Block_File]]s when their paid for storage time expires, when [[Storage_Server_Policies]] require the disposal or when an [[Encrypted_Disposal_Instruction_File]] is received containing an instruction to dispose of this file.

