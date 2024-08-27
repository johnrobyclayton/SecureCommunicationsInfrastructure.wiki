# Anonymous_Secure_Communicator

A [[Anonymous_Secure_Communicator]] utilises the [[Anonymizing_Processes_Of_The_Secure_Communication_Infrastructure]] to communicate annonymously.

Here are some strategies a [[Secure_Communicator]] can use to ensure that they stay anonymous.

For a [[Secure_Communicator]] to receive a message:

1. A  [[Storage_Server]] in the [[Secure_Communicator]]'s [[Storage_Server_Read_List]]
2. Must contain a [[Data_Header_Block_File]] or a [[Data_Body_Block_File]]
3. That has been [[Encrypt]]ed using an [[Encryption_Key]] and an [[Encryption_Method]] 
4. That matches a [[Decryption_Key]] and [[Decryption_Method]] 
5. That the [[Secure_Communicator]] is using.
6. The [[Secure_Communicator]] would download all[[Data_Header_Block_File]]s.
7. The [[Secure_Communicator]] would then download any [[Data_Body_Block_File]]s that are associated with any [[Data_Header_Block_File]] they were able to [[Decrypt]].

The [[Secure_Communicator]] can download a random selection of [[Data_Body_Block_File]]s to obfuscate which files are intended for them and which are not or even if any files were for them.

For a [[Secure_Communicator]] to send a message:

1. They must have the  [[Encryption_Key]] and 
2. The [[Encryption_Method]] that another [[Secure_Communicator]] has made available, along with 
3. The other [[Secure_Communicator]]s [[Storage_Server_Read_List]].
4. They might have a message to send. 
5. They must [[Encrypt]] the message using the [[Encryption_Key]] and [[Encryption_Method]].
6. They must then create the contents of a [[Data_Header_Block_File]] that advises the destination [[Secure_Communicator]] of the presence of a [[Data_Body_Block_File]] that has been similarly [[Encrypt]]ed, Or provide extra [[Decrypt]]ion information that can be used to [[Decrypt]] any indicated [[Data_Body_Block_File]]s.
7. If the message is small enough, it can be included in the contents of the [[Data_Header_Block_File]] obviating the need of a separate [[Data_Body_Block_File]]
8. The contents of the [[Data_Header_Block_File]] are then [[Encrypt]]ed using the [[Encryption_Key]] and the [[Encryption_Method]]
9. Get the  [[Encryption_Key]] and [[Encryption_Method]], and other information available in a [[Storage_Server_List_File]]  of a [[Storage_Server]] on the destination [[Secure_Communicator]]'s [[Storage_Server_Read_List]] from a [[Storage_Server_List]] in a [[Storage_Server_List_File]].
10. The [[Data_Header_Block_File]], any [[Data_Body_Block_File]]s, [[Storage_Server_Payment_Wallet]], and possibly a [[Disposal_Instruction_File]] would be combined into a [[Block_File]] with a [[Manifest]].
11. The [[Block_File]] would be [[Encrypt]]ed with the [[Encryption_Key]] and [[Encryption_Method]] of the [[Storage_Server]] on the destination [[Secure_Communicator]]'s [[Storage_Server_Read_List]] to produce an [[Encrypted_Storage_Server_Upload_File]].
12. This  [[Encrypted_Storage_Server_Upload_File]] would then be uploaded to the [[Storage_Server]] that was selected.

The information that a [[Storage_Server]] can log concerning the origin of an [[Encrypted_Storage_Server_Upload_File]] includes:

* [[Origin_Network_Address]]
* [[Storage_Server_Point_of_Presence]]
* [[Storage_Server_Upload_Account]]
* [[Payment_Wallet]] used to pay for the storage and serving of the message.
* [[Decryption_Key]] and [[Decryption_Method]] that successfully [[Decrypt]]ed the [[Encrypted_Storage_Server_Upload_File]]. 

This tells the [[Storage_Server_Maintainer]] the [[Encryption_Key]] and [[Encryption_Method]] that was used to [[Encrypt]] the [[Encrypted_Storage_Server_Upload_File]]. This can tell the [[Storage_Server_Maintainer]] which [[Storage_Server_Product]] is being used and which segment of the [[Storage_Server_Market_Segmentation]] is using it. 

The information that a [[Storage_Server]] can log concerning the destination of an [[Encrypted_Storage_Server_Upload_File]] includes, for each download of a [[Data_Header_Block_File]] or [[Data_Body_Block_File]]:

* [[Destination_Network_Address]]
* [[Storage_Server_Point_Of_Presence]]
* [[Storage_Server_Download_Account]]

This introduces a number of vulnerabilities that need to be addressed through [[Securing_Interactions_With_A_Storage_Server]].

For a  [[Secure_Communicator]] to invite contact from other [[Secure_Communicator]]s:

1. Identify a collection of [[Storage_Server]]s that they will check regularly for messages.
2. Place this collection in a [[Storage_Server_Read_List]]
3. Select an  [[Encryption_Method]] and counterpart [[Decryption_Method]]
4. Generate a [[Encryption/Decryption_Key_Pair]].
5. Store the [[Decryption_Key]] and [[Decryption_Method]] in the [[Secure_Communication_Client]]
6. Publish the [[Encryption_Key]], [[Encryption_Method]] and [[Storage_Server_Read_List]] on a [[Curated_Information_List]] that provides contact information of [[Secure_Communicator]]s with a particular interest.
7. An alternative is to include an interest and publish the contact details on a [[Curated_Information_List]] that provides contact details of [[Secure_Communicator]]s that have been organized by interest.

These contact details should only be used for introductions. Subsequent communications should use contact details that change after each message with updated contact details contained in each message.

An even more secure practice would be to send the equivalent of stamped self addressed envelopes.

These would be nested [[Data_Header_Block_File]]s along with a sequence of [[Encryption_Key]]s and [[Encryption_Method]]s to be applied to any message to be sent as a [[Data_Body_Block_File]] along with an initial [[Storage_Server_Write_List]]. The [[Data_Header_Block_File]] would be able to be [[Decrypt]]ed by a particular [[Message_Processor]]. It would contain the information needed to [[Decrypt]] the [[Data_Body_Block_File]] and instruction on how to pass it onto the next [[Message_Processor]] in the chain. For added security the  [[Encryption_Key]]s and [[Encryption_Method]]s used to encrypt the message would be selected by the [[Secure_Communicator]] receiving the message. This would prevent the identification of the [[Message_Processor]]s being used by comparing the  [[Encryption_Key]]s and [[Encryption_Method]]s with those advertised by [[Message_Processor]]s.

Using these basic processes an arbitrarily complicated and obfuscated communications pathway can be generated for each communication exchange, thus making identifying [[Secure_Communicator]]s for all practical intents and purposes, impossible.

There are even more complicated possibilities, one of these used by [[Message_Processor_OS_Creator]] sending [[Message_Processor_OS]]es to [[Hosted_Message_Processor_Platform]]s,,which requires the most stringent security and anonymity is to send a message in two parts by using the XOR method along different paths.


