# Core_Processes_Of_The_Secure_Communication_Infrastructure

These are the [[Core_Processes_Of_The_Secure_Communication_Infrastructure]].

The [[Secure_Communication_Client]] is the software and hardware used by a [[Secure_Communicator]] to communicate with other [[Secure_Communicator]]s using the [[Secure_Communication_Infrastructure]]. 

A [[Secure_Communication_Client]] routs all communications through [[Storage_Server]]s.

All of the data that the [[Secure_Communication_Client]] downloads from a [[Storage_Server]] is either in a [[Data_Header_Block_File]] or a [[Data_Body_Block_File]]

[[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s are alway [[Encrypt]]ed.  
They would usually contain multiple files including a [[Manifest]] that describes the files.

All of the data that a [[Secure_Communication_Client]] uploads to a [[Storage_Server]] is in [[Storage_Server_Upload_Block_File]]s.

[[Storage_Server_Upload_Block_File]]s are always [[Encrypt]]ed using one of the [[Storage_Server]]s [[Public_Encryption_Key]]s. These are [[Encrypted_Storage_Server_Upload_File]]s.

[[Storage_Server]]s act as dead drops. [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s are sent to the [[Storage_Server]] in [[Storage_Server_Upload_Block_File]]s. The Storage Server then stores and makes available for download the [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s.

[[Storage_Server]]s are managed by [[Storage_Server_Maintainer]]s. 

The [[Storage_Server_Maintainer]] would use a [[Storage_Server_Management_And_Communication_Client]] to manage the [[Storage_Server]].

[[Storage_Server_Management_And_Communication_Client]] would be used to:
 
* Process incoming [[Storage_Server_Upload_Block_File]]s from [[Encrypted_File_Uploader]]s that have a current [[Storage_Server_Upload_Account]].

* Serve [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s to [[Encrypted_File_Downloader]]s who have a current [[Storage_Server_Download_Account]]

* Manage [[Storage_Server_Upload_Account]] and [[Storage_Server_Download_Account]] Registration and renewal.

* Store and manage the [[Decryption_Key]]s and [[Encryption_Key]]s needed to implement [[Storage_Server_Product_Prioritization]], [[Storage_Server_Market_Segmentation]] and to communicate with [[Curated_Information_List]]es, [[Storage_Server_Upload_Account]] and [[Storage_Server_Download_Account]] holders.

* Manage communication with [[Curated_Information_List_Administrator]]s to ensure that appropriate information is made available concerning [[Storage_Server_Policies]], [[Storage_Server_Product]]s and [[Storage_Server_Charge]]s.

[[Message_Processor]]s act as couriers between the [[Storage_Server]]s. They download [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s from [[Storage_Server]]s, process the information inside and then upload [[Storage_Server_Upload_Block_File]]s to [[Storage_Server]]s.

[[Message_Processor]]s are made up of [[Message_Processor_Platform]]s running [[Message_Processor_OS]]es. 

[[Message_Processor_Platform]]s are made by [[Message_Processor_Platform_Manufacturer]]s and sold to [[Message_Processor_Platform_Host]]s.

The [[Message_Processor_Platform_Host]]s look after the physical infrastructure of the [[Hosted_Message_Processor_Platform]]s, providing power, ventilation, network bandwidth and connectivity. 

The [[Message_Processor_Platform_Host]] announces the availability of a [[Message_Processor_Platform]] on a [[Curated_Information_List]] by sending the [[Curated_Information_List]] a [[Hosted_Message_Processor_Platform_Declaration_Block_File]] that provides information on the availability of [[Hosted_Message_Processor_Platform]]s to [[Message_Processor_OS_Creator]]s. 

The [[Message_Processor_OS_Creator]]s download  [[Hosted_Message_Processor_Platform_Declaration_Block_File]]s and use them while [[Creating_And_Deploying_A_Message_Processor_OS]]es.

The [[Message_Processor_OS_Creator]] creates [[Encrypted_Message_Processor_OS_Component_File]]s and uploads the to a [[Curated_Information_List]]. 

[[Message_Processor_OS_Carrier]]s download [[Encrypted_Message_Processor_OS_Component_File]]s from [[Curated_Information_List]]es that act as clearing houses for [[Encrypted_Message_Processor_OS_Component_File]]s. 

The [[Message_Processor_OS_Carrier]]s would load [[Encrypted_Message_Processor_OS_Component_File]]s into a [[Message_Processor_OS_Image_Store]] along with a [[Message_Processor_OS_Carrier_Payment_Instruction_File_By_Message_Processor_OS_Carrier]]. 

[[Message_Processor_Platform_Host]]s admit trusted [[Message_Processor_OS_Carrier]]s access to the [[Hosted_Message_Processor_Platform]]s to install Message Processor OS]]es.

The [[Message_Processor_OS_Image_Store]] Would be presented to a [[Hosted_Message_Processor_Platform]] that does not currently hold a [[Message_Processor_OS]]. The [[Hosted_Message_Processor_Platform]] would evaluate the available [[Encrypted_Message_Processor_OS_Component_File]]s and load any appropriate [[Message_Processor_OS]] that it found. If an appropriate  [[Message_Processor_OS]] is loaded then the newly created [[Message_Processor]] would [[Create_Message_Processor_OS_Carrier_Payment_Block_File]] and send it to an appropriate [[Storage_Server]].

The newly created [[Message_Processor]] would send payment to the [[Message_Processor_Platform_Host]] using the method specified in the [[Rental_Information_Block_File]] that was a part of the [[Hosted_Message_Processor_Platform_Declaration_Block_File]].

[[Message_Processor_Platform_Host]]s would purchase [[Message_Processor_Platform]]s from [[Message_Processor_Platform_Manufacturer]]s.

[[Storage_Server]]s  advertise their availability, and price list to a [[Curated_Information_List]]. This is a [[Storage_Server_List]]. The [[Storage_Server_List]] collects announcements from any [[Storage_Server]]s and distributes it in a [[Storage_Server_List_File]]. 

[[Message_Processor]]s advertise their availability, and price list to a [[Curated_Information_List]]. This is a [[Message_Processor_List]]. The [[Message_Processor_List]] collects announcements from any [[Message_Processor]]s and distributes it in a [[Message_Processor_List_File]]. 

[[Curated_Information_List]]s advertise their availability, and price list to a [[Curated_Information_List]]. This is a [[Curated_Information_List_List]]. The [[Curated_Information_List_List]] collects announcements from any [[Curated_Information_List]]s and distributes it in a [[Curated_Information_List_List_File]]. 

The list of [[Storage_Server]]s that a [[Message_Processor]] regularly checks for messages is its [[Storage_Server_Read_List]]. This list is distributed in a [[Storage_Server_Read_List_File]]. The list of [[Storage_Server]]s that a [[Message_Processor]] can upload to is its [[Storage_Server_Write_List]]. This list is distributed in a [[Storage_Server_Write_List_File]]. These files would be included in the [[Message_Processor_List_File]]. 

[[Secure_Communication_Client]]s and [[Message_Processor]]s as [[Encrypted_File_Downloader]]s [[Scan_Available_Data_Header_Block_Files]] available on a [[Storage_Server]].

[[Encrypted_File_Downloader]]s will download all available [[Data_Header_Block_File]]s and Store [[Data_Header_Block_File]]s.

The [[Encrypted_File_Downloader]] will keep track of the [[Data_Header_Block_File_Index]] that they have downloaded to to prevent downloading the same header multiple times from a [[Storage_Server]]. This is similar behavior to an email client identifying which email headers it has downloaded from the email server.

The [[Encrypted_File_Downloader]] will [[Attempt_Decryption_Of_Data_Header_Block_File]]. If this succeeds then the decrypted data may include instructions to Download [[Data_Body_Block_File]]s.

While the data [[Decrypt]]ed from a [[Data_Header_Block_File]] may indicate that a [[Data_Body_Block_File]] can be [[Decrypt]]ed, [[Attempt_Decryption_Of_Data_Body_Block_File]].

