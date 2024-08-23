A [[Secure_Communication_Self_Addressed_Block_File]] along with a [[Storage_Server_Target_List]] is a mechanism by which one [[Secure_Communicator]] can invite other [[Secure_Communicator]] to send them a message that prevents any party from being able to determine the destination of the message.

This is similar to [[Securing_Interactions_With_A_Storage_Server]].

An example:

Using information from [[Message_Processor_List]]s and [[Storage_Server_List]]s:

Select a number of of [[Storage_Server]]s, e.g. 3.
Select a number of [[Message_Processor]]s, e.g. 2.

Sort them in a sequence such that each [[Message_Processor]] can write to a [[Storage_Server]] that is in the [[Storage_Server_Target_List]] for the next [[Message_Processor]] in the chain. 

* Create an [[Encryption_Key]]/[[Decryption_Key]] pair.
* Create a [[Data_Header_Block_File]] that has been encrypted with the [[Encryption_Key]] with instructions that say this message is for the [Secure Communicator]] creating the [[Secure_Communication_Self_Addressed_Block_File]].
* Create a [[Message_Processor_Instruction_File]] that tells the second [[Message_Processor]] to create a [[Storage_Server_Upload_Block_File]] for the last [[Storage_Server]] that contains the decrypted contents of the [[Data_Body_Block_File]] that accompanied the [[Data_Header_Block_File]] that contains the [[Message_Processor_Instruction_File]].
*[[Encrypt]] the [[Message_Processor_Instruction_File]] along with an [Encrypted Storage Server Payment Block File]] and a [[Message_Processor_Payment_Block_File]].
*Do the same thing again for the first [[Message_Processor]] along with instructions to [[Encrypt]] the original message with the [[Public_Encryption_Key]] of the second [[Message_Processor]].

There can be any number of hops in the above scenario with the first [[Message_Processor]] given instructions to [[Encrypt]] the original message with the [[Public_Encryption_Key]]s of the subsequent [[Message_Processor]]s in the chain.

This can be thought of the first [[Message_Processor]] being given instructions to embed a message in a series of envelopes, each being addressed to a different [[Message_Processor]] so that the original message ca not be tracked.

One could even embed instructions for a [[Message_Processor]] in the middle of such a chain to embed the message it gets in another series of envelopes. This would prevent any individual [[Message_Processor]] from comparing all of the [[Public_Encryption_Key]]s with known [[Public_Encryption_Key]]s of other [[Message_Processor]]s.  
 

 