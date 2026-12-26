---
title: CIA Triad
description: Confidentiality, Integrity, and Availability with practical real-world security examples.
publishedAt: 2026-12-24
---

> For more details, quizzes, demos, and illustrations, visit the [website version](https://www.akkal.com.np/docs/cybersecurity/module-01/cia-triad).

# CIA Triad in Cybersecurity

## 1. Introduction

The **CIA Triad** is a fundamental security model in cybersecurity. It represents three core principles that help organizations protect their information and systems.

CIA stands for:

1. **Confidentiality**
2. **Integrity**
3. **Availability**

The main goal of the CIA Triad is to ensure that information remains private, accurate, and accessible to authorized users whenever needed.

It is used when designing, developing, testing, and maintaining secure systems.

---

## 2. Confidentiality (C)

### Definition

Confidentiality means ensuring that sensitive information is accessible only to authorized individuals, systems, or organizations.

In simple words, confidential information must not be exposed to unauthorized people.

### Real-world example: Online Banking

Imagine you have an account at a bank.

- You can log in and view your account balance.
- Another customer cannot access your account information.
- Your password and personal information should remain private.
- An unauthorized person should not be able to read your banking transactions.

If an attacker steals customer information from the bank's database, confidentiality has been compromised.

### How to protect confidentiality

- **Encryption:** Converts readable information into an unreadable format without the appropriate key.
- **Authentication:** Verifies the identity of a user.
- **Authorization:** Determines what an authenticated user is allowed to access.
- **Multi-Factor Authentication (MFA):** Requires additional verification beyond a password.
- **Access Control:** Restricts access to sensitive resources.

### Common attacks affecting confidentiality

- Phishing
- Credential theft
- Data breaches
- Eavesdropping
- Unauthorized access
- Social engineering

### Example from software development

Suppose you are developing a Node.js application.

You have an API endpoint:

`GET /api/users/123/profile`

A logged-in user requests another user's private profile.

If your backend does not verify whether the requesting user has permission to access that profile, an attacker might access someone else's private information.

This is an example of a Broken Access Control vulnerability that threatens confidentiality.

---

## 3. Integrity (I)

### Definition

Integrity means ensuring that information remains accurate, consistent, and trustworthy throughout its lifecycle.

Information should only be modified by authorized users or processes.

In simple words, nobody should be able to modify your data without permission.

### Real-world example: Online Banking Transaction

Imagine you transfer NPR 1,000 to your friend.

The transaction information contains:

- Sender: You
- Receiver: Your friend
- Amount: NPR 1,000

An attacker intercepts or manipulates the transaction and changes the amount to NPR 10,000.

The transaction data has been modified without authorization.

Integrity has been compromised.

### How to protect integrity

- **Hashing:** Generates a fixed-length digest that can help detect changes in data.
- **Digital Signatures:** Help verify the authenticity and integrity of signed information.
- **Checksums:** Help detect accidental changes or corruption.
- **Access Control:** Prevents unauthorized modifications.
- **Audit Logs:** Record changes and help identify suspicious activity.
- **Database Constraints:** Help maintain valid and consistent database records.

### Common attacks affecting integrity

- SQL Injection
- Unauthorized data modification
- Man-in-the-Middle attacks
- File tampering
- Malware modifying system files

### Example from software development

Suppose you have an e-commerce application.

A customer places an order for a product worth NPR 5,000.

Your backend receives the order and calculates the payment amount.

If an attacker can manipulate the price from the client side and your backend trusts that modified value, the attacker might purchase the product for NPR 500.

This is an integrity problem because the transaction data was manipulated.

**Important:** Never trust sensitive values received from the client. Validate and calculate them on the server.

---

## 4. Availability (A)

### Definition

Availability means ensuring that systems, applications, and information remain accessible to authorized users whenever they need them.

In simple words, your system should be working when legitimate users want to use it.

### Real-world example: Online Banking

Imagine you want to transfer money using your banking application.

However, the application is unavailable.

You cannot:

- Check your account balance.
- Transfer money.
- Make payments.
- Access your transaction history.

Even if your information is private and accurate, the service is not available.

Availability has been compromised.

### How to protect availability

- **Backups:** Keep copies of important information to recover from data loss.
- **Load Balancing:** Distribute incoming traffic across multiple servers.
- **Redundancy:** Maintain backup systems and infrastructure.
- **Disaster Recovery:** Prepare procedures to restore services after major failures.
- **DDoS Protection:** Protect services against distributed denial-of-service attacks.
- **Monitoring:** Detect failures and performance problems.
- **Rate Limiting:** Restrict excessive requests to protect system resources.

### Common attacks affecting availability

- Distributed Denial-of-Service (DDoS)
- Ransomware
- Resource exhaustion
- Network disruption
- Destructive malware

### Example from software development

Imagine your application normally handles 1,000 requests per minute.

An attacker sends an extremely large volume of requests to your server.

Your server becomes overloaded and legitimate users cannot access the application.

This is an example of a Denial-of-Service attack.

Availability has been compromised.

---

## 5. CIA Triad Comparison

| Principle | Main Goal | Example of Violation |
|---|---|---|
| Confidentiality | Keep information private | Stealing customer passwords |
| Integrity | Keep information accurate | Changing a bank transaction |
| Availability | Keep systems accessible | Taking a website offline |

### Easy way to remember

- Confidentiality = Privacy
- Integrity = Accuracy
- Availability = Accessibility

---

## 6. Real-World Scenario: E-commerce Application

Imagine you are developing an e-commerce platform like Amazon.

Your application stores:

- Customer information
- Passwords
- Product information
- Orders
- Payment transactions
- Shipping details

Let's understand how the CIA Triad applies.

### Confidentiality

An attacker gains access to your customer database and steals email addresses, passwords, and personal information.

**Security objective:** Prevent unauthorized access to customer information.

### Integrity

An attacker modifies an order's price or changes the shipping address without authorization.

**Security objective:** Ensure that order and transaction information remains accurate.

### Availability

An attacker launches a DDoS attack against your application, making it inaccessible to customers.

**Security objective:** Ensure legitimate customers can continue using the application.

---

## 7. Important Cybersecurity Concepts

| Term | Meaning |
|---|---|
| Encryption | Protects information by transforming it into ciphertext. |
| Hashing | Generates a fixed-length digest from data. |
| Authentication | Verifies who you are. |
| Authorization | Determines what you can access. |
| MFA | Uses multiple verification factors. |
| DDoS | Attempts to make a service unavailable through excessive traffic from multiple sources. |
| Access Control | Controls who can access or modify resources. |
| Digital Signature | Helps verify authenticity and integrity. |

---

## 8. Key Takeaways

1. CIA Triad is a foundational model of information security.
2. Confidentiality protects sensitive information from unauthorized access.
3. Integrity protects information from unauthorized modification.
4. Availability ensures that systems remain accessible to legitimate users.
5. Security mechanisms such as encryption, authentication, hashing, backups, and monitoring help protect CIA principles.
6. A single security incident can affect multiple CIA principles simultaneously.

---

## 9. Self-Assessment Questions

Try answering these questions without looking at the notes.

1. What is the CIA Triad?
2. What is the difference between authentication and authorization?
3. How does encryption help protect confidentiality?
4. How can hashing help detect data modification?
5. What is a DDoS attack?
6. How can an attacker compromise the integrity of a banking application?
7. Can one cyberattack affect all three CIA principles? Explain with an example.
8. Why is availability important for an online banking system?

---

## 10. Quiz Questions & Answers

### 1. Customer Data Theft from a Bank

**Question:** An attacker downloads 50,000 customers' personal information from a bank's database without permission. Which security principle is primarily affected?

**Correct Answer: B. Confidentiality**

**Explanation:** Confidentiality ensures that sensitive information is accessible only to authorized individuals. Since the attacker accessed and stole private customer information, confidentiality was compromised.

**Key takeaway:** Unauthorized access or disclosure of sensitive information = **Confidentiality breach**.

---

### 2. Unauthorized Modification of a Bank Transaction

**Question:** A customer transfers NPR 1,000, but an attacker changes the transaction amount to NPR 10,000 without authorization. Which security principle is affected?

**Correct Answer: C. Integrity**

**Explanation:** Integrity ensures that information remains accurate, consistent, and unaltered without proper authorization. The attacker modified the transaction amount, making the information incorrect.

**Key takeaway:** Unauthorized modification or tampering with data = **Integrity breach**.

---

### 3. DDoS Attack on an E-commerce Website

**Question:** An attacker launches a Distributed Denial-of-Service (DDoS) attack against an e-commerce website. The website becomes inaccessible to legitimate customers. Which security principle is affected?

**Correct Answer: C. Availability**

**Explanation:** Availability ensures that systems, services, and information remain accessible to authorized users whenever needed. A DDoS attack overwhelms the website with traffic, preventing legitimate users from accessing it.

**Key takeaway:** Making a system or service unavailable = **Availability breach**.

---

### 4. Ransomware Attack on a Hospital

**Question:** A hospital experiences a ransomware attack. Patient records become encrypted, and doctors cannot access them during emergencies. Which security principle is primarily affected?

**Correct Answer: C. Availability**

**Explanation:** Availability is affected because doctors cannot access important patient records when they need them.

However, ransomware can also affect:
- **Integrity:** If attackers modify, corrupt, or destroy patient records.
- **Confidentiality:** If attackers steal and expose patient information.

**Key takeaway:** When legitimate users cannot access necessary information, availability is compromised.

---

### 5. Insider Threat – Employee Stealing Customer Data

**Question:** An employee with legitimate access to a bank's database secretly reads customer records and sells them to an external organization. The employee does not modify or delete any information. Which security principle is primarily affected?

**Correct Answer: C. Confidentiality**

**Explanation:** Although the employee has legitimate access to the database, sharing confidential customer information with an unauthorized external organization violates confidentiality.

This is an example of an **Insider Threat** — a security threat originating from someone within an organization who has legitimate access or privileges.

**Key takeaway:** Even authorized users can violate confidentiality by improperly disclosing sensitive information.

---

### Final Revision – CIA Triad

| Security Principle | What it protects | Common example |
|---|---|---|
| Confidentiality | Privacy of information | Customer data theft |
| Integrity | Accuracy of information | Unauthorized transaction modification |
| Availability | Accessibility of systems/data | DDoS attack |

### Important Concepts Learned

- **Data Breach:** Unauthorized access to or disclosure of sensitive information.
- **DDoS:** An attack that disrupts a service by overwhelming it with traffic.
- **Ransomware:** Malware that encrypts or blocks access to data, often demanding payment.
- **Insider Threat:** A security threat originating from someone inside an organization.
- **Data Tampering:** Unauthorized modification of information.

---

## Remember This!

- Unauthorized disclosure → **Confidentiality**
- Unauthorized modification → **Integrity**
- Service disruption → **Availability**

