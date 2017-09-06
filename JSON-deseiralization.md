## Label order
kfunnels deals with labeled sources and sequenced sources very well, but in case of JSON as a token stream, the deserialization is not as trivial. Labels may occur in any order, which will in most cases differ from the order defined in the data object; the deserializer might want to read "firstname", but the first token in the stream might be "age".

## Preemptive parsing
The demo implementation accommodates for that by advancing the stream only to the position where, for the current object, the label can be read. After consumption, this store is discarded. The data that is read preemptively is stored in a more abstract way until it's consumed.

```kotlin

/**
 * Read/Write-stack item. Used to store unprocessed data in the stream, until it is consumed by the funneler reading
 * from [JsonSource].
 */
private sealed class JItem

/**
 * A JSON terminal value.
 */
private data class JTerminal(val value: Any) : JItem()

/**
 * A JSON array.
 */
private data class JArray(val deque: Deque<JItem>, var closed: Boolean = false) : JItem()

/**
 * A JSON object.
 */
private data class JObject(val map: MutableMap<String, JItem>, var closed: Boolean = false) : JItem()
```

In addition to holding remaining objects, the data structure also stores if it has been closed, that is, the parser has closed the corresponding JSON data structure, be it the `}` after a JSON object or the `]` after an array. If unfunneling wants to read a value from said structure, it may try to advance parsing, but only until the the structure is closed. If the required item is not present, an error will be reported.

## Special type objects
For [[non terminal types]], a special object is needed. If the data format is predefined, objects should be held terminal, in that they are non-abstract, non-interface, non-open classes. Otherwise, funneling will create a type descriptor in the form of `{"_type":"eu.metatools.kfunnels.tests.Left?","_it":{"i":1}}`, where the `_type` field describes a parsable type and the `_it` field describes the actual object. 