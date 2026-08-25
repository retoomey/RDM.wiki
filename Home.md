# RDM (Remote Data Manager) Wiki

Welcome to the official documentation for **RDM**, the high-performance, object-oriented modernization of the classic Unidata LDM. Built in C++17, RDM proactively addresses technical debt by enforcing memory safety via RAII, modern threading primitives, and a decoupled plugin architecture. 

Use the directory below to navigate the system's documentation.

## 📖 Administrator Guide
Everything you need to configure, deploy, and manage an RDM node.

*   **[System Binaries](Link-to-Binaries-Page):** A complete glossary of the core networking daemons (e.g., `rdmd`) and queue manipulation tools (e.g., `lpqact`, `lpqmon`).
*   **[Configuration & Registry](Link-to-Config-Page):** How to define routing rules, manage access control lists (ACLs), and manipulate the XML-backed `RegistryEngine`.
*   **[Managing the Product Queue](Link-to-PQ-Page):** Best practices for sizing, monitoring, and clearing the memory-mapped product queue.

## 🏗️ Architecture & Plugins
Deep dives into RDM's decoupled, object-oriented design.

*   **[Core Engine (`rdmcore`)](Link-to-Core):** Understanding RDM's signal management, process tracking, and type-safe abstractions like `FeedType`, `Timestamp`, and `Signature`.
*   **[Storage Layer (`rdmstorepq`)](Link-to-Storage):** How RDM implements the `IProductStore` interface, utilizing safe locking wrappers and memory mapping strategies like `FileRegionMapper` and `ChunkedMmapMapper`.
*   **[Network Layer (`rdmnetsunrpc`)](Link-to-Network):** Details on the TI-RPC backed networking implementation handling `FEEDME`, `NOTIFYME`, and `HEREIS` protocols.

## 💻 Developer Guide
Resources for compiling, testing, and extending the RDM codebase.

*   **[Build System](Link-to-Build):** Granular details on CMake configurations, dependencies (like `libtirpc` and `spdlog`), and the `autogen.sh` workflow.
*   **[Testing Framework](Link-to-Testing):** Instructions for executing the CUnit test suite via `ctest` and running the multi-process integration scripts via `testall.sh`.
*   **[Contributing & Interfaces](Link-to-Contributing):** How to implement custom storage or networking protocols (e.g., ZeroMQ, gRPC) using RDM's `IServer` and `IClient` interfaces.
