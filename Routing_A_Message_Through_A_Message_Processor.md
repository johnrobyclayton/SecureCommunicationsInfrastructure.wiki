Routing a message to be uploaded to a [[Storage_Server]] through a [[Message_Processor]]. 

Select a [[Message_Processor]] that has a [[Storage_Server_Write_List]] that includes the [[Storage_Server]] that is in the destination [[Secure_Communicator]]'s [[Storage_Server_Read_List]] 

The [[Message_Processor]] is treated as a destination [[Secure_Communicator]]

The [[Encrypted_Storage_Server_Upload_File]] that is intended for the destination [[Secure_Communicator]] is encapsulated in a message to a [[Message_Processor]] with instructions to upload the [[Encrypted_Storage_Server_Upload_File]] to the appropriate [[Storage_Server]].

This Encapsulating message to the [[Message_Processor]] that is being used to route the message through is then placed into a [[Storage_Server_Upload_Block_File]] which is the [[Encrypt]]ed for a [[Storage_Server]] that is in the [[Message_Processor]]'s [[Storage_Server_Read_List]].

This message could then also be routed through another [[Message_Processor]]. 

A chain of [[Storage_Server]] and [[Message_Processor]]s can then be used to pass on a message.

This would make it extremely difficult for the link between sender and receiver of a message to be determined.

