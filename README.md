# Multi-Threaded File Server in C

This project is a multi-threaded, networked file server and client built entirely in C. It was developed as a project for a Linux Systems course.

The server uses **POSIX threads (pthreads)** and **Berkeley sockets** to handle multiple simultaneous client connections. It performs basic file operations (LIST, GET, PUT, DEL) within a sandboxed directory, using **mutexes** to ensure thread-safe file access.

The client is an interactive command-line interface (CLI) used to connect to and interact with the server.

---

## 🚀 Features

* **Multi-Threaded Server:** The server spawns a new `pthread` to handle each incoming client connection, allowing it to serve multiple clients simultaneously without blocking.
* **Thread-Safe File Operations:** All file system I/O (read, write, delete, list) is protected by a `pthread_mutex_t` to prevent race conditions.
* **Sandboxed Directory:** All file operations on the server are strictly confined to a `server_files/` directory to prevent directory traversal attacks.
* **Custom Application Protocol:** A simple 8-byte header-based protocol is used for all client-server communication.
* **Interactive Client CLI:** A user-friendly shell is provided to issue commands to the server.

### Commands Supported

* `list`: List all files currently on the server.
* `get <remote_file> <local_file>`: Download a file from the server to your local machine.
* `put <local_file> <remote_file>`: Upload a file from your local machine to the server.
* `del <remote_file>`: Delete a file from the server.
* `help`: Show the command menu.
* `quit`: Disconnect from the server and exit the client.

---

## 🛠️ Core Concepts Demonstrated

This project is a practical application of several key C and Linux programming concepts:

* **Networking (Sockets):** `socket()`, `bind()`, `listen()`, `accept()`, `connect()`, `send()`, `recv()`.
* **Concurrency (pthreads):** `pthread_create()`, `pthread_detach()`, `pthread_mutex_init()`, `pthread_mutex_lock()`, `pthread_mutex_unlock()`.
* **System I/O:** `fopen()`, `fread()`, `fwrite()`, `remove()`, `opendir()`, `readdir()`, `fstat()`.
* **Memory Management:** `malloc()`, `free()`, and careful handling of buffers and pointers.
* **Protocol Design:** Implementing a simple, byte-level application protocol.

---

## ⚙️ How to Compile and Run

You will need `gcc` and `make` (or just `gcc`) installed on a Linux-based system.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
    cd YOUR_REPO_NAME
    ```

2.  **Compile the Server and Client:**
    The server **must** be linked with the `pthread` library.
    ```bash
    # Compile the server
    gcc server.c -o server -pthread

    # Compile the client
    gcc client.c -o client
    ```

3.  **Run the Server:**
    In one terminal window, start the server. It will create the `server_files/` directory if it doesn't exist.
    ```bash
    ./server
    ```
    *Output:*
    ```
    Ensuring server directory 'server_files' exists.
    Server socket created.
    Bind successful on port 9001.
    Server listening for connections...
    ```

4.  **Run the Client:**
    In a *second* terminal window, connect to the server.
    ```bash
    ./client
    ```

### Example Session

```
$ ./client
Connected to file server at 127.0.0.1:9001
--- File Server Client ---
Commands:
  list                            - List files on server.
  get <remote_file> <local_file>  - Download a file.
  put <local_file> <remote_file>  - Upload a file.
  del <remote_file>               - Delete a file from server.
  help                            - Show this help message.
  quit                            - Exit the client.
---------------------------

fileserver> list
--- Server File List ---
(Directory is empty)
--------------------------

fileserver> put README.md readme_on_server.md
Uploading README.md as readme_on_server.md (2480 bytes)...
Server OK: Upload successful.

fileserver> list
--- Server File List ---
readme_on_server.md
--------------------------

fileserver> get readme_on_server.md local_copy.md
Downloading to local_copy.md (2480 bytes)...
Successfully downloaded local_copy.md.

fileserver> del readme_on_server.md
Server OK: File deleted successfully.

fileserver> quit
Disconnected from server.
```

---

## 📦 Protocol Overview

All communication is managed via a custom 8-byte header. This ensures that the receiver always knows exactly what command is being issued and how much data (if any) to expect afterward.

The header is defined by the following `struct`:

```c
/* #pragma pack(1) ensures no compiler padding is added,
    so the struct is a contiguous 8-byte block. */
#pragma pack(1)
typedef struct {
    char     command[4];    // e.g., "LIST", "GET ", "PUT ", "DEL "
    uint32_t payload_len;   // The number of bytes that follow this header
} ProtocolHeader;
#pragma pack(0)
```

### Message Flow Example: `PUT`

1.  **Client -> Server:**
    * **Header:** `{"PUT ", 1035}` (Payload is 1035 bytes)
    * **Payload:** `my_file.txt\0[...1024 bytes of file data...]`
    *(The payload consists of the filename, a `\0` separator, and the raw file data.)*

2.  **Server -> Client:**
    * **Header:** `{"OKAY", 18}`
    * **Payload:** `Upload successful.`
