Birch aims to be ultra lightweight and performant. It sits under 1000 source lines of code and contains no external dependencies. The library is thread safe.

## Threading
Birch operates with 3 threads total.

1. The Birch-Logger thread is responsible for serializing logs and writing them to disk.
2. The Birch-Network thread is responsible for IO
3. The Birch-Engine thread is responsible for all timing related items (syncing sources, pushing logs, etc).

### Birch-Logger
Calls to the logger are serialized into a single thread which will write things in the order that it was received. It is serialized so that it can be flushed to disk safely and in order. The logger uses a buffered writer so there is a chance that logs can be missed if the process dies and the buffer wasn't flushed.

### Birch-Network
Any network calls made by the library are made on the Birch-Network thread. The library will only ever open 1 connection at a time.

### Birch-Engine
The birch engine is the heart of the logger and coordinates tasks between the logger and the network.

## Disk
Typically, logs are written to a **current** file until it's time to rotate the log file. When we rotate the file, we pause writing, move the file to the current timestamp and create a new **current** file. As the engine progresses, it will pick up the files and deliver them back to the server so it can be processed and drained to the drains you've setup. If there are periods without internet connectivity, the logs stay on disk up to 3 days.