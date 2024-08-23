In most cases a [[Message_Processor]] or [[Secure_Communicator]] will only write to a limited set of [[Storage_Server]]s.

This is due to a number of factors.

There is an economic limit to the number of [[Storage_Server]]s that a [[Message_Processor]] or [[Secure_Communicator]] can afford to maintain [[Storage_Server_Upload_Account]]s with.

There will be new [[Storage_Server]]s coming into existence as potential [[Storage_Server_Maintainer]]s see that there is opportunity for profit in creating new [[Storage_Server]]s. 

Some [[Storage_Server]]s will cease operations. The reasons could be legal, economical, or personal.

Different [[Storage_Server]]s will provide different classes of storage. [[Message_Processor]]s also provide different classes of services. Some [[Storage_Server]]s will therefor work best with some [[Message_Processor]]s.

The global network topology and the locations of [[Message_Processor]]s, [[Secure_Communicator]]s and [[Storage_Server]]s within that topology will mean that some [[Storage_Server]]s will be more accessible than others for any [[Message_Processor]]s or [[Secure_Communicator]]s.

[[Storage_Server]]s distribute their details to selected [[Message_Sender]]s and [[Message_Receiver]]s. [[Storage_Server_Upload_Account]]s and [[Storage_Server_Download_Account]]s need to be established by [[Message_Sender]]s and [[Message_Receiver]]s on [[Storage_Server]]s.

These factors make it necessary for each [[Message_Processor]] and [[Secure_Communicator]] to identify a list of [[Storage_Server]]s that they can write to.

This will be similar to a [[Storage_Server_Read_List]]. Both [[Storage_Server_Read_List]]s and [[Storage_Server_Write_List]]s are examples of [[Storage_Server_Target_List]]s.