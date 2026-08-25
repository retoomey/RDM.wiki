# RDM System Binaries

This document describes the core executables comprising the RDM (Reliable Data Movement) system. The tools are divided into three main categories: Daemon & Networking, Product Queue Operations, and System Utilities.

## Core Daemon & Networking

These binaries handle the primary server operations, socket brokering, and network transmissions.

*   **`rdmd`**: The main server daemon (engine) that manages configuration parsing, process spawning, and continuous data routing.
*   **`rdmbroker`**: The socket-handling process spawned dynamically by `rdmd` to manage individual incoming and outgoing network connections.
*   **`rdmping`**: A diagnostic tool used to ping a remote server to determine if it is active and responding to requests.
*   **`rdmsend`**: A client application that pushes data files directly to a remote server.
*   **`rdmcat`**: A network utility used to request and catalog specific data products over the network.

## Product Queue Management

The `lpq*` prefix denotes tools interacting directly with the shared-memory product queue.

*   **`lpqcreate`**: Creates and allocates the product queue file with specified size and product slots.
*   **`lpqinsert`**: Manually inserts a local file into the product queue.
*   **`lpqact`**: Reads products from the queue and executes configured actions (e.g., `FILE`, `PIPE`, `EXEC`) based on pattern matching.
*   **`lpqcat`**: Extracts existing products from the queue to standard output and verifies MD5 signatures.
*   **`lpqcheck`**: Inspects and reports the status of the product queue's writer-counter.
*   **`lpqmon`**: Monitors the queue, providing active metrics on usage, age, and capacity.
*   **`lpqsend`**: Pushes queued products from the local product queue to a remote server.
*   **`lpqutil`**: An interactive command-line utility for deeply inspecting and managing the product queue's state.

## Configuration & State Utilities

These utilities manage the persistent state, connection history, and local configuration.

*   **`rregutil`**: The registry configuration utility used to read, write, or delete persistent system parameters (e.g., hostnames, ports, and toggle flags).
*   **`ruldbutil`**: Inspects or deletes the Upstream LDM Database (ULDB), which tracks active feeder and notifier connections.