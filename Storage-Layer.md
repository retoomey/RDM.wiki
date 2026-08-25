# Storage Layer (`rdmstorepq`)

The `rdmstorepq` module implements the `IProductStore` interface, providing a high-performance, memory-mapped storage engine for RDM. It serves as the physical storage layer for the product queue, ensuring that data can be written, indexed, and retrieved safely across multiple concurrent processes.

## Memory Mapping and I/O

Data is written to disk using dynamic memory mapping, abstracted by the `RegionManager` and `MappedRegion` classes. The engine supports multiple mapping strategies to optimize for different environments:
*   **`FlatMmapMapper`**: Maps the entire product queue into memory at once.
*   **`ChunkedMmapMapper`**: Maps smaller, discrete chunks of the file as needed, utilizing `fgrow` to expand the file.
*   **`FileRegionMapper`**: Bypasses `mmap` entirely in favor of standard `pread` and `pwrite` calls.

## Internal Data Structures

The product queue is not just a flat file; it contains a sophisticated `IndexLayer` to track allocations, arrival times, and signatures.
*   **`RegionList`**: Tracks allocated and free memory regions within the queue to manage fragmentation and space.
*   **`TimeQueue`**: Organizes products strictly by their arrival time, allowing chronological traversal.
*   **`SignatureIndex`**: A hash table that indexes products by their MD5 signature, enabling rapid deduplication and exact-match lookups.
*   **`FreeBlock`**: An internal allocator that utilizes a skip-list architecture to rapidly assign available file blocks to incoming products.

## Concurrency and Transaction Safety

Because multiple `rdmd` and `lpqact` processes interact with the queue simultaneously, strict concurrency controls are enforced.
*   **Locking Mechanisms**: The `PqLocks` component utilizes both POSIX file locks (`fd_lock`) and POSIX thread mutexes (`pthread_mutex_t`) to ensure thread-safe and process-safe access to the control regions.
*   **RAII Transactions**: The `QueueEntry` class provides transaction-like semantics for data ingestion. A writer must explicitly `commit()` a payload; if the process crashes or fails before completion, the `QueueEntry` destructor automatically triggers a `rollback()` to prevent queue corruption.

## Data Retrieval

Products are extracted from the queue using the `QueueCursor`.
*   The cursor leverages the `TimeQueue` to sequence through products either forwards or backwards in time.
*   It supports filtering on-the-fly, utilizing the `ProdClass` to only return products that match specific `FeedType` and regular expression constraints.
