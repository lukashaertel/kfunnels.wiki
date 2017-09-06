The `tests` project contains [an example](https://github.com/lukashaertel/kfunnels/blob/master/tests/src/main/kotlin/eu/metatools/kfunnels/tests/Rx.kt) of how to repeatedly stream into an observable. A higher order function is used that takes a source provider (rather than a source), which is then used and read once a subscriber is registered. For an explanation of the higher order concept, see [[abstract data reading]].

```kotlin
fun main(args: Array<String>) {

    // Compose modules to allow resolving receiver
    val module = (ReceiverModule then ServiceModule).std

    // Create an observable of events
    val observable = module.stream<Event> {
        // A new source is a JSON source for a parser on a URL
        JsonSource(JsonFactory().createParser(URL("https://app.eurofurence.org/Api/v2/Events")))
    }

    // Subscribe and print some elements.
    observable.skip(40)
            .take(5)
            .subscribe { println("First $it") }

    observable.skip(42)
            .take(5)
            .subscribe { println("Second $it") }
}
```