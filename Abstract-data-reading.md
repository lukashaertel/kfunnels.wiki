## Non-data results
Deserializing usually appears in the context of taking a data format and providing an object in the target language. For the use case of deserializing into an observable, this concept cannot really be used, as the target is not an object representing the source data. The following method relies on deserialization providing not the object itself, but the object receiving the data at the point of deserialization.

## State aware result objects
This is done by hooking into the `afterCreate` callback, a receiver is created that is at that point configured to pipe into an observable emitter. This might appear to be a hacky solution, but the after-create callback is generally used to mark the creation of the target object after all it's constructor dependencies have been satisfied, and in that form, it is indeed valid. If a user has an object created by module reading, it can itself handle setting values based on the passed constructor arguments, e.g., an immutable `language` field and a string setter for a number field that takes localized number formats.

## State aware item receiver
The `reciever` in this example utilizes the concept of state-awareness, paired with the callback to pass itself on to another interested party. Once created, it allows the listener of the after-create callback to put the actual handling methods, in this case wiring into the observable's emitter.

```kotlin
/**
 * Uses a source provider to create a repeatable observable.
 */
inline fun <E> Module.stream(crossinline sourceProvider: () -> Source) =
        Observable.create<E> { emitter ->
            sourceProvider().useIfClosable {
                read<Receiver<E>>(it.onAfterCreate<Receiver<E>> {
                    // Wire emitter cancellation into receiver
                    emitter.setCancellable { it.shouldContinue = false }

                    // Write receiver emissions into emitter
                    it.onElement = { emitter.onNext(it) }
                    it.onEnd = { emitter.onComplete() }
                })
            }
        }
```

This example also functions as a sample of a general higher order pattern, where source creation, as in repeatable data provision, is used. Observables in RxJava provide on subscription (which can occure in any place), and therefore are a good example of repeatability. As some use cases will most likely use it, source and sink providers will probably be incorporated in future releases.