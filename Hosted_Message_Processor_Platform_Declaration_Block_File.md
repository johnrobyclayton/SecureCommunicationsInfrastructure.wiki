Describes the [[Hosted_Message_Processor_Platform]], the [[Rental_Information_Block_File]] and the means for signing any [[Message_Processor_OS]] created for it and the means for [[Encrypt]]ing the XORed components to make [[Encrypted_Message_Processor_OS_Component_File]]s .

This is created by the [[Message_Processor_Platform_Host]] and is posted to a [[Curated_Information_List]].

This [[Curated_Information_List]] provides [[Hosted_Message_Processor_Platform_List]]s.

[[Message_Processor_OS_Creator]] use the [[Hosted_Message_Processor_Platform_List]]s so that they know what [[Hosted_Message_Processor_Platform]]s they can create [[Message_Processor_OS]]es for.

It contains a [[Message_Processor_Platform_Specification_File]] so the [[Message_Processor_OS_Creator]] knows what type of platform they are programming for.

It contains a [[Rental_Information_Block_File]] so the [[Message_Processor_OS_Creator]] knows how much rent needs to be paid to keep their [[Message_Processor_OS]] running on the [[Hosted_Message_Processor_Platform]] 

It contains a [[Signature_Generation_Key_File]] and a [[Signature_Generation_Method]] so that the [[Message_Processor_OS_Creator]] can [[Cryptographically_Sign]] so that the [[Hosted_Message_Processor_Platform]] can verify that the [[Message_Processor_OS]] has been created in response to a request from the [[Message_Processor_Platform_Host]]. 

Contains a [[Hosted_Message_Processor_Platform_Encryption_Key]] and an [[Encryption_Method]] so the XORed components can only be read and combined by the [[Hosted_Message_Processor_Platform]].