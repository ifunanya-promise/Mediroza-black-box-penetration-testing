
<h1>Mediroza General Hospital – Black-Box Penetration Testing</h1>

<h2>Project Overview</h2>
<p>This project documents a black-box penetration-testing assessment conducted against the Mediroza General Hospital website as part of the Networkwalks Week 4 Project.</p>

<p>The assessment focused on identifying vulnerabilities in the hospital's web application, demonstrating their potential impact through controlled testing, and documenting recommendations for improving its security.</p>

<p><strong>Prepared by:</strong> Ifunanya Promise Adinde</p>
<p><strong>Organization:</strong> Networkwalks</p>
<p><strong>Batch:</strong> B084C</p>
<p><strong>Project:</strong> Week 4 Project</p>
<p><strong>Target:</strong> https://medirozahospital.com</p>
<p><strong>Assessment Type:</strong> Black-Box Web Application Penetration Testing</p>
<p><strong>Operating Environment:</strong> Kali Linux</p>
<p><strong>Classification:</strong> Confidential</p>

<h2>Objectives</h2>
<ul>
<li>Identify security weaknesses in the hospital website.</li>
<li>Assess the patient portal authentication mechanism.</li>
<li>Identify and demonstrate vulnerabilities.</li>
<li>Retrieve the three designated patient laboratory reports.</li>
<li>Examine PDF encryption and recover document passwords.</li>
<li>Investigate the exposed database backup.</li>
<li>Analyse exposed employee and shareholder information.</li>
<li>Document security findings, their impact and remediation recommendations.</li>
</ul>

<h2>Scope</h2>
<p>Testing was restricted to the authorised target domain and the activities specified in the project brief.</p>
<p><strong>Target domain:</strong> https://medirozahospital.com</p>

<p><strong>Excluded activities:</strong></p>
<ul>
<li>Social engineering.</li>
<li>Denial-of-service testing.</li>
<li>Testing outside the agreed target domain.</li>
</ul>

<h2>Tools Used</h2>
<ul>
<li>Kali Linux</li>
<li>curl</li>
<li>Browser Developer Tools</li>
<li>Networkwalks Hash Calculator</li>
<li>Networkwalks Password Cracker</li>
<li>QPDF</li>
<li>ExifTool</li>
<li>Python 3</li>
<li>LibreOffice Calc</li>
</ul>

<h2>Milestone 1: Initial Access</h2>
<h3>Objective</h3>
<p>Identify weaknesses in the website and gain access to the three designated patient laboratory reports.</p>

<h3>Activities Performed</h3>

<h4>1. Reconnaissance</h4>
<ul>
<li>Examined the target website.</li>
<li>Inspected publicly available website resources.</li>
<li>Identified the patient portal login page.</li>
<li>Examined the robots.txt file and other publicly available information.</li>
</ul>

<h4>2. Username Enumeration</h4>
<ul>
<li>Tested the patient portal login page using different username and password combinations.</li>
<li>Compared the responses returned by the application.</li>
<li>Identified that the application disclosed whether a username existed.</li>
<li>Confirmed that the username <code>admin</code> was recognised by the system.</li>
</ul>

<h4>3. SQL Injection Testing</h4>
<ul>
<li>Tested the username field with a single quotation mark.</li>
<li>Observed a MySQL syntax error, indicating improper handling of user input.</li>
<li>Conducted controlled SQL injection testing.</li>
<li>Demonstrated that the patient portal authentication could be bypassed without valid login credentials.</li>
</ul>

<h4>4. Patient Report Retrieval</h4>
<p>After successfully bypassing the login mechanism, I accessed the patient portal and retrieved three laboratory report PDF files:</p>
<ul>
<li>patient_report_1.pdf</li>
<li>patient_report_2.pdf</li>
<li>patient_report_3.pdf</li>
</ul>

<h3>Findings</h3>
<ul>
<li>Username enumeration on the patient login page.</li>
<li>SQL injection vulnerability in patient authentication.</li>
<li>Unauthorised access to the patient portal.</li>
<li>Exposure of confidential patient laboratory reports.</li>
</ul>

<h2>Milestone 2: Data Extraction and Password Recovery</h2>
<h3>Objective</h3>
<p>Analyse the three retrieved PDF reports, recover their passwords and examine their contents and metadata.</p>

<h3>Activities Performed</h3>

