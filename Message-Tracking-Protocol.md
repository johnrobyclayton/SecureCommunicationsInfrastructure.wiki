First a number of facts about the [[Secure Communication Infrastructure]] and a number of operations that can be performed within the [[Secure Communication Infrastructure]]. 

A Message that is being transmitted through the [[Secure Communication Infrastructure]] goes through a number of [[Message Processor]]s and [[Storage Server]]s winding its way to its destination.

At each [[Message Processor]] and [[Storage Server]] a payment for services can be required.

Some [[Curated Information List]]s are also needed to use the [[Secure Communication Infrastructure]] and payment is required to access this information.

A separate [[Digital Wallet]] can be created for each [[Message Processor]], [[Storage Server]] and [[Curated Information List]]s that is used while using the [[Secure Communication Infrastructure]].

The [[Message Sender]] can load value to the [[Digital Wallet]]s used to pay each [[Message Processor]], [[Storage Server]] and [[Curated Information List]]s for services rendered.

A [[Message Processor]], [[Storage Server]] or [[Curated Information Lists]] can extract value from a [[Digital Wallet]] that it receives to pay for services rendered if the [[Digital Wallet]] contains value.

A [[Message Sender]] can extract value from a [[Digital Wallet]] prior to a [[Message Processor]], [[Storage Server]] or [[Curated Information Lists]] extracting the value. 

The [[Message Processor]], [[Storage Server]] or [[Curated Information List]]s that discovers that a [[Digital Wallet]] it receives does not contain value to pay for the requested service may or may not perform the service.

A [[Message Processor]], [[Storage Server]] or [[Curated Information List]]s can perform the service asked before or after transferring value out of the [[Digital Wallet]] used to pay for the service.

The [[Message Sender]] can monitor the transaction applied to a [[Digital Wallet]] that they have used to contain the payment made to a [[Message Processor]], [[Storage Server]] or [[Curated Information List]]s.

**To implement the Message Tracking Protocol multiple processes need to be performed.**

A separate [[Digital Wallet]] needs to be created by the [[Message Sender]] for each [[Message Processor]] and [[Storage Server]] that is used in the path that a message is sent through.

The [[Message Sender]] needs to load value into each [[Digital Wallet]] to provide the payment required by the [[Message Processor]] or [[Storage Server]] it is prepared for.

If a [[Message Processor]] or [[Storage Server]] performs the service requested of it before transferring the value out of the [[Digital Wallet]] that contains the payment for the service, then the following [[Message Processor]] or [[Storage Server]] may transfer value out of the [[Digital Wallet]] containing its payment first.

The [[Digital Wallet]]s need to be kept under observation by the [[Message Sender]].

If the [[Message Sender]] observes a later [[Message Processor]] or [[Storage Server]] transfer value out of its payment [[Digital Wallet]] before a prior one they need to transfer the value out of the [[Digital Wallet]] containing the payment to the prior [[Message Processor]] and [[Storage Server]].

This compels [[Message Processor]]s and [[Storage Server]]s to transfer the value in the [[Digital Wallet]] into its own [[Digital Wallet]] before performing the service requested. If they do not then they may not receive payment for services rendered.

The [[Message Sender]] can then use the transfer of value out of the [[Digital Wallet]]s they have used to pay the [[Message Processor]] or [[Storage Server]] to track the progress of their message through the [[Secure Communication Infrastructure]].

The time between subsequent payments being processed indicates the speed performance of the connections between subsequent pairs of [[Storage Server]]s and [[Message Processor]]s.

