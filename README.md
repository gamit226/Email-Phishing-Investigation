Email Phishing Investigation – SOC L1 Project

1. Project Overview

This project demonstrates a practical email security investigation from a SOC Level 1 Analyst's perspective.

The objective is to understand how security analysts investigate suspicious emails by analysing email headers, authentication mechanisms, sender IP addresses, domains, and email content.

2. Objectives

- Understand email header analysis.
- Investigate sender IP addresses.
- Analyse sender domain information.
- Understand SPF, DKIM, and DMARC authentication.
- Perform IP and domain reputation checks.
- Identify potential phishing and social engineering indicators.
- Understand the SOC L1 incident investigation workflow.

3. Tools Used

Tool| Purpose
MXToolbox: Email header and authentication analysis
AbuseIPDB: IP reputation investigation
ICANN Lookup: Domain analysis 

4. Investigation Process

4.1 Email Header Analysis

Analysed the email header to identify:

- Sender and recipient information
- From and Return-Path
- Received headers
- Message-ID
- Authentication-Results

4.2 Email Authentication Analysis

Investigated the three major email authentication mechanisms:

- SPF (Sender Policy Framework)
- DKIM (DomainKeys Identified Mail)
- DMARC (Domain-based Message Authentication, Reporting and Conformance)

Results:

- SPF: [PASS/FAIL/NONE]
- DKIM: [PASS/FAIL/NONE]
- DMARC: [PASS/FAIL/NONE]

4.3 IP Address Investigation

Used IP investigation tools to examine the sending IP address.

- IP Address
- ISP / ASN
- Abuse Confidence Score
- Reputation

4.4 Sender Domain Investigation

Investigated the sender domain to understand its ownership, purpose, and reputation.

- Sender Domain
- Domain Provider
- Domain Type

4.5 Email Body Analysis

Reviewed the email content for potential phishing indicators:

- Suspicious language
- Urgency or threatening messages
- Requests for sensitive information
- Unexpected attachments
- Social engineering techniques

5. SOC L1 Investigation Workflow

A SOC L1 analyst may follow these steps when investigating a suspicious email:

1. Receive and validate the email alert.
2. Analyse email headers and authentication results.
3. Investigate sender IP and domain reputation.
4. Examine email body, URLs, and attachments.
5. Identify affected recipients and possible user interactions.
6. Recommend or perform containment actions according to the incident response playbook.
7. Escalate suspicious or confirmed incidents to SOC L2 when required.
8. Document evidence and investigation findings.

6. Incident Response Actions

If malicious indicators are confirmed:

- Quarantine or remove malicious emails.
- Block malicious sender domains and IPs through approved security controls.
- Investigate affected endpoints.
- Check for credential compromise.
- Escalate confirmed incidents to the incident response team.

7. Screenshots / Evidence

Investigation screenshots are available in the "Screenshots" folder.

8. Key Learnings

Through this project, I learned:

- How email headers work.
- How to investigate IP and domain reputation.
- How to identify potential phishing indicators.
- How SOC L1 analysts investigate and escalate email security incidents.

9. Conclusion

This project helped me understand the practical email investigation process and the role of a SOC L1 analyst in identifying, investigating, documenting, and responding to potential email-based threats.

Project Type: Self-created practical lab
Focus Area: SOC Operations | Email Security | Phishing Investigation
