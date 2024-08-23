To become a new [[Storage_Server_Maintainer]] a few things need to be done.

* Get some physically secure space to store some [[Storage_Server]]s.
* Get some infrastructure in place such a Data Communications and Electricity Supply.
* [[Start_Out_As_A_New_Secure_Communicator]]
* Get a [[Storage_Server_Management_And_Communication_Client]]
* Generate several [[Encryption/Decryption_Key_Pair]]s
* Determine the [[Storage_Server_Product]]s to be offered.
* Set the [[Storage_Server_Policies]]
* Determine the value of each [[Storage_Server_Charge]] for each [[Storage_Server_Product]]
* Create a  [[Storage_Server_Pricing_Block_File]]
* Set procedures for establishing [[Storage_Server_Upload_Account]]s and [[Storage_Server_Download_Account]]s
* Put all of this information including the necessary  [[Encryption_Key]]s and [[Encryption_Method]]s in an [[Encryption_Key_File]] needed to create [[Storage_Server_Upload_Block_File]]s into a [[Storage_Server_List_File]]
* Send the [[Storage_Server_List_File]] to a [[Storage_Server_List]]
* Accept applications from [[Secure_Communicator]]s to get [[Storage_Server_Upload_Account]]s and [[Storage_Server_Download_Account]]s.
* Receive [[Storage_Server_Upload_Block_File]]s. 
* Attempt [[Decrypt]]ion of the received [[Storage_Server_Upload_Block_File]]s using the [[Decryption_Key]]s and [[Decryption_Method]]s that are the counterparts to the [[Encryption_Key]]s and [[Encryption_Method]] included in the [[Message_Processor_List_File]].
* Process applications for [[Storage_Server_Download_Account]] and [[Storage_Server_Upload_Account]].
* Make available for download by holders of [[Storage_Server_Download_Account]] any [[Data_Header_Block_File]]s and [[Data_Body_Block_File]]s that have been received.


