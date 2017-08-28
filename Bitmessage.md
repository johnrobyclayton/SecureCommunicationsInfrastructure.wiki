Website: https://bitmessage.org/

From https://bitmessage.org/wiki/Main_Page :

> Bitmessage is a P2P communications protocol used to send encrypted messages to another person or to many subscribers. It is decentralized and trustless, meaning that you need-not inherently trust any entities like root certificate authorities. It uses strong authentication which means that the sender of a message cannot be spoofed, and it aims to hide "non-content" data, like the sender and receiver of messages, from passive eavesdroppers like those running warrantless wiretapping programs.


This protocol has a lot of features in common with the [[Secure Communication Infrastructure]]

[[Secure Communicator]]s in both systems identify which messages are for them by attempting [[Decrypt]]ion of a list of messages that may be for a variety of [[Secure Communicator]]s. The [[Encryption Key]] and [[Encryption Method]] serve as the address.

In [[Bitmessage]] broadcasters are similar to [[Curated Information List]]s.

It is trustless in that it does not use [[Certificate Authorities]]. The [[Secure Communication Infrastructure]] also does not use [[Certificate Authorities]].

There are no [[Storage Server]]s in [[Bitmessage]], instead all [[Secure Communicator]]s receive all messages and store them locally. In essence a [[Bitmessage]] is a [[Data Header Block File]]. As is described in the white paper on [[Bitmessage]] this does have some scaling issues. [[Bitmessage]] resolves this by partitioning [[Secure Communicator]]s into streams. This is similar to the partitioning of an ethernet network into subnets. 

It is a purely peer to peer protocol with all resources contributed by users. There is no incentive for large scale infrastructure development.

[[Bitmessage]] is focused on the sender of a message not being spoofed.
 
The [[Secure Communication Infrastructure]] is focused primarily on providing an anonymous communication layer. Verifiable identities can be managed by the content of the messages exchanged.