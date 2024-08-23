File uploaded to [[Storage_Server]] by [[Message_Sender]]s containing all files needed to store data on a [[Storage_Server]]

A [[Storage_Server_Upload_Block_File]] can be made up of files that may or may not be previously [[Encrypt]]ed with the [[Storage_Server]]'s [[Public_Encryption_Key]]. In either case the [[Storage_Server_Upload_Block_File]] will also be encrypted with the  [[Storage_Server]]'s [[Public_Encryption_Key]] and the [[Manifest]] will tell the [[Storage_Server]] which ones will need to be [[Decrypt]]ed again. 

It can contain files:

[[Data_Header_Block_File]]s

[[Data_Body_Block_File]]s

[[Encrypted_Storage_Server_Payment_Block_File]]

[[Storage_Server_Payment_Block_File]]

[[Encrypted_Disposal_Instruction_File]]

[[Disposal_Instruction_File]]
