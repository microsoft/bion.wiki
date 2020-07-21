BSOA object models can be made to look very similar to normal object models, but there are important differences you need to keep in mind when using them.

### Construction
All BSOA objects must be tied to a Table which holds the data. A constructor is generated which takes the root object in your object model, ensuring the data ends up in the correct table. An empty constructor can be generated, but it must guess which Table instance to put the data into. If possible, only generate the constructor taking a root object, to ensure instances are placed correctly.

### Object Lifetime
All BSOA objects which are created will end up in the Table. If you create an object instance but never put it into a collection reachable from the root object, BSOA must garbage collect it. If you are creating many objects but will only keep some of them, it's best to create a "scratch" root object. When you add instances to collections in your "real" object, BSOA will copy the data to the tables to be output.

In addition, BSOA objects are not garbage collected normally during execution. Any instances kept in memory will hold the root object and all other objects created in the table. If you want to create objects as you go without keeping them all in memory, you need to avoid keeping instances. If you're serializing them periodically, you should call root.DB.Clear() after each serialization to get rid of previously added data.

### No Null Lists
In BSOA, lists are never null, only empty. Code that assumes that a non-null list will have at least one element will not work properly. Similarly, code that assumes that if there are no elements the list will be null won't work. Change code to check for null or empty on lists to ensure it works correctly.

### Setter Behavior
In BSOA, when you call a setter for a reference to another object model type or a List, the setter will make a copy of the data in the local table. If you change the object afterward, the new copy will not be changed. This means that you should either fully populate your object before adding it
