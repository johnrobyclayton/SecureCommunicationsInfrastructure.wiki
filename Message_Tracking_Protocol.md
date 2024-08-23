First a number of facts about the [[Secure_Communication_Infrastructure]] and a number of operations that can be performed within the [[Secure_Communication_Infrastructure]]. 

A Message that is being transmitted through the [[Secure_Communication_Infrastructure]] goes through a number of [[Message_Processor]]s and [[Storage_Server]]s winding its way to its destination.

At each [[Message_Processor]] and [[Storage_Server]] a payment for services can be required.

Some [[Curated_Information_List]]s are also needed to use the [[Secure_Communication_Infrastructure]] and payment is required to access this information.

A separate [[Digital_Wallet]] can be created for each [[Message_Processor]], [[Storage_Server]] and [[Curated_Information_List]]s that is used while using the [[Secure_Communication_Infrastructure]].

The [[Message_Sender]] can load value to the [[Digital_Wallet]]s used to pay each [[Message_Processor]], [[Storage_Server]] and [[Curated_Information_List]]s for services rendered.

A [[Message_Processor]], [[Storage_Server]] or [[Curated_Information_List]] can extract value from a [[Digital_Wallet]] that it receives to pay for services rendered if the [[Digital_Wallet]] contains value.

A [[Message_Sender]] can extract value from a [[Digital_Wallet]] prior to a [[Message_Processor]], [[Storage_Server]] or [[Curated_Information_List]] extracting the value. 

The [[Message_Processor]], [[Storage_Server]] or [[Curated_Information_List]]s that discovers that a [[Digital_Wallet]] it receives does not contain value to pay for the requested service may or may not perform the service.

A [[Message_Processor]], [[Storage_Server]] or [[Curated_Information_List]]s can perform the service asked before or after transferring value out of the [[Digital_Wallet]] used to pay for the service.

The [[Message_Sender]] can monitor the transaction applied to a [[Digital_Wallet]] that they have used to contain the payment made to a [[Message_Processor]], [[Storage_Server]] or [[Curated_Information_List]]s.

**To implement the Message Tracking Protocol multiple processes need to be performed.**

A separate [[Digital_Wallet]] needs to be created by the [[Message_Sender]] for each [[Message_Processor]] and [[Storage_Server]] that is used in the path that a message is sent through.

The [[Message_Sender]] needs to load value into each [[Digital_Wallet]] to provide the payment required by the [[Message_Processor]] or [[Storage_Server]] it is prepared for.

If a [[Message_Processor]] or [[Storage_Server]] performs the service requested of it before transferring the value out of the [[Digital_Wallet]] that contains the payment for the service, then the following [[Message_Processor]] or [[Storage_Server]] may transfer value out of the [[Digital_Wallet]] containing its payment first.

The [[Digital_Wallet]]s need to be kept under observation by the [[Message_Sender]].

If the [[Message_Sender]] observes a later [[Message_Processor]] or [[Storage_Server]] transfer value out of its payment [[Digital_Wallet]] before a prior one they need to transfer the value out of the [[Digital_Wallet]] containing the payment to the prior [[Message_Processor]] and [[Storage_Server]].

This compels [[Message_Processor]]s and [[Storage_Server]]s to transfer the value in the [[Digital_Wallet]] into its own [[Digital_Wallet]] before performing the service requested. If they do not then they may not receive payment for services rendered.

The [[Message_Sender]] can then use the transfer of value out of the [[Digital_Wallet]]s they have used to pay the [[Message_Processor]] or [[Storage_Server]] to track the progress of their message through the [[Secure_Communication_Infrastructure]].

The time between subsequent payments being processed indicates the speed performance of the connections between subsequent pairs of [[Storage_Server]]s and [[Message_Processor]]s.

