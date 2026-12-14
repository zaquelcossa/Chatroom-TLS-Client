\# Chatroom TLS Client



A Rust-based chatroom client that connects to the TLS-enabled chatroom server.



\## GUI Client (Primary)



The GUI client provides a graphical interface for connecting to the chatroom and sending messages.



To run the GUI client:



```bash

cargo run --bin gui\_client

```



\## Command-Line Client (Debugging)



The command-line client (`client.rs`) is included as an alternative for debugging and testing.



If the GUI client (`gui\_client.rs`) is not working correctly, run the command-line client to check whether the connection and messaging functionality work independently of the GUI.



To run the command-line client:



```bash

cargo run --bin client

```



Both clients use TLS to communicate securely with the chatroom server.



\## Requirements



\- Rust and Cargo

\- A running TLS chatroom server

\- The server's public certificate (`certs/cert.pem`) in the client project



