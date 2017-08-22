A [[Storage Server Maintainer]] will need to be able to keep track of many items of information about:

! [[Storage Server Upload Account]]s

*[[Decryption Key]]s that are the pair to the [[Encryption Key]]s that the [[Storage Server Upload Account]] will be using to [[Encrypt]] messages sent being uploaded to the [[Storage Server]] This is required to recognize messages that the [[Storage Server Upload Account]] has uploaded.
*The history of payments made for account renewal.
*The methods of payment that the [[Storage Server Upload Account]] is allowed to use to perform account renewals.

! [[Storage Server Download Account]]s

*The history of payments made for account renewal.
*The methods of payment that the [[Storage Server Download Account]] is allowed to use to perform account renewals.

! [[Decryption Key]] Database
This is used to store and manage the [[Decryption Key]]s that a [[Storage Server]] needs to implement [[Storage Server Product Prioritization]] and [[Storage Server Market Segmentation]] and to handle all the other [[Decryption Key]]s that the [[Storage Server]] will need.

! [[Payment Wallet]] Database
This is used to store the many [[Payment Wallet]]s that a [[Storage Server]] send and receives that contain payments. These all need to be monitored and if any value appears in any of them the value needs to be claimed and the event noted.