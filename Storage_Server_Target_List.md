When any [[Secure_Communication]] is sent it first goes to a [[Storage_Server]] and Last o a [[Storage_Server]]. In between it may be stored on any number of [[Storage_Server]]s. At each point the [[storage_Server]] it is on must be a [[Storage_Server]] that the next link in the communication chain will be looking at fr new messages to process.

There will be many more [[Storage_Server]]s than any [[Secure_Communicator]] can regularly poll for new messages.

Hence each [[Secure_Communicator]] will need to advertise a list of the [[Storage_Server]]s that they do regularly poll that other [[Secure_Communicator]]s can send messages to.

This is the [[Storage_Server_Target_List]].

Both [[Storage_Server_Read_List]]s and [[Storage_Server_Write_List]]s are examples of [[Storage_Server_Target_List]]s.