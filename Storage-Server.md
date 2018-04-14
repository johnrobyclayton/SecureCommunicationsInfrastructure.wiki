A [[Storage Server]] is one of the central components of the [[Secure Communication Infrastructure]].

A Storage Server]] is managed and maintained by a [[Storage Server Maintainer]].

A [[Storage Server]] acts as a dead drop for encrypted packets. [[Encrypt]]ed packets in the form of [[Data Header Block File]]s and [[Data Body Block File]]s are uploaded by [[Encrypted File Uploader]]s, stored on the [[Storage Server]]s and wait to be downloaded by [[Encrypted File Downloader]]s. 

[[Message Processor]]s and [[Secure Communicator]]s both act as [[Encrypted File Uploader]]s and [[Encrypted File Downloader]]s.

[[Encrypted File Downloader]]s that have the appropriate [[Decryption Key]]s can utilize the information in the [[Encrypt]]ed packets.. 

All [[Storage Server]]s receive data from [[Encrypted File Uploader]]s in the form of [[Encrypted Storage Server Upload File]]s. These files have been [[Encrypt]]ed with one of the [[Storage Server]]s [[Public Encryption Key]]s.

The [[Storage Server]]s then make available for download any [[Data Body Block File]]s or [[Data Header Block File]]s to [[Encrypted File Downloader]]s according to their [[Storage Server Policies]].

To upload data to a [[Storage Server]] in [[Storage Server Upload Block File]]s the [[Encrypted File Uploader]] must have a [[Storage Server Upload Account]] with the [[Storage Server Maintainer]]. 

To download data from a [[Storage Server]] the [[Encrypted File Downloader]] must have a [[Storage Server Download Account]] with the [[Storage Server Maintainer]]. 

A [[Storage Server]] needs to be able to process incoming files that have been encrypted using any of the [[Storage Server]]'s [[Public Encryption Key]]s.

A Single [[Storage Server]] will use multiple encryption keys across multiple encryption methods to achieve the following goals:

*Change encryption methods in response to new technologies or discovery of flaws in current technologies.

*Change keys to avoid over use of a single [[Encryption/Decryption Key Pair]].

*Extending the size of keys used to increase the strength of encryption.

*[[Storage Server Market Segmentation]].

*[[Storage Server Product Prioritization]].

Hence it will need to be able to process files using multiple encryption methods and keys.

A [[Storage Server]] receives a variety of [[Encrypted Storage Server Upload File]]s from [[Encrypted File Uploader]]s. Once received it attempts [[Decrypt]]ion of it using the available [[Decryption Key]]s. 

*If the [[Decrypt]]ed file is a valid [[Storage Server Upload Block File]] then the contained [[Data Header Block File]]s and [[Data Body Block File]]s will be stored awaiting download by [[Encrypted File Downloader]]s.

*An [[Encrypted Storage Server Payment Block File]], once [[Decrypt]]ed can pay for [[Storage Server Upload Account]] renewal, [[Storage Server Download Account]] renewal, [[Data Body Block File]] storage time extension. and [[Data Header Block File]] Storage time extension.

*An [[Encrypted Disposal Instruction File]]s, once [[Decrypt]]ed, contains instructions for the [[Storage Server]] to dispose of stored files before their paid for Storage time runs out.

The [[Storage Server]] disposes of [[Data Header Block File]]s when their paid for storage time expires, when [[Storage Server Policies]] require the disposal or when an [[Encrypted Disposal Instruction File]] is received containing an instruction to dispose of this file.

The [[Storage Server]] disposes of [[Data Body Block File]]s when their paid for storage time expires, when [[Storage Server Policies]] require the disposal or when an [[Encrypted Disposal Instruction File]] is received containing an instruction to dispose of this file.

