### Database As A Queue Anti-Pattern

Issues:
* lock contention, deadlocks, IO timeouts under load due to tables being read/write
* multiple workers - nebulous record state
* random duplicate items dequeued
* polling at short intervals causes high IO
* polling at long intervals bottlenecks the system
	
How do you index for performance for the inserts and queries (polling)?
* indexing slow inserts, must rebuild the indexes
	
Need to do continuous deletes or the table will grown and become inefficient
* Deletes are inefficient
* Random deletes cause fragmentation
	
Will shared state between applications be stored in the table?
* If yes tightly couples the application to the table.
	
Selection (dequeue) based on some state (like "processed") where there are 1000s of rows with the same state results in a clustered index scan.

Must continuously archive affecting performance.