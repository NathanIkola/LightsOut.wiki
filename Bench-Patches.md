## TriggerOnPawnArrivedToBench
Patched Type | Patched Method | Call Frequency
--- | --- | ---
JobDriver | Notify_PatherArrived | Only when a pawn arrives at the target of a job

### Description
The game triggers this patch when a pawn arrives at the target of their current job. When triggered, this patch checks if the target of their job is a workbench or research bench and causes it to resume drawing power if so.