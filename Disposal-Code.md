This is a code that is used to tell a [[Storage Server]] that a file can be deleted.

The code is a [[Signature Verification Key]]. This and the [[Signature Verification Method]] would also be included in the [[Disposal Instruction File]].

The [[Disposal Instruction File]] is included in the [[Encrypted Storage Server Upload File]]s that contain [[Data Header Block File]]s or [[Data Body Block File]]s and in [[Encrypted Storage Server Upload File]]s that contain payments to extend the time that files are served for.

The [[Disposal Instruction File]] can contain disposal instructions for multiple files.

A disposal request is a collection of [[Hash File]]s and a [[Signature File]]. These are contained in the [[Disposal Request File]] and the [[Encrypted Disposal Request File]] to authorize deletion of a file. 

A [[Disposal Request File]] or an [[Encrypted Disposal Request File]] may contain multiple disposal requests.

The [[Storage Server]] would index the files it serves using the [[Data Header Block File Index]]. The [[Storage Server]] would also index the files it serves by variety of hashes.

A [[Disposal Request File]] is included in a [[Encrypted Storage Server Upload File]].

An [[Encrypted Disposal Request File]] is a type of [[Encrypted Storage Server Upload File]].

Upon receipt of a disposal request a [[Storage Server]] will check the hashes in the disposal request with the hash indexes it maintains of its files. If the [[Storage Server]] identifies a file that matches the request it will verify the [[Signature File]] against the file so identified using the [[Signature Verification Key]] and the [[Signature Verification Method]]. If the verification succeeds then the file can be disposed of.


