# Blockchain_Processing

[[Digital_Currency]]s that are dependent on blockchains to validate the transactions need a lot of data processing performed to create the blocks that are on the blockchain. This is [[Blockchain_Processing]].

The more transactions that are being generated the more [[Blockchain_Processing]] that needs to be performed.

Blockchain processing includes assembling new transactions, the hash of the latest confirmed block and a [[random_Data_Block]] together and then generating a [[Hash_File]] of the result. If, numerically, the result is lower than a target value then the new transactions, the hash of the latest confirmed block and the selected [[random_Data_Block]] form the next confirmed block in the blockchain. If, numerically, the result is not less than the target value then select a new [[Random_Data_Block]] and try again.

[[Digital_Currency_Block_Confirmer]]s perform [[Blockchain_Processing]]

[[Message_Processors_As_Digital_Currency_Block_Confirmer]]s are [[Message_Processor]]s engaging in [[Blockchain_Processing]] 

