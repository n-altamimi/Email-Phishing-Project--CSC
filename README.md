# Email Phishing Detection Workflow (n8n)

## Overview

A fully automated **email phishing detection workflow** built using **n8n**.  
The system monitors Gmail for new incoming emails and performs a full security evaluation including:

- Email metadata extraction  
- IP reputation check (AbuseIPDB)  
- Attachment scanning (VirusTotal)  
- Domain age + WHOIS inspection  
- LLM-based phishing classification via OpenRouter (You can use local LLM to Maintain the privacy)  
- Gmail auto-labeling for phishing detection  

This workflow is designed for security analysts, SOC automation, or personal email protection.
![WorkFlow](/images/Workflow.png)

## Features

###  Email Metadata Extraction
Extracts:
- From, Reply-To
- Subject
- Body (HTML + text)
- SPF / DKIM / DMARC
- Mail server IP
- URLs & Domains

###  IP Reputation (AbuseIPDB)
- Abuse score  
- Tor detection  
- Reporting history  

###  Attachment Hashing + VirusTotal Scan
- SHA-256 hashing  
- VirusTotal lookup  
- Malicious/Suspicious/Harmless counts  

###  Domain WHOIS Check (WhoisXML API)
- Creation date  
- Registrar info  
- Domain age  
- Flags **new domains (≤45 days)**  

###  AI Phishing Detection (OpenRouter)
Classifies using one of:
- `PHISHING_urgency`
- `PHISHING_impersonation`
- `PHISHING_greed`
- `PHISHING`

###  Gmail Auto‑Labeling
Automatically applies Gmail labels based on detection.

## Requirements

You need:

- **n8n** (self‑hosted, Docker, or cloud)
- **Gmail OAuth2 credential**
- **Gmail Labeling [as above](#ai-phishing-detection-openrouter)**
- **AbuseIPDB API key**
- **VirusTotal API key**
- **WhoisXML API key**
- **OpenRouter API key**

## Result 

![Gmail_inbox](/images/Gmail_Inbox.png)
