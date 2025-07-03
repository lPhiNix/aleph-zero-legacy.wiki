# Architecture and General Operation of the Application

This section describes the architecture and general operation of Aleph-Zero, organized into three main blocks: **Frontend**, **Backend**, and **Database**.

The application implements a hybrid authentication and authorization system and is designed to evolve into a fully **stateless** architecture in future versions.

---

## 3.1 General Structure

![Editor _ Mermaid Chart-2025-06-15-124051](https://github.com/user-attachments/assets/fd09fd87-35ef-42af-ac9a-a1791ed9300f)

The application is composed of the following blocks:

- **Frontend**:  
  Developed with [React + Vite](https://vite.dev/guide/), the frontend is a [SPA (Single Page Application)](https://en.wikipedia.org/wiki/Single-page_application) that communicates with the backend via HTTP requests, offering a smooth user experience without page reloads.

- **Backend**:  
  Built on [Spring Boot](https://spring.io/projects/spring-boot) and Java 21, the backend is organized into several modules:
    - **Authentication and Authorization**:  
      Based on [Spring Authorization Server](https://spring.io/projects/spring-authorization-server) for token issuance and [Spring Resource Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html) for token validation.
    - **Spring Security**:  
      Defines the filters and security rules that each request must comply with to be accepted.
    - **Template Engine**:  
      Uses [Thymeleaf](https://www.thymeleaf.org/) to render login and registration forms for the [OIDC](https://openid.net/developers/how-connect-works/) authentication system.
    - **Evaluation Engine**:  
      Implemented with [Symja (MathEclipse)](https://github.com/axkr/symja_android_library), responsible for interpreting and calculating symbolic mathematical expressions.
    - **RESTful API**:  
      Facilitates secure and structured communication with the frontend, exposing protected endpoints for CRUD and mathematical evaluation functionalities.

- **Database**:  
  Uses **MySQL** as the database management system to store users, histories, and other persistent data.

---

## 3.2 Frontend

The frontend is an SPA developed with **React** and **Vite**, focused on providing a modern, fast, and responsive user experience.

- **Dynamic Interface**: All operations (login, expression management, graph visualization, history, etc.) are performed without reloading the page.
- **Secure Communication**: All interaction with the backend is done through authenticated HTTP requests using access tokens.
- **Session Management**: The frontend manages the user's lifecycle, storing the access token in `sessionStorage` and handling automatic redirections according to authentication status.

---

## 3.3 Backend

The backend revolves around a RESTful API that exposes multiple functionalities through well-defined and authentication-protected endpoints.

### REST API

- Manages CRUD operations (create, read, update, delete) for users, histories, and mathematical expressions.
- Allows symbolic and numerical evaluation of expressions, delegating calculations to the Symja engine.
- All endpoints, except those necessary for Thymeleaf forms and the Authorization Server, require a valid **access token**.

#### Main Endpoints

##### `"/api/v1/math/history"`

Manages the user's mathematical expressions history, allowing to:

- Add new entries to the history.
- Retrieve summaries and complete details of all stored functions.
- Obtain information about a specific entry.

All these operations require authentication: the backend gets the authenticated user from the **security context** (via the access token) to query the database and perform the requested operation.

##### Evaluation Engine `("/api/v1/math/evaluation")`

Allows for the evaluation of mathematical expressions sent from the frontend. The Symja engine processes the expression and returns the symbolic, numeric, or graphical result, as appropriate. This endpoint is also protected and only accepts authenticated requests.

![Editor _ Mermaid Chart-2025-06-17-221825](https://github.com/user-attachments/assets/c9eb6c44-fd48-46ea-b542-97e397622dfa)

##### Template Engine `(/login)` and `(/register)`

The login and registration forms are served via **Thymeleaf**, enabling a traditional and secure login experience. This approach prevents sensitive data from being exposed directly to the client during the authentication flow.

---

## 3.4 Authorization and Authentication System

Aleph-Zero implements a hybrid system that combines **JWT Tokens** and **HTTP sessions** to manage security and access.

### Original Goal: Stateless Architecture

The authentication architecture was designed to be fully **stateless**, meaning the backend does not store any session, which facilitates horizontal scalability and security:

- The standard **OAuth2 + OIDC** flow is used with the **Authorization Code + PKCE** mode.
- All session management is delegated to the client (SPA), using only **JWTs** or secure cookies.
- No HTTP session is stored on the server.

### Current Implementation: HTTP Sessions + JWT

For practical and time reasons, the current version keeps part of the state in the backend, adopting an intermediate approach:

- The backend maintains an **HTTP session** using standard **Spring Security** capabilities after login.
- After authentication, the backend issues a **JWT access token** that the frontend stores in `sessionStorage` and attaches to all protected requests.
- **Spring Resource Server** validates the tokens in each request and extracts the authenticated user information from the JWT, not from the HTTP session.

This hybrid system combines the robustness of tokens with the simplicity of sessions and lays the foundation for migrating to a fully **stateless** system in the future.

---

### Authorization Flow

The application uses the **PKCE Authorization Code** flow (Proof Key for Code Exchange + OAuth 2.0 Authorization Code) for maximum security and SPA compatibility. The process is as follows:

![Editor _ Mermaid Chart-2025-06-15-123057](https://github.com/user-attachments/assets/35d6b397-2eda-4814-917b-91d2543cda7b)

1. The client (SPA) generates a random `"code verifier"`.
2. It computes the hash (e.g., SHA-256) and sends it as a `"code challenge"` when requesting authorization.
3. The user is redirected to the authorization server with the "code challenge".
4. After authenticating, the authorization server delivers an authorization code to the client.
5. The client exchanges that code for an access token, also sending the `"code verifier"`.
6. The authorization server verifies that the `"code verifier"` matches the original challenge and issues the token.

**Advantages:**
- **Maximum security**: the PKCE flow protects against authorization code interception attacks (man-in-the-middle).
- **Ideal for SPA**: does not require storing secrets in the browser.

#### Authorization flow from the page

The authentication process in the application works as follows:

1. The user accesses a protected route or the main page without being authenticated.
2. The SPA automatically redirects to `/login` (upon receiving a 401).
3. The authorization URL (`/oauth2/authorize?...`) is constructed with the OIDC PKCE flow parameters.
4. The browser is redirected to the backend, where the Thymeleaf login or registration form is presented.
5. After authenticating, the backend establishes the HTTP session, issues the JWT access token, and the frontend saves it in `sessionStorage`.

#### Backend Function

- **Spring Authorization Server**: issues the access token during login and manages the HTTP session.
- **Spring Resource Server** + **Spring Security**: validate the token on each request and authorize access to protected resources.