When any [[Secure Communication]] is sent it first goes to a [[Storage Server]] and Last o a [[Storage Server]]. In between it may be stored on any number of [[Storage Server]]s. At each point the [[storage Server]] it is on must be a [[Storage Server]] that the next link in the communication chain will be looking at fr new messages to process.

There will be many more [[Storage Server]]s than any [[Secure Communicator]] can regularly poll for new messages.

Hence each [[Secure Communicator]] will need to advertise a list of the [[Storage Server]]s that they do regularly poll that other [[Secure Communicator]]s can send messages to.

This is the [[Storage Server Target List]].

Both [[Storage Server Read List]]s and [[Storage Server Write List]]s are examples of [[Storage Server Target List]]s.