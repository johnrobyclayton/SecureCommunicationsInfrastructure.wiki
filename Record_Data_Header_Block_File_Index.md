Any [[Encrypted_File_Downloader]] will need to download all [[Data_Header_Block_File]]s on a [[Storage_Server]] and attempt to [[Decrypt]] them to identify which [[Data_Header_Block_File]]s and [[Data_Body_Block_File]] are intended for them.

All [[Data_Header_Block_File]]s on a [[Storage_Server]] will have a [[Data_Header_Block_File_Index]]. This is a number will be unique and will be ordered. This enables [[Encrypted_File_Downloader]]s to keep track of what [[Data_Header_Block_File]]s they have already downloaded and what new ones are available for download.

   