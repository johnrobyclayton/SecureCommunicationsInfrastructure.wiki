[[Encrypted_File_Downloader]]s wanting to check a [[Storage_Server]] for new messages will first check the latest [[Data_Header_Block_File_Index]] that they have downloaded from that [[Storage_Server]].

They will then download any [[Data_Header_Block_File]]s with a higher [[Data_Header_Block_File_Index]] than the latest one they have already downloaded.

For each [[Data_Header_Block_File]] they download they will [[Record_Data_Header_Block_File_Index]] so that they know which [[Data_Header_Block_File]]s that they have already Downloaded.