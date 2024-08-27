# Associated_Files

When files are stored on a storage server they are in groups. These files are [[Associated_Files]] of each other.

These groups are made up of at least one [[Data_Header_Block_File]] and zero or more [[Data_Body_Block_File]]s

When these files are sent to a [[Storage_Server]] in a [[Storage_Server_Upload_Block_File]] a [[Disposal_Instruction_File]] or an [[Encrypted_Disposal_Instruction_File]] may be included. This file contains instructions on when to delete this group of files.
