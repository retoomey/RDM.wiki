# Managing the Product Queue

The Product Queue (PQ) is the central nervous system of RDM. It acts as a memory-mapped, thread-safe, and multi-process repository where incoming data products are stored before being dispatched to downstream clients or local decoders. 

RDM implements the queue via the `IProductStore` interface, utilizing robust POSIX locking and flexible memory mapping strategies (such as `FlatMmapMapper` and `ChunkedMmapMapper`) to ensure data integrity during high-concurrency operations.

## Creating and Sizing the Queue

Before starting the `rdmd` daemon, you must allocate the product queue using the `lpqcreate` utility.

*   **Basic Creation:** You must specify a maximum size using the `-s` flag (e.g., `500m` or `2g`). 
    ```bash
    lpqcreate -s 500m -q /path/to/ldm.pq
    ```
*   **Product Slots:** The queue allocates index space for a maximum number of products. If you do not specify the slot count using the `-S` flag, `lpqcreate` automatically calculates the limit assuming an average product size of 140,000 bytes. 
*   **Clobbering:** To overwrite an existing queue file during creation, pass the `-c` flag.
*   **Sparse Allocation:** For faster creation without pre-filling file blocks, use the `-f` flag.

## Monitoring Queue Health and Metrics

The queue actively tracks deep metrics, including high-water marks, maximum free space, and the Minimum Virtual Residence Time (MVRT).

*   **Interactive Inspection (`lpqutil`):** The `lpqutil` binary drops you into an interactive prompt to manage the queue. 
    *   Use the `stats` command to view the system page size, maximum bytes used, and maximum products held.
    *   Use the `watch` command to tail the queue and print metadata as new products arrive.
*   **Writer-Counter Check (`lpqcheck`):** RDM tracks the number of active writers to the queue to prevent corruption. You can check this status using `lpqcheck`. If the server crashes and leaves a stale writer count, you can forcefully reset it to zero using `lpqcheck -F`.

## Manual Extraction and Verification

Sometimes it is necessary to manually interact with the queue for debugging or data recovery.

*   **Sanity and MD5 Checks (`lpqcat`):** The `lpqcat` utility is used to extract products, but it doubles as a powerful diagnostic tool. 
    *   Run `lpqcat -s` to perform a structural sanity check on the queue.
    *   Run `lpqcat -c` to force a cryptographic verification, ensuring the stored payloads perfectly match their MD5 signatures.
*   **Manual Ingestion (`lpqinsert`):** To manually test routing rules without an upstream network connection, use `lpqinsert` to inject a local file directly into the queue.
