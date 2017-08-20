[[Message Processor]]s produce [[Message Processor Instruction List File]]s that describe the instructions that the [[Message Processor]] can process.

In this case the [[Message Processor]] is acting as the source of a [[Curated Information List]] that provides a Message Processor Instruction List.

[[Message Processor]]s produce [[Message Processor Pricing Block File]]s that contain a [[Charges List File]]. This [[Charges List File]] contains the price charged by the [[Message Processor]] to follow each [[Message Processor Instruction]].

A [[Message Processor Instruction]] must comply with the rules and syntax described in the [[Message Processor Instruction List File]].

Some possible instructions might be:

Download one or more [[Data Body Block File]]s.

Post an [[Encrypt]]ed [[Data Header Block File]] to a [[Storage Server]].

Post an [[Encrypt]]ed [[Storage Server Payment Block File]] to a [[Storage Server]].

Post a [[Data Body Block File]] to a [[Storage Server]]

Post an [[Encrypted Disposal Instruction File]] to a [[Storage Server]].

[[Decrypt]] [[Data Body Block File]]s using the [[Message Processor]]'s [[Private Key]].

[[Decrypt]] [[Data Body Block File]]s using included [[Decryption Key]]s.

[[Decrypt]] [[Data Header Block File]]s using included [[Decryption Key]]s.

Use included [[Decryption Key]]s to process [[Data Header Block File]]s from identified [[Storage Server]]s.

[[Encrypt]] [[Data Header Block File]] with an included [[Encryption Key]].

[[Encrypt]] [[Data Body Block File]] with an included [[Encryption Key]].

