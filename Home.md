kfunnels provides a framework for serializing and deserializing objects in an event based manner. The main purpose is to automatically generate the sequence of events by annotating with `@Funnelable`. Basic examples are given in the [tests module](https://github.com/lukashaertel/kfunnels/tree/master/tests/src/main/kotlin/eu/metatools/kfunnels/tests), where writing to lists, maps, JSON, coroutine channels, observable collections and RxJava observables are shown.

### Customizing output and input
Writing and reading from data sources and to data targets is pointed out in [[Sources and sinks]].

### Customizing decomposition of objects
How an object is written is generally defined by the annotation generated funneler, it can however be customized in [[funnelers]] and by giving a custom [[module]].

### Customizing what decomposition is used
Decomposition is usually provided by the proper module, but if a different variant is required, [[module]]s can override default behavior.  

### Handling types that cannot be inferred
Inference cannot detect all types that are required, for configuration options see [[Type]].

## Use cases
kfunnels provides some use cases that are probably more well known, some are described in [[JSON deseiralization]] and [[Reading into an RxJava observable]]. Using kfunnels on Android is moved to a [different repository](https://github.com/lukashaertel/kfunnels-android).