These are the [[Core Processes Of The Secure Communication Infrastructure]].

The [[Secure Communication Client]] is the software and hardware used by a [[Secure Communicator]] to communicate with other [[Secure Communicator]]s using the [[Secure Communication Infrastructure]]. 

A [[Secure Communication Client]] routs all communications through [[Storage Server]]s.

All of the data that the [[Secure Communication Client]] downloads from a [[Storage Server]] is either in a [[Data Header Block File]] or a [[Data Body Block File]]

[[Data Header Block File]]s and [[Data Body Block File]]s are alway [[Encrypt]]ed.  
They would usually contain multiple files including a [[Manifest]] that describes the files.

All of the data that a [[Secure Communication Client]] uploads to a [[Storage Server]] is in [[Storage Server Upload Block File]]s.

[[Storage Server Upload Block File]]s are always [[Encrypt]]ed using one of the [[Storage Server]]s [[Public Encryption Key]]s. These are [[Encrypted Storage Server Upload File]]s.

[[Storage Server]]s act as dead drops. [[Data Header Block File]]s and [[Data Body Block File]]s are sent to the [[Storage Server]] in [[Storage Server Upload Block File]]s. The Storage Server then stores and makes available for download the [[Data Header Block File]]s and [[Data Body Block File]]s.

[[Storage Server]]s are managed by [[Storage Server Maintainer]]s. 

The [[Storage Server Maintainer]] would use a [[Storage Server Management And Communication Client]] to manage the [[Storage Server]].

[[Storage Server Management And Communication Client]] would be used to:
 
* Process incoming [[Storage Server Upload Block File]]s from [[Encrypted File Uploader]]s that have a current [[Storage Server Upload Account]].

* Serve [[Data Header Block File]]s and [[Data Body Block File]]s to [[Encrypted File Downloader]]s who have a current [[Storage Server Download Account]]

* Manage [[Storage Server Upload Account]] and [[Storage Server Download Account]] Registration and renewal.

* Store and manage the [[Decryption Key]]s and [[Encryption Key]]s needed to implement [[Storage Server Product Prioritization]], [[Storage Server Market Segmentation]] and to communicate with [[Curated Information List]]es, [[Storage Server Upload Account]] and [[Storage Server Download Account]] holders.

* Manage communication with [[Curated Information List Administrator]]s to ensure that appropriate information is made available concerning [[Storage Server Policies]], [[Storage Server Product]]s and [[Storage Server Charge]]s.

[[Message Processor]]s act as couriers between the [[Storage Server]]s. They download [[Data Header Block File]]s and [[Data Body Block File]]s from [[Storage Server]]s, process the information inside and then upload [[Storage Server Upload Block File]]s to [[Storage Server]]s.

[[Message Processor]]s are made up of [[Message Processor Platform]]s running [[Message Processor OS]]es. 

[[Message Processor Platform]]s are made by [[Message Processor Platform Manufacturer]]s and sold to [[Message Processor Platform Host]]s.

The [[Message Processor Platform Host]]s look after the physical infrastructure of the [[Hosted Message Processor Platform]]s, providing power, ventilation, network bandwidth and connectivity. 

The [[Message Processor Platform Host]] announces the availability of a [[Message Processor Platform]] on a [[Curated Information List]] by sending the [[Curated Information List]] a [[Hosted Message Processor Platform Declaration Block File]] that provides information on the availability of [[Hosted Message Processor Platform]]s to [[Message Processor OS Creator]]s. 

The [[Message Processor OS Creator]]s download  [[Hosted Message Processor Platform Declaration Block File]]s and use them while [[Creating And Deploying A Message Processor OS]]es.

The [[Message Processor OS Creator]] creates [[Encrypted Message Processor OS Component File]]s and uploads the to a [[Curated Information List]]. 

[[Message Processor OS Carrier]]s download [[Encrypted Message Processor OS Component File]]s from [[Curated Information List]]es that act as clearing houses for [[Encrypted Message Processor OS Component File]]s. 

The [[Message Processor OS Carrier]]s would load [[Encrypted Message Processor OS Component File]]s into a [[Message Processor OS Image Store]] along with a [[Message Processor OS Carrier Payment Instruction File By Message Processor OS Carrier]]. 

[[Message Processor Platform Host]]s admit trusted [[Message Processor OS Carrier]]s access to the [[Hosted Message Processor Platform]]s to install Message Processor OS]]es.

The [[Message Processor OS Image Store]] Would be presented to a [[Hosted Message Processor Platform]] that does not currently hold a [[Message Processor OS]]. The [[Hosted Message Processor Platform]] would evaluate the available [[Encrypted Message Processor OS Component File]]s and load any appropriate [[Message Processor OS]] that it found. If an appropriate  [[Message Processor OS]] is loaded then the newly created [[Message Processor]] would [[Create Message Processor OS Carrier Payment Block File]] and send it to an appropriate [[Storage Server]].

The newly created [[Message Processor]] would send payment to the [[Message Processor Platform Host]] using the method specified in the [[Rental Information Block File]] that was a part of the [[Hosted Message Processor Platform Declaration Block File]].

[[Message Processor Platform Host]]s would purchase [[Message Processor Platform]]s from [[Message Processor Platform Manufacturer]]s.

[[Storage Server]]s  advertise their availability, and price list to a [[Curated Information List]]. This is a [[Storage Server List]]. The [[Storage Server List]] collects announcements from any [[Storage Server]]s and distributes it in a [[Storage Server List File]]. 

[[Message Processor]]s advertise their availability, and price list to a [[Curated Information List]]. This is a [[Message Processor List]]. The [[Message Processor List]] collects announcements from any [[Message Processor]]s and distributes it in a [[Message Processor List File]]. 

[[Curated Information List]]s advertise their availability, and price list to a [[Curated Information List]]. This is a [[Curated Information List List]]. The [[Curated Information List List]] collects announcements from any [[Curated Information List]]s and distributes it in a [[Curated Information List List File]]. 

The list of [[Storage Server]]s that a [[Message Processor]] regularly checks for messages is its [[Storage Server Read List]]. This list is distributed in a [[Storage Server Read List File]]. The list of [[Storage Server]]s that a [[Message Processor]] can upload to is its [[Storage Server Write List]]. This list is distributed in a [[Storage Server Write List File]]. These files would be included in the [[Message Processor List File]]. 

[[Secure Communication Client]]s and [[Message Processor]]s as [[Encrypted File Downloader]]s [[Scan Available Data Header Block Files]] available on a [[Storage Server]].

[[Encrypted File Downloader]]s will download all available [[Data Header Block File]]s and Store [[Data Header Block File]]s.

The [[Encrypted File Downloader]] will keep track of the [[Data Header Block File Index]] that they have downloaded to to prevent downloading the same header multiple times from a [[Storage Server]]. This is similar behavior to an email client identifying which email headers it has downloaded from the email server.

The [[Encrypted File Downloader]] will [[Attempt Decryption Of Data Header Block File]]. If this succeeds then the decrypted data may include instructions to Download [[Data Body Block File]]s.

While the data [[Decrypt]]ed from a [[Data Header Block File]] may indicate that a [[Data Body Block File]] can be [[Decrypt]]ed, [[Attempt Decryption Of Data Body Block File]].

