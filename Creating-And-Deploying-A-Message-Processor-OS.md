[[Creating And Deploying A Message Processor OS]]

* Download [[Message Processor OS Development Kit]] for a particular type of [[Message Processor Platform]]
* Integrate the [[Message Processor OS Development Kit]] with the [[Integrated Message Processor OS And Client Development Kit]].
* Download a [[Hosted Message Processor Platform Declaration Block File]] that is for the type of [[Message Processor Platform]] for which a [[Message Processor OS Development Kit]] has previously been integrated.
* Develop a [[Message Processor OS]] 
* Test the [[Message Processor OS]] using emulators supplied in the [[Message Processor OS Development Kit]].
* Create a [[Message Processor OS File]] that is ready for loading into a [[Message Processor Platform]]
* Create a [[Hosted Message Processor OS Signature File]] using the [[Signature Generation Key]] and the [[Signature Generation Method]] , specified in the [[Hosted Message Processor Platform Declaration Block File]] applied to the [[Message Processor OS File]].
* Combine the [[Message Processor OS File]] and the [[Hosted Message Processor OS Signature File]] into a [[Message Processor OS Candidate Block File]].
* Create a [[Random Data Block]] that is the same size as the [[Message Processor OS Candidate Block File]].
* The [[Random Data Block]] then becomes the first [[Decrypted Message Processor OS Component File]].
* Combine the [[Message Processor OS Candidate Block File]] and the [[Random Data Block]] using the XOR method to create the second [[Decrypted Message Processor OS Component File]]. 
* [[Encrypt]] both [[Decrypted Message Processor OS Component File]]s with the [[Hosted Message Processor Platform Encryption Key]] and the [[Encryption Method]] supplied in the [[Hosted Message Processor Platform Declaration Block File]] to create two [[Encrypted Message Processor OS Component File]].
* Send each [[Encrypted Message Processor OS Component File]] to different [[Curated Information List]]s that host such files. Each one should be sent separately and anonymously to prevent anyone else being able to associate the two files with each other or to the [[Message Processor OS Creator]].
 