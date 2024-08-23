This file contains a [[Storage_Server_Payment_Wallet]], a number of [[Hash_File]]s and a [[Disposal_Code]] and a [[Signature_Verification_Method]].

The [[Storage_Server_Payment_Wallet]] pays for the storage and serving of a file that is already present on the [[Storage_Server]].

The [[Hash_File]]s are used to identify the file on the [[Storage_Server]].

The [[Disposal_Code]] is a [[Signature_Verification_Key]].

The [[Disposal_Code]] and the [[Signature_Verification_Method]] are used to verify the [[Disposal_Request]].

If the [[Disposal_Request]] is verified then the [[Storage_Server]] may dispose of the file identified my the [[Hash_File]]s before the payment received in the [[Storage_Server_Payment_Wallet]] expires.