<h4>1. PDF Password Hash Extraction</h4>
<ul>
<li>Used the Networkwalks Hash Calculator to extract password hashes from the three PDF documents.</li>
<li>Prepared the extracted hashes for password recovery.</li>
</ul>

<h4>2. Password Recovery</h4>
<ul>
<li>Used the Networkwalks Password Cracker to test the extracted hashes against wordlists.</li>
<li>Recovered the first two PDF passwords using the built-in 100-word wordlist.</li>
<li>Switched to the John the Ripper default password list when the third password was not recovered using the smaller wordlist.</li>
<li>Successfully recovered all three PDF passwords.</li>
</ul>

<h4>3. PDF Decryption</h4>
<ul>
<li>Used QPDF to decrypt the password-protected PDF documents.</li>
<li>Created an unlocked copy of the third report for further examination.</li>
</ul>

<h4>4. Metadata Analysis</h4>
<ul>
<li>Used ExifTool to inspect the metadata of the recovered PDF documents.</li>
<li>Identified internal document information.</li>
<li>Discovered a metadata comment indicating that a database backup had been moved to the <code>/old</code> directory before a website migration.</li>
</ul>

<h3>Findings</h3>
<ul>
<li>All three PDF passwords were recoverable using wordlist-based techniques.</li>
<li>The PDF documents had weak password protection.</li>
<li>Sensitive metadata exposed internal information.</li>
<li>The metadata provided a clue to the location of a forgotten database backup.</li>
</ul>

<h2>Milestone 3: Data Exposure and Analysis</h2>
<h3>Objective</h3>
<p>Investigate the exposed database backup and determine the type and extent of sensitive information stored in it.</p>

<h3>Activities Performed</h3>

<h4>1. Forgotten Database Backup Discovery</h4>
<ul>
<li>Reviewed the website's robots.txt file and identified the <code>/old</code> directory for further investigation.</li>
<li>Used information discovered in the PDF metadata to confirm the backup location.</li>
<li>Accessed the <code>/old</code> directory.</li>
<li>Discovered that directory listing was enabled.</li>
<li>Identified the exposed file named <code>mediroza_db_backup_2019.sql</code>.</li>
</ul>

<h4>2. Database Backup Retrieval</h4>
<ul>
<li>Downloaded the publicly accessible SQL database backup for analysis.</li>
<li>Examined the database structure and identified the database as <code>mediroza_hr</code>.</li>
</ul>

<h4>3. Database Record Extraction</h4>
<ul>
<li>Used Python 3 to convert SQL database records into readable CSV files.</li>
<li>Used LibreOffice Calc to open and examine the converted records.</li>
</ul>

<h4>4. Employee Information Analysis</h4>
<p>The staff table contained records for 30 hospital employees.</p>
<p>The records included:</p>
<ul>
<li>Employee names.</li>
<li>Job titles.</li>
<li>Email addresses.</li>
<li>Phone numbers.</li>
<li>National identification numbers.</li>
<li>Monthly salary information.</li>
</ul>

<h4>5. Shareholder Information Analysis</h4>
<p>The shareholders table contained records for 10 shareholders.</p>
<p>The records included:</p>
<ul>
<li>Shareholder names.</li>
<li>Shareholding percentages.</li>
<li>Share classes.</li>
</ul>

<h3>Security Impact</h3>
<p>The exposed database backup contained confidential employee and business information.</p>
<p>Potential consequences included:</p>
<ul>
<li>Employee privacy violations.</li>
<li>Exposure of confidential salary information.</li>
<li>Disclosure of personal identification details.</li>
<li>Exposure of company ownership information.</li>
<li>Increased risk of targeted phishing and impersonation.</li>
<li>Reputational and regulatory consequences.</li>
</ul>

<h3>Findings</h3>
<ul>
<li>Forgotten database backup exposed through a publicly accessible directory.</li>
<li>Directory listing enabled on the backup directory.</li>
<li>Confidential employee information stored in the exposed backup.</li>
<li>Shareholder information exposed in plain text.</li>
</ul>

<h2>Milestone 4: Final Penetration Testing Report</h2>
<h3>Objective</h3>
<p>Document the assessment, explain the identified vulnerabilities, demonstrate their potential impact and provide recommendations for remediation.</p>

<h3>Findings Summary</h3>

<h4>F-01: Username Enumeration on Login Page</h4>
<p><strong>Severity:</strong> Medium</p>
<p>The patient login page disclosed information that could help identify valid usernames.</p>

