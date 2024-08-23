File given to a [[Storage_Server]] containing payment and service requirements

This file contains the actions that a [[Storage_Server]] is requested to make along with payment for these actions.

A [[Storage_Server_Payment_Block_File]] is used to pay a Storage Server for a variety of reasons.

Paying to increase download limits or account renewal for a [[Storage_Server_Download_Account]].

Paying the initial registration fee for a [[Storage_Server_Download_Account]]

Paying to increase upload limits or account renewal for a [[Storage_Server_Upload_Account]].

Paying the initial registration fee for a [[Storage_Server_Upload_Account]]

Paying to increase the amount of time that a file is stored for.

The [[Storage_Server]] does not know who the files it stores are from.

The [[Storage_Server]] accepts payment to store files from anyone.

It will contain a [[Payment_Wallet]] and instruction on what is for.

The instruction will be a file identification or an account identification.

The file is [[Encrypt]]ed with the [[Storage_Server]]'s [[Public_Encryption_Key]].

A [[Storage_Server_Maintainer]] can choose to refund these payments prorata if a [[Disposal_Code]] for the file is received before the payment is fully used up. The [[Storage_Server_Maintainer]] can do this by transferring value back into the [[Payment_Wallet]] that was used to pay for the extension in the first place. It is then the responsibility of the sender of the payment to check the [[Payment_Wallet]] for returned value and claim it.


Encrypted using [[Storage_Server]]'s [[Public_Key]]

Can contain [[Storage_Server_Payment_Wallet]]

Can contain [[Disposal_Instruction_File]]

Can contain a [[Manifest]]
