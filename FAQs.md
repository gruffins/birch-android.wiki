### Why is the thread name always Birch-Logger in my logs?
If your log looks like the following

```kotlin
Birch.d { "${Thread.currentThread().name} message" }
```

`Thread.currentThread()` will always return the Birch-Logger thread since logging operations happen on that thread. You will have to save the name of the thread prior to creating the log.

```kotlin
val thread = Thread.currentThread().name
Birch.d { "$thread message" }
```