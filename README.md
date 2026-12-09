# Automated-Phishing-Investigation-SOAR
Automated SOC phishing alert investigation using Splunk, Shuffle SOAR, AbuseIPDB, VirusTotal, Python-based risk classification and Jira incident management.
# Automated Phishing Email Investigation using SOAR

## Project Overview

This project demonstrates a SOC automation workflow for investigating simulated phishing email alerts, enriching indicators of compromise (IOCs), classifying security risks and automatically creating incident tickets.

The project integrates Splunk Enterprise with Shuffle SOAR, AbuseIPDB, VirusTotal and Jira to demonstrate automated alert investigation and incident management in a simulated Security Operations Center (SOC) environment.

## Project Objectives

- Generate simulated email security alerts using Splunk SPL.
- Integrate SIEM and SOAR platforms using webhooks.
- Extract IP addresses from incoming security alerts.
- Automate threat intelligence enrichment using REST APIs.
- Implement Python-based risk classification.
- Automatically create prioritized incident tickets in Jira.
- Preserve investigation details for SOC analyst review.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise | SIEM and simulated alert generation |
| Shuffle SOAR | Security workflow automation |
| AbuseIPDB | IP reputation and threat intelligence |
| VirusTotal | Domain reputation analysis |
| Jira | Incident management and ticketing |
| Thunderbird | Sample email collection |
| Gmail | Original email header collection |
| Python | Input normalization and risk classification |
| REST APIs and JSON | Communication between security tools |

## Project Architecture

Sample Email → Splunk → Webhook → Shuffle SOAR → IP Extraction → AbuseIPDB → VirusTotal → Risk Classification → Jira Incident Creation

Email metadata is manually supplied to Splunk for controlled testing. The subsequent investigation and ticket creation processes are automated.

![SOAR Workflow](screenshots/04-soar-workflow.webp)

## Implementation

### 1. Email Sample Collection

A recruitment-themed email was selected as a sample for testing the automated investigation workflow.

Email metadata included the sender address, sender domain, mail server IP address, subject and email authentication results.

![Email Sample](screenshots/01-email-sample.webp)

### 2. Email Header Collection

Original email headers were collected to identify the sending infrastructure and SPF, DKIM and DMARC authentication results.

The original message showed successful authentication. A simulated DMARC failure was introduced in the Splunk test data to demonstrate an email authentication-failure scenario.

![Email Headers](screenshots/02-email-headers.webp)

### 3. Splunk Alert Generation

A simulated email security event was generated using the Splunk SPL makeresults command.

The search produced structured fields containing the sender, domain, IP address, subject, SPF, DKIM and DMARC values.

![Splunk Test Alert](screenshots/03-splunk-test-alert.webp)

### 4. Splunk and Shuffle Integration

A Splunk webhook alert action was configured to send security alert information to Shuffle SOAR using an HTTP POST request with a JSON payload.

![Webhook Configuration](screenshots/14-splunk-webhook.webp)

### 5. Alert Reception

Shuffle received the Splunk alert payload containing email metadata and the associated mail server IP address.

![Webhook Payload](screenshots/05-webhook-payload.webp)

### 6. Input Normalization

A Python-based normalization action extracted the IP address from the incoming alert for subsequent threat intelligence checks.

![IP Extraction](screenshots/06-ip-extraction.webp)

### 7. AbuseIPDB Threat Intelligence

The extracted IP address was automatically submitted to the AbuseIPDB API.

The workflow retrieved:

- Abuse confidence score
- Total abuse reports
- Internet service provider
- Country code
- Usage type
- IP-associated domain

The API returned HTTP status 200, confirming successful data retrieval.

![AbuseIPDB Enrichment](screenshots/07-abuseipdb-enrichment.webp)

### 8. VirusTotal Domain Investigation

The IP-associated domain returned by AbuseIPDB was investigated using the VirusTotal API.

The workflow retrieved malicious, suspicious, harmless and undetected analysis statistics.

