The [[Financial_Processes_Of_The_Secure_Communication_Infrastructure]] are the processes and mechanisms used by the users and providers of the infrastructure to pay each other for goods and services.

In most cases payment would be made using [[Payment_Wallet]].

A [[Payment_Wallet]] is a [[Digital_Wallet]] that contains value that is being sent to a [[Secure_Communicator]].

This mechanism is necessary as there is no other method of sending a payment to another that does not require some form of identification, even if it is just a single use payment address.

A Payment Wallet can be sent to a recipient with 3 pieces of information: 

1. An [[Encryption_Key]] provided by the recipient to [[Encrypt]] the [[Payment_Wallet]] . 
2. An [[Encryption_Method]] provided by the recipient.
3. A [[Storage_Server]] that the recipient is going to check. 

The [[Digital_Currency]] used should have some form of public and trustworthy ledger so that the existence of transactions can be checked. Those [[Digital_Currency]]s with a blockchain meet this requirement.

To prevent transactional analysis from being used to identify [[Secure_Communicator]]s, [[Payment_Wallet_Chaining]] can be used.

The [[Message_Tracking_Protocol]] can be used to track the behaviour of providers of products and services within the [[Secure_Communication_Infrastructure]].

Providers supply pricing information, for example [[Message_Processor_Pricing_Block_File]]s, [[Storage_Server_Pricing_Block_File]]s and [[Curated_Information_List_Pricing_Block_File]]s. These contain not just the price lists for the services provided but also [[Accepted_Digital_Currency_List]]s that describe what [[Digital_Currency]]s can be used as payment.

To assist in the selection of which [[Digital_Currency]] to use and how much should be paid there is a particular type of [[Curated_Information_List]] that compiles [[Digital_Currency_Exchange_Rate_List]]s and distributes them in [[Digital_Currency_Exchange_Rate_List_File]]s.


