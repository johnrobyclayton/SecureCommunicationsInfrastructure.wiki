[[Message_Processor]]s produce [[Message_Processor_Instruction_List_File]]s that describe the instructions that the [[Message_Processor]] can process.

In this case the [[Message_Processor]] is acting as the source of a [[Curated_Information_List]] that provides a Message Processor Instruction List.

[[Message_Processor]]s produce [[Message_Processor_Pricing_Block_File]]s that contain a [[Charges_List_File]]. This [[Charges_List_File]] contains the price charged by the [[Message_Processor]] to follow each [[Message_Processor_Instruction]].

A [[Message_Processor_Instruction]] must comply with the rules and syntax described in the [[Message_Processor_Instruction_List_File]].

Some possible instructions might be:

Download one or more [[Data_Body_Block_File]]s.

Post an [[Encrypt]]ed [[Data_Header_Block_File]] to a [[Storage_Server]].

Post an [[Encrypt]]ed [[Storage_Server_Payment_Block_File]] to a [[Storage_Server]].

Post a [[Data_Body_Block_File]] to a [[Storage_Server]]

Post an [[Encrypted_Disposal_Instruction_File]] to a [[Storage_Server]].

[[Decrypt]] [[Data_Body_Block_File]]s using the [[Message_Processor]]'s [[Private_Key]].

[[Decrypt]] [[Data_Body_Block_File]]s using included [[Decryption_Key]]s.

[[Decrypt]] [[Data_Header_Block_File]]s using included [[Decryption_Key]]s.

Use included [[Decryption_Key]]s to process [[Data_Header_Block_File]]s from identified [[Storage_Server]]s.

[[Encrypt]] [[Data_Header_Block_File]] with an included [[Encryption_Key]].

[[Encrypt]] [[Data_Body_Block_File]] with an included [[Encryption_Key]].

