# Technical Concepts in Email Security

## 1. Email Header Analysis

Email headers contain information about the sender, recipients, mail servers and authentication results.

Important fields include:
- From
- Reply-To
- Return-Path
- Received
- Message-ID
- Authentication-Results

Analysts examine these fields to identify inconsistencies and suspicious sending patterns.

## 2. Email Authentication

### SPF
Sender Policy Framework checks whether the sending server is authorized to send email for a domain.

### DKIM
DomainKeys Identified Mail uses a digital signature to help verify that an email's signed content is associated with the signing domain and has not been altered.

### DMARC
Domain-based Message Authentication, Reporting and Conformance builds on SPF and DKIM and defines how receiving systems should handle authentication failures.

Passing authentication does not automatically mean an email is trustworthy.

## 3. Indicators of Compromise (IOCs)

IOCs are observable artifacts that may indicate malicious activity.

Examples:
- Suspicious URLs
- Domains
- IP addresses
- File hashes
- Email addresses

IOCs should be evaluated using context, reputation and supporting evidence.

## 4. URL and Domain Investigation

Analysts examine:
- Domain age and registration information
- DNS records
- Subdomains and URL paths
- Redirect behaviour
- Reputation intelligence
- Lookalike domains and brand impersonation

A legitimate domain can also be abused by attackers.

## 5. SSL/TLS Certificate Analysis

Digital certificates help establish encrypted connections and authenticate a domain under the certificate authority's validation process.

Useful certificate attributes include:
- Issuer
- Subject
- Subject Alternative Names (SANs)
- Validity period
- Serial number
- Certificate chain

A valid certificate confirms neither the legitimacy of the website's content nor the trustworthiness of its operator.

## 6. Attachment Security

Email attachments can contain malicious scripts, executables or documents.

ClamAV is an antivirus engine that can scan supported files for known malware signatures and other detectable threats.

A clean scan is not proof that a file is harmless.

## 7. Threat Intelligence

Threat intelligence sources provide information about potentially malicious indicators.

Analysts may use reputation services to investigate URLs, domains, IP addresses and file hashes.

Results must be interpreted carefully because different providers have different coverage and detection methods.

## 8. Risk Assessment

A security assessment should consider multiple pieces of evidence.

Analysts should distinguish:
- Observed evidence
- Risk indicators
- Confidence in findings
- Missing or unavailable information

No single indicator should determine the final verdict without context.
