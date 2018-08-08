This is a [[Digital Wallet]] that is used to transfer value from the sender to the receiver without the sender needing to know the payment address of the receiver.

* The sender creates a [[Digital Wallet]].
* The sender creates a payment address from the [[Digital Wallet]].
* The sender creates a payment from their [[Digital Wallet]] to the payment address that was just created.

The [[Payment Wallet]] now contains Value.

* The sender may [[Encrypt]] the [[Payment Wallet]] with the receiver's [[Public Encryption Key]]
* The  sender sends the [[Payment Wallet]] to the receiver.
* The receiver [[Decrypt]]s the [[Payment Wallet]] using their [[Private Decryption Key]] if necessary.
* The receiver creates a payment from the [[Payment Wallet]] to an address of a [[Digital Wallet]] that the receiver needs the payment to go to.  

The Sender must then monitor the block chain of the digital currency being used to detect any transactions to and from the [[Payment Wallet]]. A transaction that moves value out of the [[Payment Wallet]] would indicate that payment has been accepted by the receiver of the [[Payment Wallet]].

The Sender must continue to monitor the bock chain of the digital currency being used as the receiver may move value back into the [[Payment Wallet]].

The receiver may just be doing something silly in which case the value should be taken from them immediately to discourage further sillyness. 

The receiver may be returning value if they cannot complete the job that was paid for in which case the value should be taken from them immediately.

A [[Message Processor]] might not be able to complete instructions sent to it due to changes in its operating environment not recorded in the [[Message Processor Instruction List File]]. In this case they may choose to return value into the [[Payment Wallet]]. This would also indicate to the sender that the job that was paid for using this [[Payment Wallet]] could not be completed. 

A [[Storage Server]] might get a disposal code for a file that has been paid to be stored for more time. The [[Storage Server Maintainer]] may choose to return the prorata of the funds by moving the remaining value back into the [[Payment Wallet]].

In all of these cases the sender should move the value out of the [[Payment Wallet]] back into a [[Digital Wallet]] that they control.

An even safer method of using [[Payment Wallet]]s is to use [[Payment Wallet Chaining]]. 
