# Web & Backend Security Notes

## 1. Databases & Infrastructure
*   **Redis Database:** Used as a fast, in-memory data store (often for caching and sessions).
*   **Database Connection Limit:** Databases have a maximum limit on simultaneous connections. Exceeding this can crash the service.

## 2. Common Web Vulnerabilities & Testing
*   **XSS (Cross-Site Scripting) Attack:** Injecting malicious scripts into web pages viewed by other users.
*   **Endpoints & Postman:** A website IP/endpoint can be hit/tested using Postman to inspect backend responses.
*   **Browser Inspect Tool:** Used to inspect frontend/backend behavior, network requests, token expiry, and session data.

## 3. Authentication vs. Authorization
*   **How the browser knows who you are:** Managed via sessions or tokens.
*   **Authentication:** Verifying identity (who you are).
*   **Authorization:** Verifying permissions (what you are allowed to access).

## 4. JWT (JSON Web Tokens)
*   **Why is JWT used?** To create access tokens and refresh tokens.
*   **Access Token vs. Refresh Token:** Access tokens have short expiry; refresh tokens are used to generate new access tokens.

## 5. Third-Party Login ("Login with Google")
*   Creates a token on the third-party provider's side.
*   The request goes to their site, which checks the login details.
*   It creates a token on the server to authenticate and checks if the password is correct and matches.

## 6. Password Storage & Hashing
*   **Creator's Knowledge:** The creator knows the User ID, but does not know the actual password.
*   **Hashing:** The password is stored as `hash(algo + key)`.
*   The creator/backend only has the password hash, not the actual plaintext password.
*   **`check_password` Function:** Compares the hashed version of the entered password with the stored hash.
*   **Security Principle:** The hash is only useful for backend verification, not for the creator to view.
