# Mediroza-General-Hospital-Penetration-Testing
Mediroza General Hospital -- Black-Box Penetration Testing


Project type: Educational security assessment / authorized lab
exercise
Target: Mediroza General Hospital patient portal (lab target)
Database artifact: mediroza_db_backup_2019.sql
Assessment approach: Black-box testing



1. Project Overview

This project documents a black-box security assessment of a
hospital-style web application. The assessment began from the
perspective of an external user, without relying on internal application
source code.


The work covered the patient portal, discovery of exposed PDF reports,
password-security testing with John the Ripper, and review of a supplied
MySQL backup.


Important: Perform these activities only against systems and data
for which you have explicit permission. The database backup shared for
this project is labelled confidential and contains personal and
employment information. Do not publish the original backup, real
credentials, personal identifiers, phone numbers, or unredacted reports
in this repository.


2. Assessment Objectives


Assess whether the patient portal handles user input safely.

Identify whether SQL injection could expose information that should not be publicly accessible.

Document the discovery of three PDF reports through the tested portal.

Assess recovered password material offline with John the Ripper, where hashes or password-protected material were legitimately obtained.

Review the structure of the supplied MySQL backup and identify sensitive data exposure risks.

Recommend practical controls to reduce the likelihood and impact of these issues.


3. Scope and Boundaries


  Area                                Work performed



  Patient portal                      Black-box web application testing


  SQL injection                       Input-handling and data-access
                                      testing


  PDF reports                         Three PDF reports were discovered
                                      during the SQL injection exercise


  Password auditing                   John the Ripper was used to test
                                      recovered password material offline


  MySQL backup                        Reviewed the schema and records in
                                  mediroza_db_backup_2019.sql



Only the explicitly authorized lab environment and supplied assessment
materials should be included in scope. No claim is made here that other
hospital systems were tested.


4. Tools and Technologies


Burp Suite -- intercepting and inspecting web requests during authorized testing.

Browser developer tools -- observing application requests and responses.

John the Ripper -- offline password-auditing tool used to evaluate recovered password material.

MySQL -- reviewing the supplied SQL backup and its tables.

Visual Studio Code -- editing SQL files and project documentation.


Add or remove tools to match the tools actually used in your assessment.


5. Methodology and Work Performed

Phase 1 -- Patient Portal Reconnaissance

The patient portal was explored to understand its available pages, input
fields, request flow, and areas that accepted user-supplied input.


Evidence to add: - Screenshot of the portal landing page. -
Screenshot showing the relevant input field or request, with sensitive
values hidden.


Phase 2 -- SQL Injection Assessment

Input handling in the patient portal was tested for SQL injection.
During this exercise, the testing revealed access to three PDF reports
that should not have been exposed through the tested user-facing
functionality.


This indicates a potential weakness in how the application processes
input and/or restricts access to data and files.


Evidence to add: - Redacted screenshot of the relevant request and
response. - Redacted screenshots or filenames showing the three
discovered reports. - Do not include report contents if they contain
real patient or personal information.


Phase 3 -- Password Security Audit with John the Ripper

John the Ripper was used for an offline password-security assessment of
the password material recovered during the exercise.


The purpose of this phase was to determine whether the recovered
password material could be guessed using the selected wordlist and
cracking mode, and to demonstrate the risk of weak or poorly protected
passwords.


Record the exact details before publishing: - Source and format of
the password hashes or password-protected files. - Hash type, if
known. - Wordlist or audit mode used. - Whether any passwords were
successfully recovered. - Number of hashes tested and number recovered.


Do not publish plaintext passwords, live credentials, or reusable
secrets. If the assessment involved PDF passwords rather than
account-password hashes, describe that accurately in the final report.


Phase 4 -- MySQL Backup Review

The supplied file mediroza_db_backup_2019.sql was reviewed to
understand the database structure.


The backup defines two tables:



  Table                         Columns  Records in supplied Description
                                                        dump 



  staff                             9                   30 Staff roles,
                                                             departments,
                                                             contact fields,
                                                             salary and
                                                             joining dates


  shareholders                      5                   10 Shareholder
                                                             names,
                                                             ownership
                                                             percentages,
                                                             share counts
                                                             and share
                                                         classes



The staff table includes sensitive fields such as phone numbers,
national identification numbers, email addresses, and salary
information. The backup is therefore sensitive and should remain
private.


Note: The SQL file contains table creation and data insertion
statements. Its header mentions mediroza_hr, but the shown script does
not itself create or select that database.


6. Key Findings

The following are observations based on the work described above.
Confirm each finding against your screenshots and final test notes
before treating it as a verified vulnerability.



  Finding                 Observation             Potential impact



  SQL injection exposure  SQL injection testing   Unauthorized access to
                          led to discovery of     information
                          three PDF reports       


  Password weakness       John the Ripper was     Weak passwords may be
                          used to audit recovered guessed offline
                          password material       


  Sensitive database      The backup contains     Privacy and
  content                 staff and shareholder   confidentiality risk
                          information             


  Excessive data exposure Reports were accessible Confidential documents
                          through the tested      may be disclosed
                      portal path             



Do not add severity ratings unless you have assessed likelihood, impact,
and the evidence supporting each rating.


7. Recommendations

Prevent SQL Injection


Use parameterized queries / prepared statements.

Avoid building SQL statements by concatenating user input.

Validate input on the server side.

Use database accounts with only the permissions the application needs.

Return generic error messages instead of exposing database errors.


Protect Reports and Files


Enforce server-side authorization checks for every report request.

Do not rely on hidden URLs or unpredictable filenames as access controls.

Store private reports outside publicly served directories.

Log and monitor unusual report-access patterns.


Improve Password Security


Store passwords using a modern password-hashing algorithm such as Argon2id, bcrypt, or scrypt, with unique salts.

Enforce strong password policies and multi-factor authentication where appropriate.

Restrict access to password hashes and protect backups.

Use offline password auditing only with explicit authorization.


Protect Database Backups


Encrypt backups at rest and in transit.

Restrict backup access to authorized personnel.

Remove unnecessary personal data from test datasets.

Never commit confidential SQL dumps or unredacted records to a public repository.


8. Evidences are in the same repository in steps like milestone.


9. Conclusion

This exercise demonstrated how weaknesses in a patient portal can lead
to exposure of documents and how recovered password material can be
assessed offline. Reviewing the SQL backup also highlighted the
sensitivity of staff and shareholder records.


The main security lessons are to use parameterized database queries,
enforce authorization checks for every document, protect password
material, apply least-privilege database access, and secure backups.


10. Author Notes -- Complete Before Publishing

Fill in these details from your actual lab evidence:



Assessment date: [27-Nov-2026]

Lab / target URL: [medirozahospital.com]

SQL injection test location: [milestone1_initial-access/patient-portal-bypass]

Number of PDF report :[3]

Screenshots: [Milestone2_data-extraction]



Disclaimer: This README is a project summary based on the activities
described by the project author. It is not an independent validation of
the target or its vulnerabilities. All testing must be authorized and
limited to the agreed lab scope.

