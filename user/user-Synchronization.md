# Synchronization Primitives {#page_Synchronization}

Effective management of concurrent processes and data streams requires robust synchronization. In the `milk` environment, this is achieved through semaphores and mutexes, primarily managed via the `PROCESSINFO` structure and `ImageStreamIO`.

---

# 1. Semaphores

Semaphores are used to signal data availability or process completion.

## 1.1. Stream Semaphores

Each image stream in `milk` can have multiple semaphores. When a process finishes writing to a stream, it "posts" to these semaphores to notify downstream consumers.

- **Posting**: `processinfo_exec_end(processinfo)` automatically posts to the stream's semaphores if configured.
- **Waiting**: Consumer processes wait on a specific semaphore index of a stream. This is usually handled within the `processinfo_loopstep(processinfo)` call or explicitly via `ImageStreamIO_read_semwait()`.

## 1.2. Process Semaphores

Processes can also use semaphores to coordinate directly. The `PROCESSINFO` structure includes mechanisms to wait for specific signals before proceeding with a loop iteration.

---

# 2. Mutexes

Mutexes (Mutual Exclusion) are used to protect shared resources from simultaneous access by multiple processes, preventing race conditions.

- **Stream Mutex**: `ImageStreamIO` uses mutexes to ensure that metadata and pixel data are not corrupted when multiple processes attempt to write or resize a stream simultaneously.
- **Buffer Locking**: When reading or writing to a stream, internal locks ensure data consistency.

---

# 3. Coordination with PROCESSINFO

The `PROCESSINFO` structure provides high-level functions that abstract the underlying synchronization:

- `processinfo_loopstart()`: Initializes synchronization state for a loop.
- `processinfo_loopstep()`: Wait for a trigger (often a semaphore) to start the next iteration.
- `processinfo_exec_start()`: Marks the beginning of the computation block, potentially locking resources.
- `processinfo_exec_end()`: Marks the end of computation, releasing locks and posting semaphores to notify downstream processes.

---

# 4. Monitoring Synchronization

You can monitor semaphores and process activity using:

- `milk-streamCTRL`: Shows stream activity and semaphore counts.
- `milk-shmimmon <streamname>`: Provides a real-time view of stream metadata, including semaphore status.
- `milk-procinfo`: Lists active processes and their current synchronization state.
