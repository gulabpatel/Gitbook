---
description: >-
  This page defines the security architecture and the protocols required for the
  secure operation of the chatbot engine. All components must strictly adhere to
  this security contract.
---

# Authentication and Security

### Layered Security Architecture

Our chatbot uses a layered security model to ensure only authorized websites can access it. The system validates every request through a strict chain of trust:

* Domain Whitelisting: Only approved websites can load and use the chatbot.
* Request Validation: Only authorized requests reach our backend services.
* Token Integrity: All tokens are cryptographically validated.
* Impersonation Protection: No external system can impersonate the chatbot or call protected APIs.

The model also prevents abuse through API rate limiting, ensuring fair usage and protecting the platform from spam, brute-force attempts, and automated attacks.

***

### 1. Session Authentication Mechanism

The chatbot engine uses a secure, token-based mechanism similar to the OAuth 2.0 client credentials flow to establish a trust relationship between the client's browser, server-side middleware, and the chatbot engine. The OAuth process is handled securely by the backend.

***

### 2. Token Generation

The chatbot frontend initiates a session by calling the Token Generation Endpoint. This endpoint returns:

* A short-lived OAuth access token generated via our platform service account.
* An Issuer (iss) value that uniquely identifies our platform.

***

### 3. Token Validation

Every chatbot interaction is routed through the Token Validation Endpoint. This endpoint performs the following layered checks:

* 3.1 Origin validation: Confirms the request originated from a whitelisted client domain.
* 3.2 Issuer validation: Ensures the token claims to be from our platform.
* 3.3 OAuth token validation: The access token is checked against the auth servers to confirm it is unexpired and signed by our specific service account.

### **4. Webhook Authentication (Chatbot engine → Backend)**

The chatbot engine sends a long-lived verification token with every webhook call.\
We validate this token to ensure the request originates from our chatbot engine only.

### **5 Backend (Chatbot engine Authentication)**

Our backend authenticates using chatbot-native credentials when calling the chatbot engine, ensuring only authorized systems interact with it.

### **6 Rate Limiting**

To protect the system from abuse and ensure optimal performance, we enforce request rate limits per client domain. Rate limiting protects the platform from automated high-volume traffic, brute-force attempts, spam, and accidental UI loops.

***

### Client Action

> **Client Action:** Provide the domain(s) where the chatbot will be used so we can whitelist them, and embed the chatbot script snippet provided by our team.
