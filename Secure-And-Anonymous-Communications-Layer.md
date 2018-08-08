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


The [[Secure Communication Infrastructure]] exists on top of the Network layer. 
[[Storage Server]]s and [[Message Processor]]s connect to each other using a logical address protocol such as tcp/ip.
[[Secure Communications Client]]s connect to [[Storage Server]]s using a logical address protocol such as tcp/ip.  
[[Storage Server]]s can announce their tcp/ip address using the Domain Name System. 
[[Secure Communications Client]]s can then connect to Storage Server]]s using the [[Storage Server]]'s Domain Name.
[[Storage Server]]s can make themselves available on the [[TOR Network]].
[[Secure Communications Client]] can then access [[Storage Server]]s over the [[TOR Network]].

[[Secure Communicator]]s control the path of the [[Secure Communication]] through the [[Secure Communication Infrastructure]] by using [[Message Processor Instruction File]]s, [[Storage Server Upload Block File]]s, and applying specific [[Encryption Key]]s and [[Encryption Method]]s to the messages they send. 

The [[Secure Communication Infrastructure]] is therefore a Transport level protocol.

The consequence of using the [[Secure Communication Infrastructure]] is that all communications are between 2 end points or can be broadcast from on end point to multiple end points depending on the distribution of [[Decryption Key]]s. This is equivalent to a link between two physical devices by the use of hardware addresses such as MAC addresses. The difference is that in a physical network all parties get to know all the MAC addresses that they are communicating with while in the [[Secure Communication Infrastructure]] only the individual who knows the appropriate [[Encryption Key]], [[Encryption Method]] and a [[Storage Server]] looked at by a [[Message Receiver]] ca send a message to them.

The [[Secure Communication Infrastructure]] therefore provides an anonymous Data Link Layer. All of the other OSI networking layers can therefore be implemented on top of the [[Secure Communication Infrastructure]] starting from a completely anonymous Data Link layer. 
