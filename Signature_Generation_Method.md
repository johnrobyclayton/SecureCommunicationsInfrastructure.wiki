The [[Signature_Generation_Method]] is made up of a [[Encryption_Method]] and a [[Hash_Generation_Method]].

The [[Hash_Generation_Method]] is applied to the [[Signed_File]] to generate a [[Hash_File]] of the [[Signed_File]].

The [[Encryption_Method]] is applied to the [[Hash_File]] using the [[Signature_Generation_Key]] to generate a [[Signature_File]].

The [[Signature_File]] is then sent with the [[Signed_File]] as proof that they are the sender is the source of the file.