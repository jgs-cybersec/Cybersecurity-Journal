# Phishing Prevention

### Objectives

- Understand core email security controls (SPF, DKIM, DMARC, S/MIME)

- Analyze SMTP network traffic and email content

- Explore anti-phishing protection measures

### SPF (Sender Policy Framework)

Dmarcian===> a platform dedicated to helping organizations protect email domains from phishing.

- Sender Policy Framework (SPF) is used to authenticate the sender of an email. 

- With an SPF record in place, Internet Service Providers can verify that a mail server is authorized to send email for a specific domain. 

- An SPF record is a DNS TXT record containing a list of the IP addresses that are allowed to send email on behalf of your domain.

#### Workflow

<img width="1100" height="552" alt="image" src="https://github.com/user-attachments/assets/15e4017d-b37f-425a-8a69-2326b36dbd77" />

The delivery of the email depends on the SPF verification result- <img width="1052" height="347" alt="image" src="https://github.com/user-attachments/assets/9877f009-bdc5-48b9-8043-5d6b44571e96" />

### DKIM(Domain Key Identified Mail)

- Used for the authentication of an email that’s being sent.
- A DKIM record exists in the DNS, but it is more complex than SPF. .
- DKIM’s advantage is that it can survive forwarding, which makes it superior to SPF and a foundation for securing your email.

#### workflow

<img width="1095" height="595" alt="image" src="https://github.com/user-attachments/assets/8a430ef4-1f95-4400-bde5-5f98df73f905" />

When an email is sent, the sending mail server uses a private key to add a digital signature to the email. The receiving server retrieves the public key from the domain's DKIM record to verify that the message truly came from the domain. If the signature matches, the email is authentic; otherwise, it may be flagged or rejected.

### DMARC(Domain-Based Message Authentication, Reporting, and Conformance)

- DMARC ensures the sender's domain matches the domains verified by SPF and DKIM. This concept is called Alignment.
- If the alignment fails, DMARC instructs the recipient server on how to handle the email based on a policy specified in the record.

#### DMARC Record

`v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com`

- `v=DMARC1`: The version of DMARC (required)
- `p=quarantine` : The DMARC policy (quarantine = move to the spam folder)
- `rua=mailto`:postmaster@website.com An optional tag. In this case, aggregate reports will be sent to the email specified

all emails that fail the DMARC check will be rejected based on the `p=reject` policy tag.

### S/MIME(secure/Multipurpose Internet Mail Extensions)

- A standard protocol for sending digitally signed and encrypted messages.
- It is based on public key cryptography, where the private key is never shared and the public key can be distributed openly. 

The two main components and security features of S/MIME are:
1. Digital Signature: The sender signs the message with their private key, the recepient verifies the sender's identity using the sender's public key.

This security feature provides:

- Authentication: Confirms the sender's identity through their digital certificate
- Non-repudiation: Ensures the sender cannot deny sending the message
- Data Integrity: Detects any changes to the message after it's signed

2. Encryption: The sender encrypts the message using the recipient's public key, allowing only the recipient to decrypt it with their private key.

 This security feature provides:

- Confidentiality: Keeps the content private and readable only by the intended recipient


#### S/MIME Example

<img width="1137" height="367" alt="image" src="https://github.com/user-attachments/assets/c4321aa3-897a-4d62-a0f9-8f45b3ec64a0" />

### Technical Defenses

Modern email systems employ various technical controls to help detect and block phishing messages before they reach users.

- Email Filtering: Provides filtering based on IP and domain reputation, allowing for blocking or quarantining of suspicious messages.

- Secure Email Gateways (SEGs): Scan messages to detect impersonation attempts, spoofing, and other phishing techniques that other filters might miss.

- Link Rewriting: Replaces suspicious or unknown URLs with safe, redirected ones, giving the system time to scan and verify the link.

- Sandboxing: Isolates and tests suspicious links or attachments in a secure, virtual environment to check for malicious behavior.
