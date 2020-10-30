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
The trap works as follows. Every object model object has a reference to a Table and a Row Index. When Garbage Collection must swap rows in a Table, another Table instance is created. The new Table takes the columns from the old one, along with the current data. 

The old Table, which object model instances have a reference to, is turned into an "obsolete table stub". This stub has a reference to the new table and a map identifying rows which exist in the new table at the same index, rows in the new table but a different index (the swapped rows), and unreachable rows which are copied to a temporary database.

The code in the object model instances to retrieve any property (Name => _table.Name[_index]) is changed to pass the instance of the object model object along. (Name => _table.Name[_index, this]). If the table reference the object model has is current, the column returned by _table.Name is normal and just returns the data at _index. If, however, the table is an obsolete stub, all columns are wrapped in RevisingColumns. When the RevisingColumn indexer is accessed, it updates the object model object which called it to point to a current table - either the original table and the updated row index, or the temporary table and index.

This means there's no additional objects to allocate on object model instance creation and no tracking to do. When a Garbage Collection is needed, and a Table has unreachable rows, then an extra Table instance is created. However, this object takes over the original data, so the only net allocation is the RevisingColumns and the map they use to re-route object model instances to the updated tables. This map only needs entries for swapped and unreachable rows, which will typically be a small number of the total set of rows.

For object model instances, the first property access after a garbage collection like this will be slightly slower, as the RevisingColumn updates the reference and then retrieves the real data. Subsequent uses will point to the normal table and have no runtime penalty. New objects created by walking collections after the garbage collection are created with the current Table reference already, and never pay a penalty.

Finally, once all object model instances pointing to an "obsolete" table are gone (updated or .NET garbage collected) the obsolete table itself will become unreachable and .NET will garbage collect it. This will reclaim the memory of the table stub, RevisingColumns, the map, and any data in unreachable rows which was copied to the temporary database.