![VirusTotal Enrichment](screenshots/08-virustotal-enrichment.webp)

### 9. Automated Risk Classification

A Python-based risk classification mechanism was implemented using AbuseIPDB confidence scores and VirusTotal detection results.

| Risk Level | Classification Condition |
|---|---|
| High | At least one malicious detection or abuse confidence score of 75 or higher |
| Medium | If not High, at least one suspicious detection or abuse confidence score of 25 or higher |
| Low | No malicious or suspicious detections and abuse confidence score below 25 |
| Unknown | Missing or invalid threat intelligence values |

These thresholds are custom rules designed for this laboratory project.

![Risk Classification](screenshots/09-risk-classification.webp)

### 10. Automated Jira Incident Creation

The investigation results were automatically submitted to Jira using its REST API.

Each incident ticket included available email metadata, IP reputation information, threat intelligence findings and risk classification.

HTTP status 201 confirmed successful incident creation.

![Jira API Response](screenshots/10-jira-api-success.webp)

### 11. Incident Management

Multiple test indicators were investigated to demonstrate High, Medium and Low priority incident creation.

The generated incidents remained available for further SOC analyst review.

![Incident Dashboard](screenshots/11-incident-dashboard.webp)

### 12. High-Risk Investigation Example

A standalone IP investigation demonstrated automated High-priority classification based on threat intelligence results.

![High Risk Incident](screenshots/12-high-risk-incident.webp)

## End-to-End Testing

The complete integration was tested using a recruitment-themed sample email with manually prepared Splunk alert data.

| Parameter | Observed Result |
|---|---|
| Original sender domain | workindia.info |
| Mail server IP | 54.240.11.129 |
| IP-associated domain | amazon.com |
| ISP | Amazon Web Services |
| Abuse confidence score | 1 |
| Total abuse reports | 2 |
| VirusTotal malicious detections | 0 |
| VirusTotal suspicious detections | 0 |
| VirusTotal harmless detections | 59 |
| Automated risk classification | Low |
| Jira incident ID | SOC-103 |
| Incident creation | Successful |

![End-to-End Investigation](screenshots/13-end-to-end-incident.webp)

The test demonstrated successful transmission of alert data from Splunk to Shuffle, automated threat intelligence enrichment, risk classification and Jira ticket creation.

A Low classification represents the outcome of the configured reputation-based rules and does not establish that the original email is safe.

## Skills Demonstrated

- SIEM and SOAR integration
- Security alert processing
- Splunk SPL
- Webhook configuration
- JSON payload handling
- REST API integration
- IOC enrichment
- Threat intelligence analysis
- Python-based security automation
- Risk classification
- Security incident ticketing
- Workflow troubleshooting

## Project Limitations

- Email metadata is manually supplied to Splunk rather than automatically ingested from a mailbox.
- The Splunk search generates test events and is not a production phishing detection rule.
- VirusTotal checks the IP-associated domain rather than independently investigating the original sender domain.
- Risk classification currently relies on reputation scores and does not incorporate email authentication results.
- Automated containment, attachment analysis and full manual phishing investigation are outside the current project scope.
- Final incident disposition requires analyst review.

## Future Improvements

- Automated email ingestion and header extraction.
- Authentication-failure detection using actual email logs.
- Independent sender domain and URL reputation checks.
- SPF, DKIM and DMARC-based risk scoring.
- API failure handling and duplicate incident prevention.
- Analyst-approved incident response actions.

## Conclusion

This project demonstrates how SIEM, SOAR, threat intelligence services and incident management platforms can be integrated to automate repetitive SOC investigation tasks.

The implemented workflow successfully processes simulated security alerts, enriches indicators, assigns risk levels and creates incident tickets for analyst review.

## Disclaimer

This project was developed for educational purposes in a controlled SOC laboratory environment. Test indicators and reputation results do not constitute definitive evidence of malicious activity. Sensitive credentials and private infrastructure information are excluded from the public repository.
