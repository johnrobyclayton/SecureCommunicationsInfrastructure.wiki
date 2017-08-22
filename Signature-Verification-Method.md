The [[Signature Verification Method]] is made up of a [[Decryption Method]] and a {[Hash Generation Method]].

The [[Hash Generation Method]] is applied to the [[Signed File]] to generate a [[Hash File]] of the [[Signed File]].

The [[Decryption Method]] is applied to the [[Signature File]] using the [[Signature Verification Key]] to generate a [[Hash File]].

The two [[Hash File]]s are compared. If they are the same then the signature is verified. If they are different then the signature has failed verification.  