<h4>F-02: SQL Injection Login Bypass</h4>
<p><strong>Severity:</strong> Critical</p>
<p>A SQL injection vulnerability allowed authentication to be bypassed without valid login credentials.</p>

<h4>F-03: Encrypted PDFs Accessible After Login Bypass</h4>
<p><strong>Severity:</strong> High</p>
<p>The three confidential patient laboratory reports were accessible after bypassing the patient portal login.</p>

<h4>F-04: Weak PDF Passwords</h4>
<p><strong>Severity:</strong> High</p>
<p>All three PDF passwords were successfully recovered using wordlist-based password-cracking techniques.</p>

<h4>F-05: Sensitive Metadata in Patient PDF Files</h4>
<p><strong>Severity:</strong> Medium</p>
<p>PDF metadata exposed internal information that provided a lead to the location of the forgotten database backup.</p>

<h4>F-06: Forgotten Backup Folder with Directory Listing Enabled</h4>
<p><strong>Severity:</strong> Critical</p>
<p>The <code>/old</code> directory exposed an internal SQL database backup to public access.</p>

<h4>F-07: Confidential Staff Salaries and Shareholder Data in Plain Text</h4>
<p><strong>Severity:</strong> Critical</p>
<p>The exposed database backup contained confidential employee and shareholder information.</p>

<h3>Recommended Remediation</h3>

<h4>Username Enumeration</h4>
<ul>
<li>Use generic error messages for failed login attempts.</li>
<li>Avoid revealing whether a username exists.</li>
<li>Implement appropriate login monitoring.</li>
</ul>

<h4>SQL Injection</h4>
<ul>
<li>Use prepared statements and parameterised SQL queries.</li>
<li>Validate and safely handle user input.</li>
<li>Apply least-privilege database permissions.</li>
<li>Securely hash and verify user passwords.</li>
</ul>

<h4>Patient Report Access</h4>
<ul>
<li>Move confidential PDF reports outside publicly accessible directories.</li>
<li>Enforce server-side authentication and authorisation.</li>
<li>Ensure users can access only their authorised records.</li>
</ul>

<h4>PDF Password Protection</h4>
<ul>
<li>Use strong, unique passwords.</li>
<li>Apply appropriate document encryption.</li>
<li>Avoid relying on weak passwords to protect confidential information.</li>
</ul>

<h4>PDF Metadata</h4>
<ul>
<li>Remove sensitive metadata and internal comments before distributing documents.</li>
<li>Review documents for unintended information disclosure.</li>
</ul>

<h4>Database Backup Exposure</h4>
<ul>
<li>Remove database backups from public directories.</li>
<li>Store backups outside the web root.</li>
<li>Disable directory listing.</li>
<li>Restrict access to backup files.</li>
</ul>

<h4>Employee and Shareholder Information</h4>
<ul>
<li>Encrypt sensitive database records.</li>
<li>Restrict access to authorised personnel.</li>
<li>Protect personal and financial information.</li>
<li>Review server logs for possible unauthorised access.</li>
</ul>

<h4>Security Controls</h4>
<ul>
<li>Conduct regular security assessments.</li>
<li>Monitor suspicious activities.</li>
<li>Review server configurations.</li>
<li>Establish secure procedures for handling confidential information.</li>
</ul>

<h2>Overall Conclusion</h2>
<p>The assessment identified multiple security weaknesses affecting the confidentiality of patient, employee and shareholder information.</p>
<p>The most significant findings included SQL injection in the patient authentication mechanism and the public exposure of an internal database backup.</p>
<p>The assessment demonstrated how these vulnerabilities could be connected to expose confidential information belonging to the hospital.</p>
<p>The organisation should prioritise remediation of all Critical and High-risk vulnerabilities and conduct a follow-up security assessment to verify that the identified weaknesses have been resolved.</p>

<h2>Final Penetration Testing Report</h2>
<p>The full penetration testing report documents the black-box security assessment conducted against Mediroza General Hospital as part of the Networkwalks Week 4 Capstone Projet.</p>
<p>It covers the assessment methodology, four project milestones, seven security findings, evidence of exploitation, security impact and recommended remediation measures.</p>


<h2>Final Penetration Testing Report</h2>

<p>
  <a href="https://docs.google.com/document/d/1S91pNKWORJVoqCHs6D7gn-PnoARJPDsLtPUc0HNJ55I/edit?usp=drivesdk" target="_blank">
    View MEDIROZA GENERAL HOSPITAL – BLACK-BOX PENETRATION TESTING REPORT
  </a>
</p>
