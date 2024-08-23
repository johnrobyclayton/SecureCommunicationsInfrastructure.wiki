A [[Storage_Server]] can have many products.

These products can cover [[Storage_Server_Upload_Account]]s, [[Storage_Server_Download_Account]]s and the storage of data files.

These products can be differentiated by various data storage, and data transfer parameters.

!!! Latency
This is the time taken for a [[Storage_Server]] to respond to a request for a file.

!!! Data Transfer Speed
This is the rate at which data is transferred

!!! Data Volume
This is the magnitude of data

!!!Convenience of Accessibility

!!! Time
This is obviously the time available

!!!Money
This is the cost of a product and would be recorded in the [[Storage_Server_Charge]]s


Examples

!!!A [[Storage_Server_Upload_Account]] can have:

A short amount of time between sending a [[Storage_Server_Upload_Block_File]] containing a [[Data_Header_Block_File]] or a [[Data_Body_Block_File]] to the [[Storage_Server]] and the [[Data_Header_Block_File]] or the [[Data_Body_Block_File]] being made available for Download.
 
A high data upload speed capacity at the [[Storage_Server]]

A large limit of the size of [[Storage_Server_Upload_Block_File]]s that can be uploaded

A large number of [[Storage_Server_Upload_Block_File]]s can be uploaded per time period

A [[Storage_Server_Upload_Account]] can be used to upload data in one network/geographic location and any contained [[Data_Header_Block_File]]s or [[Data_Body_Block_File]]s can be downloaded at multiple network/geographic locations.

The account could have a long time before renewal is required.

This example would be a high performance account and would be priced accordingly.


!!!A second example:

A long wait time before initially uploading data and its being processed by the [[Storage_Server]] and uploaded files are made available for download.

Low bandwidth for uploads.

A limited number of uploads per account renewal.

Small upload files only, perhaps only allowing [[Data_Header_Block_File]]s.

The [[Storage_Server]] might only exist in one physical location and with a single IP address.

Account renewal periods may very short.

This will be a low performance and low cost account.


!!Some types might be optimized for certain applications.


!!![[Storage_Server]]s used for real time voice communications might have the following features:

Short turn around time for processing uploaded files.

High speed uploads

High to unlimited number of uploads.

Very Small upload files.

The [[Storage_Server]] would be closely networked with other Storage Server]]s and [[Message_Processor]]s that are similarly optimized for voice communications.

Accounts could exist for the duration of a single call. 

!!! Long Term Secure Storage

Initial processing of Uploaded files would result in data being stored on Tape in cold storage.

Upload would handle large files with resume support and/or multi volume file upload.

Upload Speed would not need to be high

Single upload.

Very large upload files.

The [[Storage_Server]] may wait for an initial message containing a retrieval code that triggers the tape stored file being made available for download. The [[Storage Server]] would send a message back once the file was ready for downloading.

Accounts would last for a single upload.

This type of account could be used to store encrypted backups of operating systems for devices that are crossing borders where searching of devices takes place. The Operating system and data can be stored, the system can then have a clean operating system loaded with no data while it is subject to searching, once the crossing has been made to a secure location the backup can be retrieved and loaded. For an added level of security a one time pad and XORed encrypted file can be stored on separate [[Storage_Server]]s. These can then both be retrieved and combined to get the original backup.


These have all been products for [[Storage_Server_Upload_Account]]s.

Similar products can exist for [[Storage_Server_Download_Account]]s.

There can also be many file storage products that similarly have different parameters and price points for different applications and markets.

