[[Creating_And_Deploying_A_Message_Processor_OS]]

* Download [[Message_Processor_OS_Development_Kit]] for a particular type of [[Message_Processor_Platform]]
* Integrate the [[Message_Processor_OS_Development_Kit]] with the [[Integrated_Message_Processor_OS_And_Client_Development_Kit]].
* Download a [[Hosted_Message_Processor_Platform_Declaration_Block_File]] that is for the type of [[Message_Processor_Platform]] for which a [[Message_Processor_OS_Development_Kit]] has previously been integrated.
* Develop a [[Message_Processor_OS]] 
* Test the [[Message_Processor_OS]] using emulators supplied in the [[Message_Processor_OS_Development_Kit]].
* Create a [[Message_Processor_OS_File]] that is ready for loading into a [[Message_Processor_Platform]]
* Create a [[Hosted_Message_Processor_OS_Signature_File]] using the [[Signature_Generation_Key]] and the [[Signature_Generation_Method]] , specified in the [[Hosted_Message_Processor_Platform_Declaration_Block_File]] applied to the [[Message_Processor_OS_File]].
* Combine the [[Message_Processor_OS_File]] and the [[Hosted_Message_Processor_OS_Signature_File]] into a [[Message_Processor_OS_Candidate_Block_File]].
* Create a [[Random_Data_Block]] that is the same size as the [[Message_Processor_OS_Candidate_Block_File]].
* The [[Random_Data_Block]] then becomes the first [[Decrypted_Message_Processor_OS_Component_File]].
* Combine the [[Message_Processor_OS_Candidate_Block_File]] and the [[Random_Data_Block]] using the XOR method to create the second [[Decrypted_Message_Processor_OS_Component_File]]. 
* [[Encrypt]] both [[Decrypted_Message_Processor_OS_Component_File]]s with the [[Hosted_Message_Processor_Platform_Encryption_Key]] and the [[Encryption_Method]] supplied in the [[Hosted_Message_Processor_Platform_Declaration_Block_File]] to create two [[Encrypted_Message_Processor_OS_Component_File]].
* Send each [[Encrypted_Message_Processor_OS_Component_File]] to different [[Curated_Information_List]]s that host such files. Each one should be sent separately and anonymously to prevent anyone else being able to associate the two files with each other or to the [[Message_Processor_OS_Creator]].
 