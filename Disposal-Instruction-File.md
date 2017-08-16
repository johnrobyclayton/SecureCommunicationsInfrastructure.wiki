When a [[Data Header Block File]] or a [[Data Body Block File]] is initially uploaded to a [[Storage Server]] by an [[Encrypted File Uploader]], a payment is included to store and server the files for a period of time.

The [[Storage Server]] will delete these files once the time runs out.

For each file in a [[Storage Server Upload Block File]] that is going to be stored on the [[Storage Server]] there can be instructions concerning the disposal of the file.

Files might be left on the [[Storage Server]] until the time paid for runs out and the [[Storage Server]] deletes it according to the [[Storage Server Policies]]. This is the default behavior.

[[Storage Server]]s can be instructed to delete files earlier than the default. A [[Storage Server]] might even have [[Storage Server Policies]] that allow for some prorate refund on file storage charges.

This file contains instructions on when to dispose of files on a [[Storage Server]].

A [[Disposal Instruction File]] is also included in a [[Storage Server Upload Block File]] that is used to extend the time that a file is stored and server for. 

The [[Disposal Instruction File]] can include [[Disposal Code]]s. These codes can be associated with any file included or identified in the [[Storage Server Upload Block File]]. Upon receipt of a [[Disposal Request File]] or an [[Encrypted Disposal Request File]] these [[Disposal Codes]] can be used to verify the authenticity of the [[Disposal Request]] and identify the files which can be deleted.

