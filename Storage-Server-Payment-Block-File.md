File given to a [[Storage Server]] containing payment and service requirements

This file contains the actions that a [[Storage Server]] is requested to make along with payment for these actions.

A [[Storage Server Payment Block File]] is used to pay a Storage Server for a variety of reasons.

Paying to increase download limits or account renewal for a [[Storage Server Download Account]].

Paying the initial registration fee for a [[Storage Server Download Account]]

Paying to increase upload limits or account renewal for a [[Storage Server Upload Account]].

Paying the initial registration fee for a [[Storage Server Upload Account]]

Paying to increase the amount of time that a file is stored for.

The [[Storage Server]] does not know who the files it stores are from.

The [[Storage Server]] accepts payment to store files from anyone.

It will contain a [[Payment Wallet]] and instruction on what is for.

The instruction will be a file identification or an account identification.

The file is [[Encrypt]]ed with the [[Storage Server]]'s [[Public Encryption Key]].

A [[Storage Server Maintainer]] can choose to refund these payments prorata if a [[Disposal Code]] for the file is received before the payment is fully used up. The [[Storage Server Maintainer]] can do this by transferring value back into the [[Payment Wallet]] that was used to pay for the extension in the first place. It is then the responsibility of the sender of the payment to check the [[Payment Wallet]] for returned value and claim it.


Encrypted using [[Storage Server]]'s [[Public Key]]

Can contain [[Storage Server Payment Wallet]]

Can contain [[Disposal Instruction File]]

Can contain a [[Manifest]]
