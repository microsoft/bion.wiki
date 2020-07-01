BSOA is a framework for creating object models which use the ["struct-of-arrays"](https://en.wikipedia.org/wiki/AoS_and_SoA) (SoA) design pattern. 

BSOA object models take up much less memory than normal object models, require far fewer objects to be constructed and managed by the garbage collector, and support a binary serialization format with gigabyte-per-second read and write speeds.

Object model classes normally store data directly in fields, and may store primitive values (numbers, strings, booleans), references to other classes, or collections of these things. Hierarchies of these classes can be easily constructed in code, and libraries like Newtonsoft.Json provide easy serialization of them to and from the JSON file format.

However, this design means that every logical object in the data model requires a separate real object in memory. Each object must be constructed, has object overhead, must be managed by the garbage collector, and takes space for all of the fields defined on it, whether or not they are used. For complex object models with many fields and deep layers of classes, the overhead can take more space than the useful data.

In the "struct-of-arrays" model, each data model class has a 'Table' class. The Table class holds data for many instances of the data class. Instead of single fields, the Table class has an array for each column. A data model class 'instance' really becomes just a reference to the Table and a row index. Each field on the class becomes a property which retrieves the value from the row index in the Table class array for the field name.

