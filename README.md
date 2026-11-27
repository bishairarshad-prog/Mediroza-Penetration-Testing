
# Mediroza Web Security Assessment

### Web Application Penetration Testing Project

## Project Overview
This project presents a security assessment of the Mediroza Hospital web application. The purpose was to identify security weaknesses, examine their potential impact, and provide suitable remediation measures.

## Assessment Objectives
- Identify exposed web directories.
- Evaluate authentication security.
- Examine encrypted PDF file protection.
- Analyse information disclosure risks.
- Recommend security improvements.

## Testing Methodology
The assessment was performed in four stages:

1. Information Gathering
2. Authentication and File Security Testing
3. Data Exposure Analysis
4. Risk Evaluation and Remediation

## Tools and Technologies
- Kali Linux
- Python
- cURL
- Browser Developer Tools
- PyPDF2
- pikepdf
- SecLists

## Security Findings

The assessment covered the following security issues:

- Public Directory Exposure
- Patient Portal Authentication Weakness
- Weak PDF Password Protection
- PDF Metadata Information Disclosure
- Exposed Database Backup
- Verbose Database Error Messages

## Risk Assessment
Each identified issue was evaluated according to its potential impact and exploitation possibility.

## Recommendations
- Disable public directory indexing.
- Implement prepared SQL statements.
- Enforce strong passwords.
- Protect confidential backup files.
- Disable detailed database errors.
- Apply proper access controls.

## Project Documentation
The complete assessment report is available in the repository as a PDF file.

## Disclaimer
This project was conducted for educational purposes on an authorised CTF training target.

## Author
Cybersecurity Student
