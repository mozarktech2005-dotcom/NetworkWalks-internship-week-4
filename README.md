MEDIROZA HOSPITAL – AUTHORIZED PENETRATION TEST REPORT

Project: NetworkWalks – Week 04
Program: Cybersecurity at NetworkWalks
Engagement Type: Authorized Web Application Penetration Test
Target Organization: Mediroza Hospital
Location: South Africa
Target Domain: https://www.medirozahospital.com
Tester: Razak Moro
Classification: Confidential – Authorized Testing Only

---

AUTHORIZATION NOTICE

This penetration test was conducted under explicit authorization from the client. All testing activities were performed within the approved scope and for educational and security assessment purposes.

No real patient information was intentionally retained, distributed, or disclosed. This report documents the vulnerabilities identified, the testing techniques applied, their potential impact, and recommended remediation measures.

1. EXECUTIVE SUMMARY

This report presents the findings of an authorized penetration test conducted against the Mediroza Hospital web application as part of the NetworkWalks Week 04 cybersecurity project.

The assessment focused on identifying security weaknesses within the publicly accessible website, authentication mechanisms, patient portal, and downloadable medical documents.

The assessment followed a structured ethical hacking methodology:

1. Footprinting and Reconnaissance
2. Scanning and Enumeration
3. Vulnerability Identification
4. Exploitation and Validation
5. Post-Exploitation Assessment
6. Documentation and Reporting

Key Findings

No.| Vulnerability| Severity
1| Exposure of sensitive directories through Gobuster enumeration| High
2| Weak single-factor authentication on the Patient Portal| High
3| SQL Injection vulnerability in the login form| Critical
4| Weak password protection on PDF medical reports| High
5| Username enumeration through inconsistent login error messages| Medium

Overall Risk Rating: HIGH

The assessment identified multiple security weaknesses, including an SQL Injection vulnerability capable of bypassing authentication, exposed internal information, and insufficient protection of sensitive PDF documents.

If exploited by an unauthorized individual, these weaknesses could potentially compromise confidential organizational information and patient records.

2. SCOPE AND METHODOLOGY

2.1 Target Scope

Target Domain: https://www.medirozahospital.com

The assessment covered the following publicly accessible components:

- Hospital homepage
- Staff login portal
- Patient portal
- About section
- Contact information
- Doctors' information pages
- Discovered directories and downloadable documents

Testing was limited to the approved target and activities.

2.2 Tools and Technologies Used

Tool| Purpose
Kali Linux / Windows| Primary testing environments
WhatWeb| Web technology fingerprinting
DNSRecon| DNS enumeration
WHOIS| Domain registration information
Gobuster| Directory and file enumeration
cURL| HTTP requests and response inspection
WAFW00F| Web Application Firewall detection
nslookup| DNS resolution
Burp Suite| HTTP interception, request manipulation and vulnerability validation
ExifTool| Metadata extraction and analysis
NetworkWalks Hash Calculator| PDF hash extraction
NetworkWalks Password Cracker| Offline password recovery
John the Ripper| Dictionary-based password auditing
PDF Encryption Analyzer| PDF encryption strength analysis

3. DETAILED FINDINGS

3.1 Reconnaissance – Sensitive Directory Discovery Using Gobuster

During the reconnaissance phase, Gobuster was used to enumerate directories and files available on the target web server.

The objective was to identify directories that were not directly linked from the main website but might expose sensitive information.

Tool Used: Gobuster

Technique: Directory Enumeration

Command Used:

gobuster dir -u https://www.medirozahospital.com -w /usr/share/wordlists/dirb/common.txt

Observation:

The directory enumeration process identified several accessible paths, including:

- "/old"
- "/patient"
- "/staff"

Further investigation of the discovered "/old" directory revealed employee salary information and shareholder data presented in a database-like format.

The discovery demonstrated that sensitive organizational information was accessible through an exposed directory.

Security Impact:

- Exposure of internal organizational information.
- Potential disclosure of employee and shareholder records.
- Increased risk of targeted social engineering attacks.
- Possible violation of confidentiality requirements.

Severity: High

Recommendation:

Remove unnecessary directories from public access. Sensitive resources should be protected through proper authentication and authorization mechanisms. Directory listing should also be disabled where it is not required.

3.2 Authentication Weaknesses – Patient Portal

The Patient Portal relied on a single authentication factor consisting of a username and password.

No additional authentication mechanism was identified during the assessment.

Further testing revealed inconsistent login error messages that could allow an attacker to determine whether a username exists.

Observed Responses:

- Incorrect or unrecognized username: "Username not found."
- Recognized username with an incorrect password: "Invalid Username."

These differences provided information about the validity of user accounts.

Security Impact:

- Username enumeration.
- Increased effectiveness of targeted password attacks.
- Potential compromise of user accounts when combined with weak passwords.

Severity: High

Recommendation:

- Implement multi-factor authentication.
- Use generic authentication error messages.
- Introduce rate limiting and account lockout policies.
- Monitor repeated failed authentication attempts.

3.3 SQL Injection Vulnerability – Patient Portal Login

During the application security assessment, Burp Suite was used to intercept and inspect the Patient Portal login request.

The authentication process was tested for improper handling of user-supplied input.

A SQL Injection vulnerability was identified in the login mechanism.

Payload Observed During Testing:

admin'--

The application accepted the manipulated authentication input and allowed access without the expected password verification.

This demonstrated that the login process was vulnerable to SQL Injection.

The vulnerability could allow an attacker to bypass authentication and gain unauthorized access to protected application resources.

Patient reports were subsequently accessible through the compromised session and were downloaded as part of the authorized assessment.

Security Impact:

- Authentication bypass.
- Unauthorized access to patient reports.
- Potential exposure of confidential medical information.
- Possible compromise of other database records, depending on database permissions and application design.

