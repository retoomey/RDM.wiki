# Configuration and Registry

RDM utilizes a bifurcated configuration model. Persistent system variables are managed by an XML-backed Registry, while network routing and downstream processing logic are defined in standard text-based configuration files.

## The Registry (`rregutil`)
The Registry is an XML-backed engine that stores persistent system parameters.
*   **Purpose:** Replaces hardcoded defaults with dynamic, persistent state parameters.
*   **Management:** Modified exclusively via the `rregutil` binary (e.g., `rregutil -s "value" /key`).
*   **Common Keys:** Stores critical variables such as `QUEUE_PATH`, `LDMD_CONFIG_PATH`, `IP_ADDR`, `PORT`, and `MAX_CLIENTS`.

## Daemon Configuration (`ldmd.conf`)
Parsed by `ConfParser`, this is the primary configuration file for the `rdmd` server daemon. It dictates network access control and child process execution.
*   **ALLOW Rules:** Defines which downstream clients can request data, matching by `FeedType` and host/product regular expressions.
*   **ACCEPT Rules:** Defines which upstream servers are permitted to send data to this node.
*   **REQUEST Rules:** Configures RDM to actively connect to an upstream host and request specific feed types and patterns.
*   **EXEC Rules:** Instructs the daemon to spawn and manage child processes (e.g., launching `lpqact` with specific arguments via the `Wordexp` tokenizer).
*   **INCLUDE:** Allows splitting large configurations across multiple files.

## Action Configuration (`pqact.conf`)
Parsed by `PqactParser`, this file controls the `lpqact` utility. It dictates the action taken when a product matching a specific `FeedType` and regular expression arrives in the queue.
*   **FILE / STDIOFILE:** Writes the product payload to disk. Supports dynamic path generation using regex capture groups, sequences, and timestamp metadata.
*   **PIPE:** Pipes the product payload to the standard input of an external decoder or script.
*   **EXEC:** Executes an external command without piping the data, often passing product metadata as arguments.
