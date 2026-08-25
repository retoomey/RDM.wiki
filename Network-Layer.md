# Network Layer (`rdmnetsunrpc`)

The `rdmnetsunrpc` module implements the networking interfaces (`IServer` and `IClient`) defined by the core engine. It utilizes Transport Independent RPC (TI-RPC) to maintain strict protocol compatibility with legacy LDM networks while keeping the underlying transport mechanisms decoupled from RDM's core business logic.

## RPC Protocol Dispatching

Incoming network requests are routed through the `SunRpcDispatcher`, which translates raw RPC calls into safe C++ objects and forwards them to the `IServiceHandler`. It supports several classic LDM procedures:

*   **`HEREIS`**: Used for transmitting smaller products. The dispatcher decodes the incoming product and payload into a temporary scratchpad buffer before passing it to the handler.
*   **`COMINGSOON` & `BLKDATA`**: Used for transmitting larger products. The `COMINGSOON` procedure alerts the server to reserve space for a large payload, followed by sequential `BLKDATA` calls containing the fragmented data.
*   **`NOTIFICATION`**: Handles the transmission of `ProdInfo` metadata without the accompanying payload, typically used in `NOTIFYME` feed subscriptions.
*   **`FEEDME` & `HIYA`**: Manages the negotiation of data feeds and connection initialization between clients and servers.

## Cross-Platform Serialization

To ensure products can be safely transmitted across systems with varying endianness or architectures, RDM employs the `SunRpcSerializer`. 

*   **XDR Encoding**: The serializer implements the `IProductSerializer` interface to encode and decode `Product` and `ProdInfo` structures using the eXternal Data Representation (XDR) standard.
*   **Signature Updates**: It provides methods to safely update the MD5 signature of an encoded payload directly within the raw buffer.

## Server Management

The `SunRpcServer` encapsulates the listening and connection-handling lifecycle. 

*   It manages the underlying server socket, binding to the configured IP address and port (defaulting to 388).
*   It tracks connections and enforces the `MAX_CLIENTS` limit, handing off validated requests to the currently active `IServiceHandler`.
