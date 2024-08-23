There is only one thing that a [[Message_Processor]] can do if it detects that it is being tampered with.

That thing is to delete all data including [[Encryption_Key]]s, [[Decryption_Key]], [[Signature_Generation_Key]]s, [[Signature_Verification_Key]]s, [[Payment_Wallet]]s and any data that is currently being processed.

When potential attempts to tamper with the [[Message_Processor_Platform]] are detected through [[Message_Processor_Platform_Tamper_Perception]] the determination that the [[Message_Processor]] needs to delete itself needs to be a correct one. 

This must be balanced between protecting the operations of the [[Message_Processor]] and not shutting down the [[Message_Processor]] unnecessarily.
