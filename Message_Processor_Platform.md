# Message_Processor_Platform

Accept [[Hosted_Message_Processor_Platform_Signature_Verification_Key_File]] from the [[Message_Processor_Platform_Host]].

Accept [[Hosted_Message_Processor_Platform_Decryption_Key_File]] from the [[Message_Processor_Platform_Host]].

Accept [[Rental_Information_Block_File]] from the [[Message_Processor_Platform_Host]].

Accept [[Encrypted_Message_Processor_OS_Component_File]]s from [[Message_Processor_OS_Image_Store]]s supplied by the [[Message_Processor_OS_Carrier]].

Decrypt [[Encrypted_Message_Processor_OS_Component_File]]s using [[Hosted_Message_Processor_Platform_Decryption_Key]].

XOR pairs of potential [[Decrypted_Message_Processor_OS_Component_File]]s to produce [[Message_Processor_OS_Candidate_Block_File]].

Check potential [[Message_Processor_OS_Candidate_Block_File]] for presence of valid [[Message_Processor_OS_File]] and valid [[Hosted_Message_Processor_OS_Signature_File]].

Load valid [[Message_Processor_OS_File]] as a [[Message_Processor_OS]].
