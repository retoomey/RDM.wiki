# Core Engine (`rdmcore`)

The `rdmcore` module is the heart of the RDM system. It houses the primary C++ abstractions, manages process lifecycles, enforces security, and serves as the connective tissue between the networking and storage layers. By shifting away from legacy C-style programming, `rdmcore` eliminates runtime errors through strict object-oriented design.

## Data Abstractions & Type Safety

RDM replaces brittle bitmasks and raw structs with robust C++ classes.

*   **`FeedType`**: Encapsulates data feed classifications, allowing for safe bitwise arithmetic and string parsing.
*   **`Timestamp`**: A precision time wrapper that replaces raw `timeval` manipulation, supporting sub-second arithmetic and comparisons.
*   **`Signature`**: Handles cryptographic MD5 hashing of product payloads using OpenSSL.
*   **`ProdClass` & `ProdInfo`**: Groups the metadata (e.g., arrival time, sequence number, origin, and size) required to route and track distinct data products.

## Interface-Driven Architecture

To ensure the core engine remains scalable and agnostic to underlying protocols, `rdmcore` defines strict interfaces.

*   **`IProductStore` & `IProductSerializer`**: Abstract the physical storage and serialization mechanisms, allowing the `rdmstorepq` implementation to plug in dynamically.
*   **`IServer` & `IClient`**: Abstract the network communication layer, paving the way for future protocol integrations beyond legacy RPC.

## Security & Process Management

`rdmcore` heavily utilizes modern OS-level integrations to maintain system stability.

*   **`PrivilegeManager`**: Enforces port-binding policies and safely sheds root privileges when running on unprivileged network ports.
*   **`ProcessManager` & `SignalManager`**: Tracks child process lifecycles (such as dynamically spawned decoders) and manages POSIX signal handling (e.g., `SIGHUP`, `SIGTERM`) safely.
*   **`AclManager`**: Enforces access control, validating upstream and downstream network connections against the configuration rules.

## State & Topology Tracking

The engine maintains a continuous awareness of the broader data-sharing topology.

*   **`ULDB` (Upstream LDM Database)**: Tracks active feeder and notifier connections using memory-mapped POSIX shared memory.
*   **`AutoShifter`**: Intelligently toggles between primary and alternate upstream connections based on product acceptance heuristics and latency.