Severity: Critical

Recommendation:

- Replace dynamically constructed SQL queries with parameterized queries or prepared statements.
- Validate and sanitize user input.
- Apply least-privilege permissions to database accounts.
- Implement secure error handling.
- Conduct source-code security reviews and retest the authentication functionality after remediation.

3.4 Weak Password-Protected PDF Medical Reports

During the assessment, several downloadable patient reports were identified as being protected by passwords.

The encryption protection was subsequently evaluated to determine whether the documents could resist common password-guessing techniques.

Tools Used:

- PDF Encryption Analyzer
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker
- John the Ripper

Testing Process:

1. The encryption properties of the PDF documents were examined using the PDF Encryption Analyzer.
2. Hashes were extracted from the protected documents using the NetworkWalks Hash Calculator.
3. The extracted hashes were saved in separate files, including "hash4.txt", "hash5.txt", and "hash6.txt".
4. The hashes were subjected to offline dictionary-based password auditing.
5. John the Ripper and the NetworkWalks Password Cracker were used to evaluate password strength.
6. Two PDF passwords were recovered relatively quickly.
7. The third document required another attempt using an expanded wordlist.

Observation:

The results demonstrated that some of the PDF documents were protected with passwords that could be recovered through dictionary-based attacks.

Security Impact:

- Unauthorized disclosure of confidential medical reports.
- Weak protection of sensitive downloadable documents.
- Increased risk of patient information exposure.

Severity: High

Recommendation:

- Use strong, randomly generated passwords for sensitive documents.
- Avoid predictable passwords and common dictionary words.
- Apply appropriate encryption standards.
- Restrict access to confidential documents through authenticated application sessions.
- Avoid relying on document passwords as the only security control.

3.5 Username Enumeration

The Patient Portal returned different error messages depending on the username and password combination submitted.

This allowed the assessment to distinguish between recognized and unrecognized usernames.

Observation:

The application did not provide consistent authentication responses.

Security Impact:

Attackers could use this information to build lists of valid usernames for subsequent password attacks.

Severity: Medium

Recommendation:

Use a generic response such as:

"Invalid username or password."

The application should also implement rate limiting, monitoring, and account protection mechanisms.

4. LIMITATIONS ENCOUNTERED

Several challenges were encountered during the penetration testing process:

1. One PDF document required a second password recovery attempt using a larger wordlist.
2. Brute-force password testing was relatively time-consuming compared with dictionary-based testing.
3. Uploading and configuring wordlists for password testing initially presented some difficulties.
4. PDF analysis was less convenient within Kali Linux, so the documents were transferred to a Windows environment for further examination using the PDF Encryption Analyzer.
5. Some testing activities required additional validation to distinguish actual vulnerabilities from normal application behavior.

Despite these challenges, the assessment was completed, and the identified weaknesses were documented.

5. SECURITY RECOMMENDATIONS

Based on the findings, the following security improvements are recommended:

1. Prevent SQL Injection

- Implement prepared statements and parameterized SQL queries.
- Validate all user inputs.
- Restrict database privileges.

2. Strengthen Authentication

- Implement multi-factor authentication.
- Introduce account lockout and rate-limiting mechanisms.
- Use secure password hashing algorithms.

3. Protect Sensitive Directories

- Remove unnecessary publicly accessible directories such as "/old".
- Restrict access to internal resources.
- Disable directory listing where unnecessary.

4. Improve Patient Document Security

- Apply strong encryption.
- Use complex, unique passwords where document passwords are necessary.
- Restrict access to patient reports.

5. Prevent Username Enumeration

- Use consistent login error messages.
- Avoid revealing whether an account exists.

6. Continuous Security Monitoring

- Conduct regular penetration tests.
- Perform application security code reviews.
- Monitor suspicious authentication attempts.
- Maintain updated web application components.

6. EVIDENCE AND DOCUMENTATION

The following evidence was collected during the assessment:

- Gobuster directory enumeration results showing discovered paths.
- Browser evidence of the exposed "/old" directory.
- Screenshots of the authentication testing process.
- Burp Suite request and response evidence.
- SQL Injection validation evidence.
- Patient report download evidence.
- PDF encryption analysis results.
- Extracted PDF hash files.
- Password recovery results from the offline auditing process.

Screenshots and supporting evidence should be attached to this section in the final submitted report. Sensitive patient information, passwords, session tokens, and other confidential values should be redacted.

7. CONCLUSION

The authorized penetration test conducted against the Mediroza Hospital web application identified several security weaknesses affecting directory exposure, authentication, database security, and document protection.

One of the most significant findings was the SQL Injection vulnerability in the Patient Portal login mechanism, which demonstrated the potential for authentication bypass and unauthorized access to protected patient reports.

Gobuster directory enumeration also revealed the presence of publicly accessible paths, including "/old", which exposed sensitive organizational information.

Furthermore, the password auditing process demonstrated weaknesses in the protection of certain PDF medical reports.

These findings highlight the importance of implementing secure authentication mechanisms, proper input validation, access control, strong encryption, and continuous security assessments.

All findings have been documented to support remediation and improve the overall security posture of the application.
All evidence items are uploaded in the repository 

DISCLAIMER

This report is intended for educational, professional development, and cybersecurity portfolio demonstration purposes.

All activities described were performed under authorized testing conditions and within the defined assessment scope. No real patient information was intentionally retained or disclosed.

---

AUTHOR INFORMATION

Name: Razak Moro
Program: Cybersecurity at NetworkWalks
Project: Week 04 – Penetration Testing and Reporting
Engagement: Authorized Web Application Penetration Test

Repository: GitHub – NetworkWalks Week 04 Project

Classification: Confidential – Authorized Testing Only
