This is a code that is used to tell a [[Storage_Server]] that a file can be deleted.

The code is a [[Signature_Verification_Key]]. This and the [[Signature_Verification_Method]] would also be included in the [[Disposal_Instruction_File]].

The [[Disposal_Instruction_File]] is included in the [[Encrypted_Storage_Server_Upload_File]]s that contain [[Data_Header_Block_File]]s or [[Data_Body_Block_File]]s and in [[Encrypted_Storage_Server_Upload_File]]s that contain payments to extend the time that files are served for.

The [[Disposal_Instruction_File]] can contain disposal instructions for multiple files.

A disposal request is a collection of [[Hash_File]]s and a [[Signature_File]]. These are contained in the [[Disposal_Request_File]] and the [[Encrypted_Disposal_Request_File]] to authorize deletion of a file. 

A [[Disposal_Request_File]] or an [[Encrypted_Disposal_Request_File]] may contain multiple disposal requests.

The [[Storage_Server]] would index the files it serves using the [[Data_Header_Block_File_Index]]. The [[Storage_Server]] would also index the files it serves by variety of hashes.

A [[Disposal_Request_File]] is included in a [[Encrypted_Storage_Server_Upload_File]].

An [[Encrypted_Disposal_Request_File]] is a type of [[Encrypted_Storage_Server_Upload_File]].

Upon receipt of a disposal request a [[Storage_Server]] will check the hashes in the disposal request with the hash indexes it maintains of its files. If the [[Storage_Server]] identifies a file that matches the request it will verify the [[Signature_File]] against the file so identified using the [[Signature_Verification_Key]] and the [[Signature_Verification_Method]]. If the verification succeeds then the file can be disposed of.


