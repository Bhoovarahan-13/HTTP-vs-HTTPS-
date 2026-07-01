# HTTP vs HTTPS

## What is HTTP?

**HTTP (HyperText Transfer Protocol)** is a protocol used to transfer data between a web browser and a web server. It does **not encrypt** the data being transmitted, making it vulnerable to attackers.

- Default Port: **80**
- URL starts with: `http://`
- Data is sent in plain text.

Example:
```
http://example.com
```

---

## What is HTTPS?

**HTTPS (HyperText Transfer Protocol Secure)** is the secure version of HTTP. It uses **SSL/TLS encryption** to protect data exchanged between the client and the server.

- Default Port: **443**
- URL starts with: `https://`
- Data is encrypted before transmission.

Example:
```
https://example.com
```

---

# HTTP vs HTTPS Comparison

| Feature | HTTP | HTTPS |
|---------|------|--------|
| Full Form | HyperText Transfer Protocol | HyperText Transfer Protocol Secure |
| Security | Not Secure | Secure |
| Encryption | No | Yes (SSL/TLS) |
| Default Port | 80 | 443 |
| URL Prefix | `http://` | `https://` |
| SSL Certificate | Not Required | Required |
| Data Protection | Plain Text | Encrypted |
| Authentication | No | Yes |
| SEO Ranking | Lower | Better |
| Performance | Slightly Faster (no encryption) | Slightly Slower due to encryption (minimal difference today) |
| Recommended | No | Yes |

---

# How HTTP Works

```text
Browser
   │
   │ Request (Plain Text)
   ▼
Web Server
   │
   │ Response (Plain Text)
   ▼
Browser
```

Anyone intercepting the connection can read or modify the data.

---

# How HTTPS Works

```text
Browser
   │
   │ Encrypted Request
   ▼
SSL/TLS
   ▼
Web Server
   │
   │ Encrypted Response
   ▼
Browser
```

Even if someone intercepts the data, they cannot read it without the encryption keys.

---

# Advantages of HTTP

- Simple to implement
- Faster because there is no encryption
- Less computational overhead
- Suitable for public, non-sensitive content

### Disadvantages

- No encryption
- Vulnerable to hacking
- Susceptible to Man-in-the-Middle (MITM) attacks
- Data can be modified during transmission

---

# Advantages of HTTPS

- Encrypts all communication
- Protects usernames and passwords
- Ensures data integrity
- Authenticates the website
- Improves SEO ranking
- Builds user trust

### Disadvantages

- Requires an SSL/TLS certificate
- Slight encryption overhead (usually negligible)

---

# SSL/TLS

HTTPS uses **SSL (Secure Sockets Layer)** or **TLS (Transport Layer Security)** to:

- Encrypt data
- Verify the server's identity
- Maintain data integrity

TLS is the modern and more secure replacement for SSL.

---

# Example

### HTTP

```http
GET /login HTTP/1.1
Host: example.com
```

The username and password can potentially be intercepted.

### HTTPS

```https
GET /login HTTP/1.1
Host: example.com
```

The request is encrypted before being sent over the network.

---

# When to Use HTTP

- Local development
- Internal testing
- Public information where security is not a concern

---

# When to Use HTTPS

- Login pages
- Banking applications
- E-commerce websites
- Online payment systems
- Social media platforms
- APIs
- Any website handling personal or sensitive information

---

# Key Takeaways

- **HTTP** transfers data in plain text and is **not secure**.
- **HTTPS** encrypts data using **SSL/TLS**, making communication secure.
- HTTPS protects against data theft and tampering.
- Modern websites should always use **HTTPS**.
- Search engines and browsers favor HTTPS over HTTP.

---

# Interview Questions

### 1. What is the difference between HTTP and HTTPS?

HTTP transfers data in plain text, while HTTPS encrypts data using SSL/TLS for secure communication.

---

### 2. Which port does HTTP use?

**Port 80**

---

### 3. Which port does HTTPS use?

**Port 443**

---

### 4. Why is HTTPS more secure?

Because it encrypts data, authenticates the server, and prevents data tampering.

---

### 5. What is SSL/TLS?

SSL/TLS is a security protocol used to encrypt communication between a client and a server.

---

# Summary

| HTTP | HTTPS |
|------|--------|
| No Encryption | Encryption Enabled |
| Port 80 | Port 443 |
| Not Secure | Secure |
| No SSL/TLS | Uses SSL/TLS |
| Lower SEO | Better SEO |
| Vulnerable to attacks | Protected from attacks |
| Plain Text Communication | Encrypted Communication |
