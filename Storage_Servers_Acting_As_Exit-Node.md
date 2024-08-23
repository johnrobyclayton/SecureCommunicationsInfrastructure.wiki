[[Storage_Server]]s can act as [[TOR_Network]] exit nodes.

A Tor exit node is the final node on the Tor network before your internal traffic reaches its intended destination on the web. It receives your encrypted data that has passed through other nodes in the network and sends it to the website you wish to access.

When communicating with a specific [[Storage_Server]], going through a diferent [[Storage_Server_Acting_As_Guard_Node]] and from there going through a number of [[Message_Processors_Acting_As_Guard_Node]]s before finally exiting a [[Storage_Server_As_Exit_Node]] makes it a lot more difficult to determine which [[Storage_Server]] you are communicating with. This provides a very good extra layer of anonymity and security for communications.