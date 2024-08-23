For each [[Data_Header_Block_File]] or [[Data_Body_Block_File]] stored on a [[Storage_Server]] there may be a [[Disposal_Code]]. 

This [[Disposal_Code]] is created by the [[Secure_Communicator]] that paid for the files to be stored and served on a [[Storage_Server]].

This [[Disposal_Code]] is a [[Signature_Verification_Key]]. 

There will also be a [[Signature_Verification_Method]] that is also included with the [[Disposal_Code]].

At the time the [[Disposal_Code]] is created a [[Signature_Generation_Key]] will also have been created.

There will also be a [[Signature_Generation_Method]] that co-responds with the [[Signature_Verification_Method]]

Using the [[Signature_Generation_Key]] and [[Signature_Generation_Key]] on the file that is to be disposed of a [[Signature_File]] is generated.

Using a variety of [[Hash_Generation_Method]]s on the file that is to be disposed of a number of [[Hash_File]]s are generated.

The [[Storage_Server]] can identify the files it stores and serves by the [[Hash_File]]s that can be generated from the using a variety of [[Hash_Generation_Method]]s.

The [[Signature_File]] and the [[Hash_File]]s that are identified by their [[Hash_Generation_Method]]s form a disposal record. A number of these records are a [[Disposal_Request_File]].
