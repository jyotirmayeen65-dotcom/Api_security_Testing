# API Security Testing Report

## Executive Summary

This report presents the results of an API Security Assessment conducted on a **legal demo e-commerce REST API**. The objective was to identify authentication, authorization, and abuse-related vulnerabilities aligned with the **OWASP API Security Top 10 (2023)**.

The assessment uncovered critical security weaknesses, including **Broken Object Level Authorization (BOLA)**, **Missing Authentication**, and **Rate Limiting Bypass**. These issues expose the application to unauthorized data access, account compromise, fraud, and regulatory non-compliance.

All testing was performed in authorized environments using industry-standard tools and methodologies.

---

## API Architecture Overview

- **Application Type:** E-commerce REST API  
- **API Style:** RESTful, JSON-based communication  
- **Authentication Mechanism:** Token-based (JWT)  

**Core Functionalities:**
- User authentication  
- Order management  
- Product listing  

**Base URL:**
```
https://automationexercise.com/api/
```

---

## Testing Methodology

- **Testing Approach:** Black-box API testing  

**Tools Used:**
- Postman  
- Burp Suite  

**Techniques Applied:**
- Object ID manipulation  
- Authentication bypass testing  
- Authorization validation  
- Request replay and tampering  
- Abuse and rate-limit testing  

> All tests were conducted strictly on legal demo environments.

---

## Findings & Vulnerability Details

---

## 🔴 Finding 1: Broken Object Level Authorization (BOLA)

### OWASP API Mapping
- **API1:2023 – Broken Object Level Authorization**

### Target API
- **Source:** AutomationExercise – E-commerce Demo API  
- **Functionality:** User & Order Management  

### Vulnerability Description

**Explanation:**  
The API allows an authenticated user to access another user’s order details by modifying the `order_id` parameter.

**Technical Explanation:**  
The backend does not verify whether the requested order object belongs to the authenticated user, resulting in unauthorized data exposure.

### Step-by-Step Testing Methodology
1. Login as a normal user using Postman  
2. Capture a legitimate order detail request  
3. Modify the `order_id` parameter  
4. Replay the request via Postman or Burp Suite  
5. Observe access to unauthorized order data  

### API Request (Authorized Access)
```http
GET /api/orderDetail/5
Authorization: Bearer <valid_user_token>
Accept: application/json
```

```json
{
  "order_id": 5,
  "user_email": "user1@test.com",
  "product": "Blue T-shirt",
  "price": "500",
  "address": "Mumbai"
}
```

### Modified API Request (BOLA Exploit)
```http
GET /api/orderDetail/4
Authorization: Bearer <same_user_token>
Accept: application/json
```

```json
{
  "order_id": 4,
  "user_email": "victim@test.com",
  "product": "Jeans",
  "price": "1200",
  "address": "Delhi"
}
```

### Proof of Concept (PoC)
- **Attacker Action:** Changes `order_id` from `5 → 4`  
- **Result:** Access to another customer’s personal and order data  

### Business Impact
- Exposure of PII and order history  
- Customer trust erosion  
- Regulatory violations (GDPR, PCI-DSS)  
- Enables fraud and social engineering  

### Severity
**Critical**

### Remediation
- Enforce ownership validation on every object access  
- Bind orders strictly to authenticated user IDs  
- Reject mismatched user–object relationships  
- Log and monitor authorization failures  

---

## 🔴 Finding 2: Missing Authentication on Sensitive Endpoints

### OWASP API Mapping
- **API2:2023 – Broken Authentication**

### Target API
- **Source:** AutomationExercise API  
- **Affected Endpoints:** Orders & Products  

### Vulnerability Description

**Explanation:**  
Sensitive API endpoints return data without requiring authentication.

**Technical Explanation:**  
Authentication middleware is missing or improperly configured, allowing unauthenticated access to protected resources.

### Step-by-Step Testing Methodology
1. Identify sensitive endpoint  
2. Remove Authorization header  
3. Send request via Postman  
4. Analyze response  

### API Request (Unauthenticated)
```http
GET /api/orders
Accept: application/json
```

```json
{
  "orders": [
    {
      "order_id": 1,
      "email": "user1@test.com",
      "total": "2500"
    },
    {
      "order_id": 2,
      "email": "user2@test.com",
      "total": "3200"
    }
  ]
}
```

### Proof of Concept (PoC)
- **Attacker Action:** Sends request without login or token  
- **Result:** Entire order dataset publicly accessible  

### Business Impact
- Public exposure of sensitive data  
- Mass data scraping  
- Competitive intelligence leakage  
- Legal and compliance risks  

### Severity
**High**

### Remediation
- Enforce authentication on all non-public endpoints  
- Implement a default-deny access model  
- Validate JWT/session tokens on every request  
- Add automated authentication tests  

---

## 🟠 Finding 3: Rate Limiting Bypass

### OWASP API Mapping
- **API4:2023 – Unrestricted Resource Consumption**

### Target API
- **Source:** AutomationExercise  
- **Endpoint:** Login API  

### Vulnerability Description

**Explanation:**  
The login endpoint allows unlimited authentication attempts, enabling brute-force attacks.

**Technical Explanation:**  
No rate limiting, throttling, or abuse detection is implemented per IP or user account.

### Step-by-Step Testing Methodology
1. Identify login endpoint  
2. Send multiple rapid requests  
3. Monitor responses  
4. Check for blocking or delay  

### API Request
```http
POST /api/verifyLogin
Content-Type: application/json
```

```json
{
  "email": "user@test.com",
  "password": "wrongpassword"
}
```

### Attack Simulation
- 500+ requests per minute  
- Same IP address  
- No CAPTCHA  
- No blocking or throttling  

```json
{
  "responseCode": 404,
  "message": "User not found!"
}
```

### Proof of Concept (PoC)
- **Attacker Action:** Performs credential stuffing  
- **Result:** Unlimited login attempts allowed  

### Business Impact
- Account compromise  
- Service degradation  
- Infrastructure abuse  
- Financial losses  

### Severity
**Medium**

### Remediation
- Apply rate limiting per IP and account  
- Introduce CAPTCHA after failed attempts  
- Implement exponential backoff  
- Monitor failed login patterns  

---

## Risk Matrix & CVSS Scoring

| Vulnerability | Severity | CVSS |
|--------------|----------|------|
| BOLA | Critical | 9.1 |
| Missing Authentication | High | 8.2 |
| Rate Limiting Bypass | Medium | 6.5 |

---

## Remediation Roadmap

- **Immediate:** Fix authorization and authentication controls  
- **Short-term:** Implement rate limiting and monitoring  
- **Long-term:** Integrate API security testing into SDLC  

---

## Conclusion

The assessment identified high-impact API security vulnerabilities commonly exploited in real-world attacks. Addressing these findings will significantly reduce the risk of data breaches, fraud, and service disruption.
