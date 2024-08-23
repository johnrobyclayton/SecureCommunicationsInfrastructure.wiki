A [[Storage_Server_Maintainer]] will need to be able to keep track of many items of information about:

! [[Storage_Server_Upload_Account]]s

*[[Decryption_Key]]s that are the pair to the [[Encryption_Key]]s that the [[Storage_Server_Upload_Account]] will be using to [[Encrypt]] messages sent being uploaded to the [[Storage_Server]] This is required to recognize messages that the [[Storage_Server_Upload_Account]] has uploaded.
*The history of payments made for account renewal.
*The methods of payment that the [[Storage_Server_Upload_Account]] is allowed to use to perform account renewals.

! [[Storage_Server_Download_Account]]s

*The history of payments made for account renewal.
*The methods of payment that the [[Storage_Server_Download_Account]] is allowed to use to perform account renewals.

! [[Decryption_Key]] Database
This is used to store and manage the [[Decryption_Key]]s that a [[Storage_Server]] needs to implement [[Storage_Server_Product_Prioritization]] and [[Storage_Server_Market_Segmentation]] and to handle all the other [[Decryption_Key]]s that the [[Storage_Server]] will need.

! [[Payment_Wallet]] Database
This is used to store the many [[Payment_Wallet]]s that a [[Storage_Server]] send and receives that contain payments. These all need to be monitored and if any value appears in any of them the value needs to be claimed and the event noted.