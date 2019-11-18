### Strong
Strong consistency offers a **linearizability guarantee**. Linearizability refers to **serving requests concurrently**. The reads are guaranteed to return the most recent committed version of an item. A client never sees an uncommitted or partial write. Users are always guaranteed to read the latest committed write.  

### Bounded staleness
The reads are guaranteed to honor the consistent-prefix guarantee. The **reads might lag behind writes by at most** "K" versions (i.e., "updates") of an item or by "T" time interval. In other words, when you choose bounded staleness, the "staleness" can be configured in two ways:The number of versions (K) of the item The time interval (T) by which the reads might lag behind the writes Bounded staleness offers total global order except within the "staleness window." The monotonic read guarantees exist within a region both inside and outside the staleness window. Strong consistency has the same semantics as the one offered by bounded staleness. The staleness window is equal to zero.Bounded staleness is also referred to as time-delayed linearizability. When a client performs read operations within a region that accepts writes, the guarantees provided by bounded staleness consistency are identical to those guarantees by the strong consistency.

### Session
Within a single client session reads are guaranteed to honor the consistent-prefix (assuming a single “writer” session), monotonic reads, monotonic writes, read-your-writes, and write-follows-reads guarantees. Clients outside of the session performing writes will see eventual consistency.

### Consistent prefix 
Updates that are returned contain some prefix of all the updates, with no gaps.Consistent prefix consistency level guarantees that reads never see out-of-order writes.

### Eventual 
There's no ordering guarantee for reads. In the absence of any further writes, the replicas eventually converge.