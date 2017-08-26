Routing a message to be uploaded to a [[Storage Server]] through a [[Message Processor]]. 

Select a [[Message Processor]] that has a [[Storage Server Write List]] that includes the [[Storage Server]] that is in the destination [[Secure Communicator]]'s [[Storage Server Read List]] 

The [[Message Processor]] is treated as a destination [[Secure Communicator]]

The [[Encrypted Storage Server Upload File]] that is intended for the destination [[Secure Communicator]] is encapsulated in a message to a [[Message Processor]] with instructions to upload the [[Encrypted Storage Server Upload File]] to the appropriate [[Storage Server]].

This Encapsulating message to the [[Message Processor]] that is being used to route the message through is then placed into a [[Storage Server Upload Block File]] which is the [[Encrypt]]ed for a [[Storage Server]] that is in the [[Message Processor]]'s [[Storage Server Read List]].

This message could then also be routed through another [[Message Processor]]. 

A chain of [[Storage Server]] and [[Message Processor]]s can then be used to pass on a message.

This would make it extremely difficult for the link between sender and receiver of a message to be determined.

