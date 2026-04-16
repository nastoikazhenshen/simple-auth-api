# Explanation — Login Flow

## How login works

The login process involves three components: the **User** (browser/client),
the **Web Server** (Spring Boot REST API), and the **Database** (PostgreSQL/MySQL).

1. The user submits a JSON body `{ "username": "...", "password": "..." }`
   via `POST /login` to the Web Server.
2. The Web Server queries the Database for a row matching the given username.
3. The Database returns the stored user record (including the **BCrypt** password hash)
   or `null` if the user does not exist.
4. The Web Server runs `BCrypt.checkpw(inputPassword, storedHash)` locally —
   the plain-text password **never** touches the database.
5. If validation passes, the server generates a **JWT** (JSON Web Token) and
   returns it with `HTTP 200 OK`. The client stores the token and sends it in
   the `Authorization: Bearer <token>` header on every subsequent request.

## What happens on success

- Status `200 OK` is returned with a signed JWT token and an `expiresIn` field.
- The client stores the token (localStorage or HttpOnly cookie).
- All protected endpoints accept this token without another database round-trip.

## What happens on failure

- If the username is not found **or** the password hash does not match,
  the server returns `401 Unauthorized` with `{ "error": "Invalid credentials" }`.
- The same generic message is used for both cases to prevent **user enumeration**
  (an attacker cannot tell whether the username exists or the password was wrong).