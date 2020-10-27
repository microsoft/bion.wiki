In BSOA, object model objects are all really just 'references' to rows within tables. The .NET Garbage Collector will clean up the objects, but BSOA itself must identify rows that are not reachable from the root object and no longer have object model references active and remove them.

### Goals
* Reasonably fast
* Logs must not write with unreachable rows in them
* Object model objects must not be orphaned (referencing a cleared row)
* Low impact for read-only scenarios

## Design

#### Write/Trim triggered
Garbage Collection should be (primarily?) triggered on Write and Trim, and should not be triggered on Trim when called just after loading a log from JSON. This is an easy way to limit the runtime cost of Garbage Collection for read-only scenarios, which should never call Write or Trim.

#### Track Object Model instances
If BSOA must not write unreachable rows and object model objects must not be orphaned, it must handle the case when a user calls Write while holding an object model reference to an unreachable row. To handle this situation, BSOA must know about active object model instances and be able to update them. BSOA should copy the row (and other reachable objects) to another database instance and update the object model instances to point to the new row, so that the row in the log-to-write can be removed.

#### Walk reachable objects
BSOA should identify unused rows by walking all rows from the root object to identify which ones are reachable from the root. This is simpler and safer than trying to keep track of reachable objects continuously, and minimizes the performance impact of the garbage collection algorithm in read only scenarios. This walk will cause performance impact to Write, though other Trim actions also do so.

Per Table, the walk needs:
* A bool[] tracking reachable rows (which also tracks traversed rows to avoid hangs for cycles).
* A List<WeakReference<T>> tracking live object model references per row (to update any live objects for moved or removed rows).
* An int[] tracking remapped row indices (to update object model references and all Ref/RefListColumns referencing this table.