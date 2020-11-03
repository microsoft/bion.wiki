In BSOA, object model objects are all really just 'references' to rows within tables. The .NET Garbage Collector will clean up the objects, but BSOA itself must identify rows that are not reachable from the root object and no longer have object model references active and remove them. However, users may create objects which aren't reachable but are valuable, so BSOA also must keep this data somewhere else and keep those objects pointing to that data.

### Goals
* Reasonably fast
* Logs must not write with unreachable rows in them
* Object model objects must be kept valid and pointing to the same data
* Low impact for read-only scenarios

## Design

#### Write/Trim triggered
Garbage Collection should be primarily triggered on Write, when unreachable rows must be removed to avoid being written. Collection may also be needed if many objects have been created, taking a lot of memory. Garbage Collection should not be triggered on read only use - after loading a log and when enumerating existing items. Triggering Garbage collection on Write and sometimes when new rows are added cleanly distinguishes read only use from other scenarios.

#### Walk reachable objects
BSOA Collection must identify unreachable rows and remove them. Accounting for reachable rows dynamically is complex and likely to impact performance, so BSOA instead walks all objects from the root during collections to identify reachable rows at a point in time. This is done on the base Database and Table classes themselves, which avoids creating any object model instances for the process.

#### Collection Algorithm
- Initialize a boolean array per table to track every reachable row.
- Walk from the root object, visiting all other rows a Ref or RefList references.
- Recursively mark and traverse each of those rows.
- After the walk, identify all rows which are not reachable.
- Swap each unreachable row with one at the end of the table, so all unreachable rows are at the ends of the arrays.
- Shorten the arrays to remove every unreachable row.
- Update all Ref and RefList columns, replacing any indices which have been swapped (the ones previously at the end) with the updated values.

#### Update Object Model instances
Users should not have to care about BSOA's storage model. Users will expect to create objects and have them remember their data, whether or not they are added to a root object collection. If BSOA must not write unreachable rows, but object model objects could still be around and pointing to them, then unreachable rows must be moved into another database and object model instances, must be remapped to the new copy of the data. Also, references should be set up so that if none of the unreachable row objects are still in memory, the .NET garbage collector should know it can clean up this other database.

Updating object model instances could be done by keeping WeakReferences to them, hooking up events, or perhaps by reference counting them and adding finalizers. However, these mechanisms allocate additional per-object data and cause a significant performance penalty for read only scenarios. For example, just creating a WeakReference for each object model object causes enumeration speed to become 13x slower.

Instead, we use a trick - object model instances are "trapped" when they access a column (to retrieve data) and updated just-in-time if needed.

#### "Trap" Design
In Garbage Collection, we find all reachable rows. These are left in the original database. Any unreachable rows, before being deleted, are copied to a temporary database instance. This way, if any object model instances refer to them, those object model instances will still have the data they had before. Unreachable rows are then swapped to the end of the table and removed, deleting them from the "main" database.

Next, Garbage Collection creates a new "latest" Table instance. This will replace the Table instance which exists already, and takes over ownership of the current columns with the updated data. The "main" database is updated to refer to the new "latest" table. 

The old Table instance (which existing object model instances will be referencing) is converted into a "trap" instance which will update object model instances. It references the same columns as the "latest" instance, but wrapped in 'UpdatingColumns'. The UpdatingColumns, when getters or setters are called, update the calling object model instance to point to the equivalent data (either a row in the temporary database, a swapped row in the main database, or an unmoved row in the main database). UpdatingColumns get the calling object model instance because the object model uses column indexers which take it as an argument (Name => _table.Name[_index, this]), and can update it via the IRow.Remap() method.

With this trick, we don't have to keep WeakReferences of every object model instance, and don't have to create constructor and finalizer logic to reference count, both of which add significant overhead to all usage scenarios.

In addition, the normal .NET garbage collector will automatically clean up the "temp" database for us when no object model instances are left pointing to it. This is because while the "trap" table and UpdatingColumns have references to both the temporary and main table (and thus database), once all old object model instances are garbage collected or updated, there are no references left to the "trap" table and the associated temporary database.