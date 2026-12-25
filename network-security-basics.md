##firewall
A firewall is a network security system that monitors and filters incoming and outgoing network traffic based on predefined security rules.

## Common Ports & Protocols

* **22** — SSH (Secure Shell): Encrypted remote login and command execution.
* **80** — HTTP: Unencrypted web traffic.
* **443** — HTTPS: Encrypted web traffic using TLS.
* **53** — DNS: Translates domain names to IP addresses.
* **21** — FTP: File transfer (unencrypted, insecure).
* **3389** — RDP: Remote Desktop Protocol (Windows).

## TCP vs. UDP (Transport Layer - Layer 4)

* **TCP (Transmission Control Protocol):** Connection-oriented, reliable, ordered delivery. Uses a 3-way handshake (SYN, SYN-ACK, ACK). Used by HTTP/HTTPS, SSH, email.
* **UDP (User Datagram Protocol):** Connectionless, faster, unreliable (no guarantee of delivery). Used by DNS, video streaming, gaming, VoIP.

## Database Security Basics

* **Authentication vs. Authorization:** Authentication verifies *who* you are (e.g., username/password); Authorization determines *what* you are allowed to access.
* **Password Hashing:** Passwords should never be stored in plaintext. They are stored as irreversible hashes (e.g., bcrypt, SHA-256 with salt) and compared during login.
* **Least Privilege:** Database accounts should only have the minimum permissions required (e.g., a read-only user for reporting, not admin).
* **SQL Injection (SQLi):** An attack where malicious SQL statements are injected through unsanitized input fields to view or modify database data.
