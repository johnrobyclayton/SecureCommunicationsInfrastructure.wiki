Networked Communication start with the Open System Interconnection Reference Model (OSI).

The OSI model has seven layers:

Physical

This is the wires, electrical signals, aerials, antennae, radio frequencies that make up the physical layer of communication.

Data Link

This is the representation of data using the electrical and radio signals and the identification of physical devices using numerical addresses.

Network

This layer handles logical addressing of hardware elements into networks of devices irrespective of their numerical hardware address.

Transport

This layer deals with the movement of data through the logical network. This layer handle error correction and retries.

Session

This layer handles the separation of data into separate streams for all of the different users of the networking capacity.

Presentation

This layer handles the representation of data that has been communicated over the network by the various users of the network.

Application

This layer contains the applications that display the representation of the data.


The [[Secure_Communication_Infrastructure]] exists on top of the Network layer. 
[[Storage_Server]]s and [[Message_Processor]]s connect to each other using a logical address protocol such as tcp/ip.
[[Secure_Communication_Client]]s connect to [[Storage_Server]]s using a logical address protocol such as tcp/ip.  
[[Storage_Server]]s can announce their tcp/ip address using the Domain Name System. 
[[Secure_Communication_Client]]s can then connect to Storage Server]]s using the [[Storage_Server]]'s Domain Name.
[[Storage_Server]]s can make themselves available on the [[TOR_Network]].
[[Secure_Communication_Client]] can then access [[Storage_Server]]s over the [[TOR_Network]].

[[Secure_Communicator]]s control the path of the [[Secure_Communication]] through the [[Secure_Communication_Infrastructure]] by using [[Message_Processor_Instruction_File]]s, [[Storage_Server_Upload_Block_File]]s, and applying specific [[Encryption_Key]]s and [[Encryption_Method]]s to the messages they send. 

The [[Secure_Communication_Infrastructure]] is therefore a Transport level protocol.

The consequence of using the [[Secure_Communication_Infrastructure]] is that all communications are between 2 end points or can be broadcast from on end point to multiple end points depending on the distribution of [[Decryption_Key]]s. This is equivalent to a link between two physical devices by the use of hardware addresses such as MAC addresses. The difference is that in a physical network all parties get to know all the MAC addresses that they are communicating with while in the [[Secure_Communication_Infrastructure]] only the individual who knows the appropriate [[Encryption_Key]], [[Encryption_Method]] and a [[Storage_Server]] looked at by a [[Message_Receiver]] ca send a message to them.

The [[Secure_Communication_Infrastructure]] therefore provides an anonymous Data Link Layer. All of the other OSI networking layers can therefore be implemented on top of the [[Secure_Communication_Infrastructure]] starting from a completely anonymous Data Link layer. 
