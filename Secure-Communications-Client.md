A [[Secure Communicator]] needs a tool to utilize the [[Secure Communication Infrastructure]]. This tool is the [[Secure Communications Client]].

A [[Secure Communications Client]] would have to be able to do a number of things.

It must be a message composer with which to craft messages to be sent.
This might include the ability to attach files to the massages that are going to be sent

It must be a [[Digital Wallet]] manager. It must be able to handle multiple [[Digital Wallet]]s across multiple [[Digital Currency]]s. It must be able to create [[Digital Wallet]]s and to transfer funds to these to be used as [[Payment Wallet]]. The [[Payment Wallet]]s will be used to pay [[Storage Server]]s, [[Message Processor]]s and [[Curated Information List]]s.

It must be able to monitor blockchains of multiple [[Digital Currency]]s to keep track of payments that have been accepted and to automatically rescind payments for [[Payment Wallet]]s that are no longer needed to pay whomever they have been sent to.

It must be able to store [[Encryption Key]]s, [[Decryption Key]]s, [[Signature Generation Key]]s and [[Signature Verification Key]]s along with the [[Encryption Method]]s, [[Decryption Method]]s, [[Signature Generation Method]]s and [[Signature Generation Method]]s needed to use them.

It must be able to generate its own [[Encryption/Decryption Key Pair]]s and [[Create Signature Generation/Key Signature Validation Key Pair]]s  .

It must be able to [[Encrypt]], [[Decrypt]], [[Cryptographically Sign]] and [[Cryptographically Verify]] using available methods and keys.

It must be able to get information from [[Curated Information List]]s on available [[Storage Server]]s, [[Message Processor]]s, [[Curated Information List]]es, along with their products, pricing and policies needed to utilize the services provided.

Using these functions it must be able to:

* [[Create Data Body Block File]]s
* [[Create Data Header Block File]]s
* [[Create Decryption Key File]]s
* [[Create Encryption Key File]]s
* [[Create Digital Wallet]]
* [[Create Manifest]]
* [[Create Signature Generation Key File]]
* [[Create Signature Verification Key File]]
* [[Create Storage Server Payment Wallet]]
* [[Create Storage Server Upload Block File]]
* [[Create Encrypted Storage Server Payment Block File]]
* [[Create Encrypted Disposal Instruction File]]
* [[Create Disposal Instruction File]]
* [[Create Message Processor Instruction File]]
* [[Create Message Processor Payment Wallet]]
* [[Create Message Processor Payment Block File]]

[[Secure Communications Client]]s can come in a wide variety.

Some might be used only for real time voice communication, in which case it would only use a small subset of available [[Storage Server]]s and [[Message Processor]]s that provide high speed, medium bandwidth, low latency, short term services.

Some might be used for longterm data warehousing in which case high volume, low speed, low cost, high latency, long term services would be more appropriate.

They might be used on mobile phones with relatively low processing and data storage resources or they may be used on a high end server backed by a SAN array capable of significant processing and data storage loads. 

Some might be for special purposes such as [[Curated Information List Management And Communications Client]]s and [[Storage Server Management And Communications Client]]s.  