## Sinks
Sinks define how a funneler can write an object. The funneler takes all the objects fields that it needs for creation and all properties that it can set. They are fed into the sink, given labels as defined by the property names, and the order they appear in. The sequence for sinks and sources match, so that users may implement serial data structures.


### Structure
Primitives are given as is, and nested objects are in turn fed to another pass of funneling, indicated to the prior sink with `beginNested`, and marked at the end with `endNested`. The entire object that is fed to the sink is also indicated by `begin` and `end`.

For all object structures, a sink may also decide to skip funneling by returning `false` in the corresponding call; in that case it should take the passed `value` into account. This is useful when a sink for example writes a data structure in the VM, where further serialization is not necessary, `MapSink` is a good example.

### Types
As highlighted in [[non terminal types]], sinks need to take account of types that can not be uniquely identified at static analysis. They should at that point provide a hint for `Source` that a different [[type]] might be used.

## Sources
A source provides reading methods for a funneler, from reading primitive values to starting a new object. The methods grossly line up with the sink, but for beginning and ending of nested objects, they may provide substitute types. The list source serves as an example of how the next token in the stream is read as a type in order to guide unfunneling,

```kotlin
    override fun beginNested(label: String, type: Type): Nested {
        check(advance<Event>() == Event.BEGIN_NESTED)
        if (type.isTerminal())
            return Nest
        else
            return Substitute(advance())
    }
```

## Suspension
For sources and sinks, suspended variants are available. This might be useful if sources are reading from streams that might not be available at that point. Using suspension instead of blocking might help boost performance.