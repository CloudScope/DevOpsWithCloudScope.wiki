Certainly! Below is a textual representation of the OSI model along with a brief explanation of each layer. For a visual diagram, imagine a stacked diagram with each layer labeled from bottom to top.

### OSI Model Diagram:

```
+----------------------+
|    Application       | (Layer 7)
|----------------------|
|    Presentation      | (Layer 6)
|----------------------|
|    Session           | (Layer 5)
|----------------------|
|    Transport         | (Layer 4)
|----------------------|
|    Network           | (Layer 3)
|----------------------|
|    Data Link         | (Layer 2)
|----------------------|
|    Physical          | (Layer 1)
+----------------------+
```

### Descriptions:

1. **Physical Layer (Layer 1):**
   - **Description:** Handles the transmission of raw data bits over a physical medium. It involves the hardware technologies and the actual connections (e.g., cables, switches).
   - **Examples:** Ethernet cables, fiber optics.

2. **Data Link Layer (Layer 2):**
   - **Description:** Responsible for node-to-node data transfer and error detection/correction at the physical layer. It uses MAC addresses to identify devices on the same network segment.
   - **Examples:** Ethernet, Wi-Fi, switches.

3. **Network Layer (Layer 3):**
   - **Description:** Manages logical addressing and routing of data packets between devices across networks. It ensures data is sent from the source to the destination.
   - **Examples:** IP addresses, routers, routing protocols.

4. **Transport Layer (Layer 4):**
   - **Description:** Provides end-to-end communication services for applications. It handles data segmentation, reassembly, and error recovery, ensuring reliable data transfer.
   - **Examples:** TCP (reliable), UDP (best-effort).

5. **Session Layer (Layer 5):**
   - **Description:** Manages sessions or connections between applications. It establishes, maintains, and terminates connections.
   - **Examples:** APIs, session management protocols.

6. **Presentation Layer (Layer 6):**
   - **Description:** Translates and formats data for the application layer. It handles data encryption, compression, and translation between different data formats.
   - **Examples:** Encryption (SSL/TLS), data translation.

7. **Application Layer (Layer 7):**
   - **Description:** Provides network services directly to end-user applications. It is where network applications and protocols reside.
   - **Examples:** HTTP, FTP, SMTP, DNS.

### Key Concepts:

- **Encapsulation:** As data passes down from Layer 7 to Layer 1, each layer adds its own header (or trailer) to the data, encapsulating it.
- **Decapsulation:** As data ascends from Layer 1 to Layer 7, headers (or trailers) are removed, and the data is processed according to each layer’s function.

This model helps in understanding and designing network communication systems by breaking down complex processes into manageable, distinct functions.