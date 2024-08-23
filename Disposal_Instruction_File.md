When a [[Data_Header_Block_File]] or a [[Data_Body_Block_File]] is initially uploaded to a [[Storage_Server]] by an [[Encrypted_File_Uploader]], a payment is included to store and server the files for a period of time.

The [[Storage_Server]] will delete these files once the time runs out.

For each file in a [[Storage_Server_Upload_Block_File]] that is going to be stored on the [[Storage_Server]] there can be instructions concerning the disposal of the file.

Files might be left on the [[Storage_Server]] until the time paid for runs out and the [[Storage_Server]] deletes it according to the [[Storage_Server_Policies]]. This is the default behavior.

[[Storage_Server]]s can be instructed to delete files earlier than the default. A [[Storage_Server]] might even have [[Storage_Server_Policies]] that allow for some prorate refund on file storage charges.

This file contains instructions on when to dispose of files on a [[Storage_Server]].

A [[Disposal_Instruction_File]] is also included in a [[Storage_Server_Upload_Block_File]] that is used to extend the time that a file is stored and server for. 

The [[Disposal_Instruction_File]] can include [[Disposal_Code]]s. These codes can be associated with any file included or identified in the [[Storage_Server_Upload_Block_File]]. Upon receipt of a [[Disposal_Request_File]] or an [[Encrypted_Disposal_Request_File]] these [[Disposal_Codes]] can be used to verify the authenticity of the [[Disposal_Request]] and identify the files which can be deleted.

