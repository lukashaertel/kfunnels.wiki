## Multitude of implementations
Non terminal [[type]]s limit serialization in quite some ways. When a field of some type is encountered that can have multiple implementations, the object to create cannot be statically inferred. kfunnels accommodates for that by inquiring back on the module, where types are dynamically decided upon. As the type is open, another module may provide a funneler that can handle a new derived type.

## In (de)-serialization
Serialized data formats must carry type information if the type is not terminal. The data-class `Type` provides a property to check for that case. If a type is not terminal, it must be serialized along with the data, and upon serialization, `Substitute` must be returned for a nested element so that a proper funneler is selected. A good example is the list serializer, where for an input object, the actual type is determined, and sequenced into the stream.

```kotlin
    override fun beginNested(label: String, type: Type, value: Any?): Boolean {
        list += Event.BEGIN_NESTED
        if (!type.isTerminal())
            list += type.forInstance(value)
        return true
    }
```

The method `forInstance` prepares the expected type with the actual instance type, keeping all the generic arguments in place.


As a footnote, the `Type` objects serialized form can be parsed using `Type.parse`.

## Sealed classes
In Kotlin, sealed classes provide a method of describing a type with limited outcome of implementations. With annotation processing this is sadly not traceable. If space is a concern, the type may be checked for the explicit instance, and instead of using the `forInstance` method, some constant for disambiguation may be utilized.