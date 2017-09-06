## Writing
An object has some properties that are given in the order they are defined in in the source code. The funneler takes these properties and writes them in that exact sequence, with their names, to a sink. For primitive types, basic operations in the sink are called (like `putString(label, value)`). For nested objects, the funneler refers back to a [[module]]. It marks it's beginning, then deleages to the new funneler, and then captures the end.

## Reading
Funnelers try to read in the sequence the properties are given. The also specify the label of what they are trying to read. This way, both basic uses are covered, where data is written in the same order or by the same label. As in writing, nested data types are delegated to the corresponding funneler.

## Object creation
An object that has an empty constructor and some variable fields may be initialized without deserialization. Funnelers should instantiate as soon as possible and then call the `afterCreate` method to pass control back to the user. The annotation generated funnelers do so after deserializing all the arguments required for the constructor. Adjustments to the object can then be done by giving a source with `afterCreate` implemented (or a source where `onAfterCreate` has been called).

## Ending
For some data structures, streams of data are required where ending is marked. List funnelers for example read data until the end is signaled. Sources should in that case provide a proper status if an ending was encountered, iff the targeted data structure is list based. This could be that all labels have been visited or that an ending token has been reached. For label based data structures (primitives, enums, classes without lists), it is however not a necessity. 