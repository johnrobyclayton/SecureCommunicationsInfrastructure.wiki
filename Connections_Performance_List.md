This type of [[Curated_Information_List]] collects and distributes information of a variety of performance indicators of [[Message_Processor]]s, [[Storage_Server]]s and the movement of massages between them.

This is one of the most important classes of [[Curated_Information_List]].  

[[Secure_Communicator]]s can track the progress of a message through the chain of [[Message_Processor]]s and [[Storage_Server]]s that they send messages through using the [[Message_Tracking_Protocol]].

The [[Message_Tracking_Protocol]] will provide [[Secure_Communicator]]s information on how fast a message moves from one [[Message_Processor]] or [[Storage_Server]] to another and any [[Message_Processor]]s or [[Storage_Server]]s that are failing to receive or send massages.

A [[Secure_Communicator]] can collect this data for multiple messages within a time range. This collected data can be submitted to a [[Curated_Information_List]]. The [[Curated_Information_List]] collates this information and makes it available.

This information is useful to [[Secure_Communicator]]s so that they can choose the [[Message_Processor]]s and [[Storage_Server]]s and the sequences of these that they use based on speed, reliability and honesty.

As there will be different classes of [[Storage_Server]]s and [[Message_Processor]]s to service different locales, pricing levels, speed, volume, latency, purposes and various other differentiating parameters, there will be different [[Curated_Information_List]]s to report on their performance.

 