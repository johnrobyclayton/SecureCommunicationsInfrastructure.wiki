The [[Public Encryption Key]]s are supplied to [[Secure Communicator]]s to enable them to [[Encrypt]] [[Storage Server Upload Block File]]s so that they may be uploaded to [[Storage Server]]s. The [[Storage Server]] will the use its [[Private Decryption Key]]s to [[Decrypt]] the [[Storage Server Upload Block File]].

A [[Storage Server]] can provide different [[Public Encryption Key]]s to different market segments. This allows them to prioritize different markets. It can attempt decryption using the [[Private Decryption Key]] of high priority markets more regularly than the [[Private Decryption Key]] of lower priority markets. It also allows them to measure the size of different market segments with respect to their products.

The [[Public Decryption Key]]s are supplied to [[Secure Communicator]]s to enable them to [[Decrypt]] [[Data Header Block File]]s on the [[Storage Server]] that the [[Storage Server Maintainer]] has placed on the [[Storage Server]] themselves that they have [[Encrypt]]ed using their [[Private Encryption Key]].

A [[Storage Server]] can provide different [[Public Decryption Key]]s to different market segments so that the different market segments can be given different sets of information about a [[Storage Server]]'s services.

Addresses are provided to [[Secure Communicator]]s to enable them to upload data to and download data from the [[Storage Server]]. 

A [[Storage Server]] can provide different addresses to different market segments for load and value balancing can be performed.

