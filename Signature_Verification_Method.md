The [[Signature_Verification_Method]] is made up of a [[Decryption_Method]] and a {[Hash Generation Method]].

The [[Hash_Generation_Method]] is applied to the [[Signed_File]] to generate a [[Hash_File]] of the [[Signed_File]].

The [[Decryption_Method]] is applied to the [[Signature_File]] using the [[Signature_Verification_Key]] to generate a [[Hash_File]].

The two [[Hash_File]]s are compared. If they are the same then the signature is verified. If they are different then the signature has failed verification.  