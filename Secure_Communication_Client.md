# Editing Secure_Communication_Client
A [[Secure_Communicator]] needs a tool to utilize the [[Secure_Communication_Infrastructure]]. This tool is the [[Secure_Communication_Client]].

A [[Secure_Communication_Client]] would have to be able to do a number of things.

It must be a message composer with which to craft messages to be sent.

This might include the ability to attach files to the massages that are going to be sent

It must be a [[Digital_Wallet]] manager. It must be able to handle multiple [[Digital_Wallet]]s across multiple [[Digital_Currency]]s. It must be able to create [[Digital_Wallet]]s and to transfer funds to these to be used as [[Payment_Wallet]]s. The [[Payment_Wallet]]s will be used to pay [[Storage_Server]]s, [[Message_Processor]]s and [[Curated_Information_List]]s.

It must be able to monitor blockchains of multiple [[Digital_Currency]]s to keep track of payments that have been accepted and to automatically rescind payments for [[Payment_Wallet]]s that are no longer needed to pay whomever they have been sent to.

It must be able to store [[Encryption_Key]]s, [[Decryption_Key]]s, [[Signature_Generation_Key]]s and [[Signature_Verification_Key]]s along with the [[Encryption_Method]]s, [[Decryption_Method]]s, [[Signature_Generation_Method]]s and [[Signature_Verification_Method]]s needed to use them.

It must be able to generate its own [[Encryption/Decryption_Key_Pair]]s and [[Create_Signature_Generation/Key_Signature_Validation_Key_Pair]]s  .

It must be able to [[Encrypt]], [[Decrypt]], [[Cryptographically_Sign]] and [[Cryptographically_Verify]] using available methods and keys.

It must be able to get information from [[Curated_Information_List]]s on available [[Storage_Server]]s, [[Message_Processor]]s, [[Curated_Information_List]]es, along with their products, pricing and policies needed to utilize the services provided.

Using these functions it must be able to:

* [[Create_Data_Body_Block_File]]s
* [[Create_Data_Header_Block_File]]s
* [[Create_Decryption_Key_File]]s
* [[Create_Encryption_Key_File]]s
* [[Create_Digital_Wallet]]
* [[Create_Manifest]]
* [[Create_Signature_Generation_Key_File]]
* [[Create_Signature_Verification_Key_File]]
* [[Create_Storage_Server_Payment_Wallet]]
* [[Create_Storage_Server_Upload_Block_File]]
* [[Create_Encrypted_Storage_Server_Payment_Block_File]]
* [[Create_Encrypted_Disposal_Instruction_File]]
* [[Create_Disposal_Instruction_File]]
* [[Create_Message_Processor_Instruction_File]]
* [[Create_Message_Processor_Payment_Wallet]]
* [[Create_Message_Processor_Payment_Block_File]]

[[Secure_Communication_Client]]s can come in a wide variety.

Some might be used only for real time voice communication, in which case it would only use a small subset of available [[Storage_Server]]s and [[Message_Processor]]s that provide high speed, medium bandwidth, low latency, short term services.

Some might be used for longterm data warehousing in which case high volume, low speed, low cost, high latency, long term services would be more appropriate.

They might be used on mobile phones with relatively low processing and data storage resources or they may be used on a high end server backed by a SAN array capable of significant processing and data storage loads. 

Some might be for special purposes such as [[Curated_Information_List_Management_And_Communication_Client]]s and [[Storage_Server_Management_And_Communication_Client]]s.  