For each [[Data Header Block File]] or [[Data Body Block File]] stored on a [[Storage Server]] there may be a [[Disposal Code]]. 

This [[Disposal Code]] is created by the [[Secure Communicator]] that paid for the files to be stored and served on a [[Storage Server]].

This [[Disposal Code]] is a [[Signature Verification Key]]. 

There will also be a [[Signature Verification Method]] that is also included with the [[Disposal Code]].

At the time the [[Disposal Code]] is created a [[Signature Generation Key]] will also have been created.

There will also be a [[Signature Generation Method]] that co-responds with the [[Signature Verification Method]]

Using the [[Signature Generation Key]] and [[Signature Generation Key]] on the file that is to be disposed of a [[Signature File]] is generated.

Using a variety of [[Hash Generation Method]]s on the file that is to be disposed of a number of [[Hash File]]s are generated.

The [[Storage Server]] can identify the files it stores and serves by the [[Hash File]]s that can be generated from the using a variety of [[Hash Generation Method]]s.

The [[Signature File]] and the [[Hash File]]s that are identified by their [[Hash Generation Method]]s form a disposal record. A number of these records are a [[Disposal Request File]].
