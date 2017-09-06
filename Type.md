There are many type objects. This is the one to unify the [14 competing standards](https://xkcd.com/927/).

## Types in kfunnels
As generics are erased in Java, type information is very sparse. If generic type are used, they need to be indicated. The type class provides the class that is to be used for funneing, it's nullity, and it's arguments. When using the extension methods, the argument is guessed as closely as possible, but there can be mismatches. If type errors occur, the type configuration method might be of help; types can be transformed to types where the argument is null (`List<Int>` to `List<Int?>`) or the key of a map is nullable etc. 

## Inference
Guavas type tokens provide some information but not enough to infer Kotlin nullity (for generic arguments). Until reflection in Kotlin is advanced enough, type configuration should be considered when the defaults are not matching.

## Serial form
Types, when serialized, take a form that can be parsed again. When a type needs to be written in order to disambiguate for a read operation, `Type.parse` may be used.

## Helpers
* `-` makes a type nullable.
* `+` makes a type not-nullable.
* `arg` gets the only argument of the type, throwing an exception if there's not just one argument.
* `key` gets the first argument of the type, throwing an exception if there's not just two arguments.
* `value` gets the second argument of the type, throwing an exception if there's not just two arguments.
* `forInstance` replaces the raw type with the type of the argument.
* `mapArg` maps the nth argument of the type.
* `sub` recursively replaces a type.
* `...Nullable` returns a type where the corresponding field is nullable.
* `isPrimitive` is true if the type is final an there is just this type to satisfy the bounds.
