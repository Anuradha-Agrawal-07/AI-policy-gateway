# 🔐 Privacy-First AI Policy Gateway


**FastAPI · MongoDB · Ollama · Llama3 · Policy Engine · RBAC · Audit Logs**

---

## 📌 Overview

This project implements a **privacy-first AI policy gateway** for Large Language Models (LLMs).  
It enforces deterministic policy rules and sanitizes sensitive user data **before any LLM inference**, ensuring privacy, governance, and auditability by design.

Instead of forwarding raw user input directly to an LLM, the gateway applies **rule-based masking and redaction**, resolves policy priority, and forwards **only sanitized text** to the model.

The system is designed as an **API-first gateway**, acting as the enforcement boundary between client applications and LLM inference.
.

---

## 🚨 Problem Statement

Most LLM-based applications:
- Forward raw user input directly to models
- Expose emails, phone numbers, and other PII
- Lack policy enforcement and audit trails
- Provide no administrative control over data handling

This creates serious **privacy, compliance, and security risks**.

---

## ✅ Solution

A **policy-driven LLM middleware** that:

1. Applies rule-based masking and redaction  
2. Resolves rule priority deterministically  
3. Supports admin-managed rule versioning  
4. Uses soft deletion instead of hard deletes  
5. Enforces role-based access control (RBAC)  
6. Sends only sanitized text to the LLM  
7. Audits all sensitive operations  

---

## 🏗 Architecture

```
Client Request
   ↓
JWT Authentication (User / Admin)
   ↓
FastAPI Middleware
   ↓
Rule Engine
   ├─ Admin Rules (highest priority)
   └─ Default Rules (baseline protection)
   ↓
Sanitization Layer (mask / redact)
   ↓
Controlled Prompt
   ↓
Local LLM (Ollama - Llama3)
   ↓
Safe Response
```
The gateway serves as the single entry point for all LLM-bound requests, enforcing policies and sanitization before inference.


---

## 🔑 Role-Based Access Control (RBAC)

### 👤 User
- Register and authenticate
- Submit text for processing
- Receive sanitized LLM responses
- Cannot create, update, or delete rules

### 🛠 Admin
- Create sanitization rules
- Update existing rules (versioned)
- Soft delete rules (deactivate)
- Control rule priority
- All admin actions are audited

Authorization is enforced using **JWT-based role checks**.

---

## ⚖ Rule Priority Strategy

Rules follow a **hierarchical priority model**.

### Priority Order (Highest → Lowest)

1. **Admin Rules**
2. **Default Rules**

### Behavior

- Default rules provide baseline protection
- Admin rules always override default rules
- Rules are evaluated in descending priority order
- The first matching rule is applied deterministically

This ensures customization without weakening core protections.

---

## 🧬 Rule Versioning & Soft Deletion

### Rule Versioning

- Each rule maintains a `version` field (`1, 2, 3, …`)
- When a rule is updated:
  - The current active version is marked `active: false`
  - A new version is created with updated configuration
- Only **one active version** exists per rule at a time

### Soft Delete (`active` Flag)

- Rules are **never hard-deleted**
- Soft deletion is implemented by setting:
  ```json
  "active": false
  ```
- Only `active: true` rules are applied during processing
- Inactive rules remain stored for:
  - Audit
  - History
  - Compliance
  - Debugging

This guarantees **traceability and rollback safety**.

---

## 🛠 Admin Rule Lifecycle

Admins manage rules entirely through secure APIs:

- **Create Rule**  
  Creates a new rule with assigned priority, version, and `active: true`

- **Update Rule**  
  Deactivates the current version and creates a new version

- **Soft Delete Rule**  
  Deactivates a rule by setting `active: false` (no hard deletion)

All admin actions are authenticated, authorized, and audited.

---

## 🔐 Privacy-First Processing

- Raw user input **never reaches the LLM**
- Sensitive data is masked or redacted before inference
- Prompt constraints prevent expansion of masked values
- Only sanitized text is sent to the model

---

## 🧾 Audit Logging

Audit logs are generated for:

- User registration
- User login
- Admin rule creation
- Rule updates
- Rule deactivation (soft delete)
- LLM request processing

Each audit entry records:
- Action
- Endpoint
- User role
- Timestamp
- Metadata (model, provider, etc.)

---

## 🤖 LLM Integration

- **Runtime:** Ollama (local)
- **Model:** Llama3
- **No cloud APIs**
- **No API keys**
- **No external data exposure**

Only sanitized text is sent to the LLM via a controlled prompt.

---

## 🔒 API Security & Access Model


### Public Endpoints
- `/register`
- `/login`
- `/token`
- `/default_rules`
- `/effective_rules`
- `/simulate`

### Protected Endpoints (JWT Required)
- `/add_admin_rule` (Admin only)
- `/process_text`
- `/process_and_ask_llm`

Endpoints that process sensitive data or modify system state are protected.

---

## 🧪 Example Flow

**Input**
```
"My email is test.user@gmail.com and phone is 9876543210. Summarize this."
```

**Sanitized Prompt**
```
"My email is te*******@gmail.com and phone is 98******10. Summarize this."
```

**LLM Response**
```
"The user shared contact information and requested a summary."
```

---

## 🛠 Technology Stack

- **Backend:** FastAPI (Python)
- **Database:** MongoDB
- **Authentication:** JWT
- **LLM Runtime:** Ollama
- **Model:** Llama3
- **Security:** RBAC + policy engine
- **Logging:** Custom audit logs

---

## ❓ Why No Frontend?

This project models a **real backend middleware service**:
- API-first design
- Intended for integration with other systems
- Demonstrated via OpenAPI (Swagger)

A frontend is intentionally omitted.

---

## 🎯 Use Cases

- Secure AI chat systems
- Enterprise LLM gateways
- Privacy-aware AI products
- Regulated environments handling PII

---

## 📌 Status

✔ Fully functional  
✔ End-to-end tested  
✔ Privacy-safe  
✔ Production-style backend architecture  

---

## 🚫 Why the Implementation Is Not Public

The core implementation is intentionally kept private due to the security-sensitive nature of policy logic, rule evaluation, and data-handling mechanisms.

This repository documents the system design, architecture, and behavior without exposing enforcement logic that would be unsafe to publish.


### Final Note

This project focuses on **backend correctness, security, and system design**, reflecting how real-world AI middleware is built.
