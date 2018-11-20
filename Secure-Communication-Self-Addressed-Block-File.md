A [[Secure Communication Self Addressed Block File]] along with a [[Storage Server Target List]] is a mechanism by which one [[Secure Communicator]] can invite other [[Secure Communicator]] to send them a message that prevents any party from being able to determine the destination of the message.

This is similar to [[Securing Interactions With A Storage Server]].

An example:

Using information from [[Message Processor List]]s and [[Storage Server List]]s:

Select a number of of [[Storage Server]]s, e.g. 3.
Select a number of [[Message Processor]]s, e.g. 2.

Sort them in a sequence such that each [[Message Processor]] can write to a [[Storage Server]] that is in the [[Storage Server Target List]] for the next [[Message Processor]] in the chain. 

* Create an [[Encryption Key]]/[[Decryption Key]] pair.
* Create a [[Data Header Block File]] that has been encrypted with the [[Encryption Key]] with instructions that say this message is for the [Secure Communicator]] creating the [[Secure Communication Self Addressed Block File]].
* Create a [[Message Processor Instruction File]] that tells the second [[Message Processor]] to create a [[Storage Server Upload Block File]] for the last [[Storage Server]] that contains the decrypted contents of the [[Data Body Block File]] that accompanied the [[Data Header Block File]] that contains the [[Message Processor Instruction File]].
*[[Encrypt]] the [[Message Processor Instruction File]] along with an [Encrypted Storage Server Payment Block File]] and a [[Message Processor Payment Block File]].
*Do the same thing again for the first [[Message Processor]] along with instructions to [[Encrypt]] the original message with the [[Public Encryption Key]] of the second [[Message Processor]].

There can be any number of hops in the above scenario with the first [[Message Processor]] given instructions to [[Encrypt]] the original message with the [[Public Encryption Key]]s of the subsequent [[Message Processor]]s in the chain.

This can be thought of the first [[Message Processor]] being given instructions to embed a message in a series of envelopes, each being addressed to a different [[Message Processor]] so that the original message ca not be tracked.

One could even embed instructions for a [[Message Processor]] in the middle of such a chain to embed the message it gets in another series of envelopes. This would prevent any individual [[Message Processor]] from comparing all of the [[Public Encryption Key]]s with known [[Public Encryption Key]]s of other [[Message ]]s.  
 
Encrypt the [[Storage Server Upload Block File]] with the
 