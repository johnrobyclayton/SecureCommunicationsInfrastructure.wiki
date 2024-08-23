When a [[Message_Processor_OS]] is newly loaded into a  [[Message_Processor_Platform]] it has to pay the [[Message_Processor_OS_Carrier]].

The [[Message_Processor_OS_Image_Store]] that the [[Message_Processor_OS]] was loaded from would also contain a [[Message_Processor_OS_Carrier_Payment_Instruction_Block_File]] that would contain a [[Message_Processor_OS_Carrier_Payment_Instruction_File_By_Message_Processor_OS_Carrier]]. This would contain instructions on how the [[Message_Processor_OS_Carrier]] wants to be paid.

There are a few options on how a [[Message_Processor_OS_Carrier]] might want to be paid.

The  [[Message_Processor_OS_Carrier]] might want their payment placed in a [[Message_Processor_OS_Carrier_Payment_Wallet_By_Message_Processor_OS_Carrier]]. This is a [[Payment_Wallet]] that the [[Message_Processor_OS_Carrier]] would include in the [[Message_Processor_OS_Carrier_Payment_Instruction_Block_File]].

In this case the [[Message_Processor_OS]] could send the details of the wallet to the [[Message_Processor_OS_Creator]] and the [[Message_Processor_OS_Creator]] could transfer funds into the [[Payment_Wallet]]. Or the [[Message_Processor_OS]] may have been preloaded with enough currency of a necessary type and the facility to transfer funds into the [[Payment_Wallet]] itself.

In either case the [[Message_Processor_OS_Carrier]] would monitor the [[Payment_Wallet]] in the blockchain to observe receipt of the funds. They would then be able to transfer the funds to a [[Digital_Wallet]] that they have exclusive control of.

These methods would allow the [[Message_Processor_OS_Carrier]] to remain anonymous to the [[Message_Processor_OS_Creator]] and does not permit contact to be established between [[Message_Processor_OS_Carrier]] and [[Message_Processor_OS_Creator]].

This method does carry the risk of exposing the connection between the [[Message_Processor_OS]] and the [[Message_Processor_OS_Creator]] if the [[Message_Processor_OS]] has to make a communication to the [[Message_Processor_OS_Creator]] as soon as it is loaded. This can be ameliorated by the [[Message_Processor_OS]] being preloaded with the facilities to appropriately anonymize its communication with the [[Message_Processor_OS_Creator]].

Alternatively:

The  [[Message_Processor_OS_Carrier]] might want their payment sent in a [[Message_Processor_OS_Carrier_Payment_Wallet_By_Message_Processor_OS]] to a [[Secure_Communicator]] address that the [[Message_Processor_OS_Carrier]] can access. This is a [[Payment_Wallet]] that the [[Message_Processor_OS]] would create according to the instructions in the [[Message_Processor_OS_Carrier_Payment_Instruction_File_By_Message_Processor_OS_Carrier]]. If the [[Message_Processor_OS]] needs to include any instructions with the payment they are included in the [[Message_Processor_OS_Carrier_Payment_Instruction_File_By_Message_Processor_OS]].

Again the [[Message_Processor_OS]] could send a [[Message_Processor_OS_Carrier_Payment_Wallet_By_Message_Processor_OS]] to the [[Message_Processor_OS_Carrier]] or the [[Message_Processor_OS]] can send a message to the [[Message_Processor_OS_Creator]] asking them to send the [[Message_Processor_OS_Carrier_Payment_Instruction_File_By_Message_Processor_OS]] even though it is actually sent by the [[Message_Processor_OS_Creator]].

In either case the [[Payment_Wallet]] can be send using the anonymous strategies open to all [[Secure_Communicator]]s. This also allows the [[Message_Processor_OS_Creator]] the option of attempting to establish a communications link with the [[Message_Processor_OS_Carrier]].










