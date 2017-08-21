First a number of facts about the [[Briarpatch Secure Communication Infrastructure]] and a number of operations that can be performed within the [[Briarpatch Secure Communication Infrastructure]]. 

A Message that is being transmitted through the [[Briarpatch Secure Communication Infrastructure]] goes through a number of [[Message Processor]]s and [[Storage Server]]s winding its way to its destination.

At each [[Infrastructure Element]] a payment for services can be required.

A separate [[Digital Wallet]] can be created for each [[Infrastructure Element]] that is used in the path that a message is sent through.

The [[Message Sender]] can load value to the [[Digital Wallet]]s used to pay [[Infrastructure Element]]s for services rendered.

An [[Infrastructure Element]] can extract value from a [[Digital Wallet]] that it receives to pay for services rendered if the [[Digital Wallet]] contains value.

A [[Message Sender]] can extract value from a [[Digital Wallet]] prior to an [[Infrastructure Element]] extracting the value. 

The [[Infrastructure Element]] that discovers that a [[Digital Wallet]] it receives does not contain value to pay for the requested service may or may not perform the service.

An [[Infrastructure Element]] can perform the service asked before or after transferring value out of the [[Digital Wallet]] used to pay for the service.

The [[Message Sender]] can monitor the transaction applied to a [[Digital Wallet]] that they have used to contain the payment made to an [[Infrastructure Element]].

**To implement the Message Tracking Protocol multiple processes need to be performed.**

A separate [[Digital Wallet]] needs to be created by the [[Message Sender]] for each [[Infrastructure Element]] that is used in the path that a message is sent through.

The [[Message Sender]] needs to load value into each [[Digital Wallet]] to provide the payment required by the [[Infrastructure Element]] it is prepared for.

If an [[Infrastructure Element]] performs the service requested of it before transferring the value out of the [[Digital Wallet]] that contains the payment for the service, then the following [[Infrastructure Element]] may transfer value out of the [[Digital Wallet]] containing its payment first.

The [[Digital Wallet]]s need to be kept under observation by the [[Message Sender]].

If the [[Message Sender]] observes a later [[Infrastructure Element]] transfer value out of its payment [[Digital Wallet]] before a prior one they need to transfer the value out of the [[Digital Wallet]] containing the payment to the prior [[Infrastructure Element]].

This compels [[Infrastructure Element]]s to transfer the value in the [[Digital Wallet]] into its own [[Digital Wallet]] before performing the service requested. If they do not then they may not receive payment for services rendered.

The [[Message Sender]] can then use the transfer of value out of the [[Digital Wallet]]s they have used to pay the [[Infrastructure Element]]s to track the progress of their message through the [[Briarpatch Secure Communication Infrastructure]].

The time between subsequent payments being processed indicates the speed performance of the connections between subsequent pairs of [[Storage Server]]s and [[Message Processor]]s.

