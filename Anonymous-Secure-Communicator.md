Here are some strategies a [[Secure Communicator]] can use to ensure that they stay anonymous.

For a [[Secure Communicator]] to receive a message:

1. A  [[Storage Server]] in the [[Secure Communicator]]'s [[Storage Server Read List]]
2. Must contain a [[Data Header Block File]] or a [[Data Body Block File]]
3. That has been [[Encrypt]]ed using an [[Encryption Key]] and an [[Encryption Method]] 
4. That matches a [[Decryption Key]] and [[Decryption Method]] 
5. That the [[Secure Communicator]] is using.
6. The [[Secure Communicator]] would download all[[Data Header Block File]]s.
7. The [[Secure Communicator]] would then download any [[Data Body Block File]]s that are associated with any [[Data Header Block File]] they were able to [[Decrypt]].

The [[Secure Communicator]] can download a random selection of [[Data Body Block File]]s to obfuscate which files are intended for them and which are not or even if any files were for them.


For a [[Secure Communicator]] to send a message:

1. They must have the  [[Encryption Key]] and 
2. The [[Encryption Method]] that another [[Secure Communicator]] has made available, along with 
3. The other [[Secure Communicator]]s [[Storage Server Read List]].
4. They might have a message to send. 
5. They must [[Encrypt]] the message using the [[Encryption Key]] and [[Encryption Method]].
6. They must then create the contents of a [[Data Header Block File]] that advises the destination [[Secure Communicator]] of the presence of a [[Data Body Block File]] that has been similarly [[Encrypt]]ed, Or provide extra [[Decrypt]]ion information that can be used to [[Decrypt]] any indicated [[Data Body Block File]]s.
7. If the message is small enough, it can be included in the contents of the [[Data Header Block File]] obviating the need of a separate [[Data Body Block File]]
8. The contents of the [[Data Header Block File]] are then [[Encrypt]]ed using the [[Encryption Key]] and the [[Encryption Method]]
9. Get the  [[Encryption Key]] and [[Encryption Method]], and other information available in a [[Storage Server List File]]  of a [[Storage Server]] on the destination [[Secure Communicator]]'s [[Storage Server Read List]] from a [[Storage Server List]] in a [[Storage Server List File]].
10. The [[Data Header Block File]], any [[Data Body Block File]]s, [[Storage Server Payment Wallet]], and possibly a [[Disposal Instruction File]] would be combined into a [[Block File]] with a [[Manifest]].
11. The [[Block File]] would be [[Encrypt]]ed with the [[Encryption Key]] and [[Encryption Method]] of the [[Storage Server]] on the destination [[Secure Communicator]]'s [[Storage Server Read List]] to produce an [[Encrypted Storage Server Upload File]].
12. This  [[Encrypted Storage Server Upload File]] would then be uploaded to the [[Storage Server]] that was selected.

The information that a [[Storage Server]] can log concerning the origin of an [[Encrypted Storage Server Upload File]] includes:

* [[Origin Network Address]]
* [[Storage Server Point of Presence]]
* [[Storage Server Upload Account]]
* [[Payment Wallet]] used to pay for the storage and serving of the message.
* [[Decryption Key]] and [[Decryption Method]] that successfully [[Decrypt]]ed the [[Encrypted Storage Server Upload File]]. This tells the [[Storage Server Administrator]] the [[Encryption Key]] and [[Encryption Method]] that was used to [[Encrypt]] the [[Encrypted Storage Server Upload File]]. This can tell the [[Storage Server Administrator]] which [[Storage Server Product]] is being used and which segment of the [[Storage Server Market Segmentation]] is using it. 

The information that a [[Storage Server]] can log concerning the destination of an [[Encrypted Storage Server Upload File]] includes, for each download of a [[Data Header Block File]] or [[Data Body Block File]]:
* [[Destination Network Address]]
* [[Storage Server Point Of Presence]]
* [[Storage Server Download Account]]

This introduces a number of vulnerabilities that need to be addressed through [[Securing Interactions With A Storage Server]].

For a  [[Secure Communicator]] to invite contact from other [[Secure Communicator]]s:

1. Identify a collection of [[Storage Server]]s that they will check regularly for messages.
2. Place this collection in a [[Storage Server Read List]]
3. Select an  [[Encryption Method]] and counterpart [[Decryption Method]]
4. Generate a [[Encryption/Decryption Key Pair]].
5. Store the [[Decryption Key]] and [[Decryption Method]] in the [[Secure Communications Client]]
6. Publish the [[Encryption Key]], [[Encryption Method]] and [[Storage Server Read List]] on a [[Curated Information List]] that provides contact information of [[Secure Communicator]]s with a particular interest.
7. An alternative is to include an interest and publish the contact details on a [[Curated Information List]] that provides contact details of [[Secure Communicator]]s that have been organized by interest.

These contact details should only be used for introductions. Subsequent communications should use contact details that change after each message with updated contact details contained in each message.

An even more secure practice would be to send the equivalent of stamped self addressed envelopes.

These would be nested [[Data Header Block File]]s along with a sequence of [[Encryption Key]]s and [[Encryption Method]]s to be applied to any message to be sent as a [[Data Body Block File]] along with an initial [[Storage Server Write List]]. The [[Data Header Block File]] would be able to be [[Decrypt]]ed by a particular [[Message Processor]]. It would contain the information needed to [[Decrypt]] the [[Data Body Block File]] and instruction on how to pass it onto the next [[Message Processor]] in the chain. For added security the  [[Encryption Key]]s and [[Encryption Method]]s used to encrypt the message would be selected by the [[Secure Communicator]] receiving the message. This would prevent the identification of the [[Message Processor]]s being used by comparing the  [[Encryption Key]]s and [[Encryption Method]]s with those advertised by [[Message Processor]]s.

Using these basic processes an arbitrarily complicated and obfuscated communications pathway can be generated for each communication exchange, thus making identifying [[Secure Communicator]]s for all practical intents and purposes, impossible.

There are even more complicated possibilities, one of these used by [[Message Processor OS Creator]] sending [[Message Processor OS]]es to [[Hosted Message Processor Platform]]s,,which requires the most stringent security and anonymity is to send a message in two parts by using the XOR method along different paths.


