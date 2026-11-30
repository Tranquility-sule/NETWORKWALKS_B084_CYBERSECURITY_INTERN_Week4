Mediroza General Hospital – Penetration Testing Assessment
Project Overview
This repository documents my NetworkWalks Week 4 cybersecurity training assessment of the Mediroza General Hospital lab environment.

The exercise focused on identifying information-disclosure weaknesses, reviewing exposed web resources, assessing the protection of supplied PDF reports, and documenting the security impact of an exposed database backup.

Target: https://medirozahospital.com
Assessment period: November 2026
Engagement type: Authorised, instructor-provided training exercise
Report: [Mediroza General Hospital Penetration Test Report](Mediroza_General_Hospital_Penetration_Test_Report.pdf)
Authorisation and scope: Testing activities were limited to the target and techniques permitted by the written training engagement instructions. Do not use this project as permission to test any other system.

Objectives
- Perform scoped reconnaissance of the target web application.
- Review publicly exposed directories and resources.
- Assess the supplied PDF documents and their metadata.
- Review the exposed database-backup artefact without disclosing its sensitive contents.
- Record findings, assess risk, and recommend practical remediation.
Assessment Milestones
M1 – Reconnaissance and Web Exposure
Activities included DNS and HTTP reconnaissance, review of robots.txt, inspection of publicly accessible paths, and collection of relevant response headers.

Key observation: the exercise environment exposed directory listings and an accessible database-backup file under the /old/ path.
M2 – PDF Security Review
The three supplied PDF reports were assessed in the authorised lab exercise. Password-protection testing and metadata inspection were performed, and the third report was decrypted using the password supplied or recovered within the exercise.

Key observation: PDF metadata contained an author identifier and a comment referring to the database backup location. The metadata provided a useful lead for the next milestone.
M3 – Database Backup Exposure
The exposed SQL backup was reviewed locally to identify its structure and the categories of information represented in the database.

Key observation: the backup contained staff-related fields, including employment and contact identifiers, and a shareholders table structure. This demonstrated the potential impact of exposing an unprotected database backup.

Sensitive record values are intentionally excluded from this repository.
M4 – Reporting and Remediation
The assessment results were consolidated into a written report, including an executive summary, scope, methodology, findings, risk ratings, evidence register, and remediation recommendations.

See the PDF report linked above for the full assessment.
Tools and Technologies
Tools used during the exercise included:
- Kali Linux
- curl
- dig
- whatweb
- exiftool
- John the Ripper / PDF2John
- qpdf
- Standard Linux command-line utilities
Only tools and techniques relevant to the authorised exercise were used.
Findings Summary
The detailed evidence, impact analysis, and remediation guidance are in the PDF report. The principal issues documented were:
1. Public exposure of a database backup.
2. Sensitive staff information represented in the exposed backup.
3. Exposure of shareholder-related information represented in the backup.
4. Disclosure of internal clues through PDF metadata.
5. Directory listing enabled on exposed web paths.
Risk ratings in the report are preliminary qualitative assessments for this training exercise. They are not presented as formal CVSS scores.
Repository Structure
The local working directory was organised approximately as follows:
NetworkWalks_Week4/
├── README.md
├── Mediroza_General_Hospital_Penetration_Test_Report.pdf
├── M1/
│   ├── screenshots/
│   ├── headers/
│   ├── recon/
│   └── findings/
├── M2/
│   ├── pdfs/
│   ├── hashes/
│   ├── recovered/
│   └── reports/
└── M3/
    ├── evidence/
    └── reports/
Some working files are deliberately not included in this repository because they contain sensitive exercise data.
Evidence Handling and Responsible Disclosure
This project may involve patient-report examples and database records that resemble personally identifiable or confidential information. Therefore:
- Do not publish the raw SQL backup.
- Do not publish the supplied or decrypted patient-report PDFs.
- Do not publish recovered passwords, password hashes, or wordlists.
- Do not publish personal identifiers, phone numbers, email addresses, salary values, or confidential record contents.
- Review screenshots and logs before submission; redact sensitive values.
- Share necessary unredacted evidence only with the instructor or supervisor through an approved private channel.
- Keep all testing within the explicitly authorised training scope.
Limitations
This was a scoped educational assessment of the provided lab environment. The findings describe exposures observed in the exercise artefacts. The assessment does not establish that an external attacker accessed, copied, or misused the information.
Conclusion
The exercise provided practical experience in reconnaissance, web information-disclosure review, PDF security assessment, metadata analysis, database-backup review, evidence handling, and professional penetration-test reporting.

The main lesson is that publicly accessible backup files and insufficient information controls can expose sensitive organisational data. Organisations should prevent public access to backups, disable directory listing, protect sensitive reports, remove unnecessary metadata, and apply appropriate access controls and monitoring.
Training programme: NetworkWalks Internship
Project: Week 4 – Mediroza General Hospital Penetration Testing Assessment





EVIDENCES


<img width="1006" height="713" alt="Screenshot 2026-11-24 135835" src="https://github.com/user-attachments/assets/5e599d9c-d746-4346-9f41-3cce98a0e981" />

<img width="1377" height="559" alt="Screenshot 2026-11-24 141722" src="https://github.com/user-attachments/assets/48a9ebc8-496d-4024-a61f-4174f50cff26" />

<img width="1914" height="878" alt="Screenshot 2026-11-24 144340" src="https://github.com/user-attachments/assets/eaaa86fa-697d-43e2-99da-40fecdb0035e" />

<img width="1919" height="872" alt="Screenshot 2026-11-24 152552" src="https://github.com/user-attachments/assets/154cf25e-9e82-4c4b-a88d-2a09c26dbd8e" />
<img width="1919" height="1002" alt="Screenshot 2026-11-24 152657" src="https://github.com/user-attachments/assets/cb25c0a4-4832-45db-89dc-4700328b6498" />
<img width="693" height="850" alt="Screenshot 2026-11-24 155702" src="https://github.com/user-attachments/assets/397b9f43-984b-4f98-b3b9-18d98217141b" />
<img width="751" height="391" alt="Screenshot 2026-11-24 160329" src="https://github.com/user-attachments/assets/82927287-6746-4513-a0dd-f2847fc0b592" />
<img width="885" height="403" alt="Screenshot 2026-11-24 161514" src="https://github.com/user-attachments/assets/6d0914c0-2f37-4eec-a47e-1fc1cadff6b8" />
<img width="1059" height="660" alt="Screenshot 2026-11-24 161938" src="https://github.com/user-attachments/assets/e4673449-784c-4243-bc73-484f76dce9ec" />
<img width="1886" height="863" alt="Screenshot 2026-11-24 163833" src="https://github.com/user-attachments/assets/c6f7dbb6-4ae5-4d47-868e-d94fc2cf713a" />
<img width="1669" height="967" alt="Screenshot 2026-11-24 172159" src="https://github.com/user-attachments/assets/9c75e837-abcb-4b00-8209-4067424afb7a" />
<img width="1917" height="803" alt="Screenshot 2026-11-24 172224" src="https://github.com/user-attachments/assets/e6e9f38c-ff3d-448f-9706-e2f141c95f4f" />
<img width="1059" height="798" alt="Screenshot 2026-11-24 172243" src="https://github.com/user-attachments/assets/6899ccfc-6bc1-48d0-9a88-2e60397f2ffa" />

Report2
<img width="915" height="837" alt="Screenshot_2026-11-30_06_33_20" src="https://github.com/user-attachments/assets/50f1577a-c458-488e-8aed-c3f22dea4ab9" />
<img width="915" height="837" alt="Screenshot_2026-11-30_06_33_25" src="https://github.com/user-attachments/assets/84d17c7f-0494-4848-8152-74ebd3b7c71f" />
<img width="801" height="879" alt="Screenshot_2026-11-30_07_59_14" src="https://github.com/user-attachments/assets/4dfa0867-9f71-4531-ae99-dabf66fdba31" />
<img width="801" height="879" alt="Screenshot_2026-11-30_08_01_26" src="https://github.com/user-attachments/assets/812fd4b9-01f2-4415-b73e-348eb0e5c422" />
<img width="801" height="879" alt="Screenshot_2026-11-30_08_01_26" src="https://github.com/user-attachments/assets/76fafb42-69b5-4bc8-8945-380750e04b9c" />
<img width="1920" height="892" alt="Screenshot_2026-11-30_08_08_18" src="https://github.com/user-attachments/assets/06c462df-004a-4966-8ee3-627ed75a8228" />
<img width="1920" height="892" alt="Screenshot_2026-11-30_08_18_04" src="https://github.com/user-attachments/assets/b9a397aa-40e2-48d6-a6f2-7e8c0355e15c" />

Findings 3
<img width="1920" height="892" alt="Screenshot_2026-11-30_08_39_45" src="https://github.com/user-attachments/assets/7f7f6636-330b-4a26-b213-8b59dc4176f6" />
<img width="960" height="446" alt="Screenshot_2026-11-30_08_50_58" src="https://github.com/user-attachments/assets/c767062c-cbe7-45f9-a1e2-70a3341ef92d" />

<img width="879" height="240" alt="Screenshot_2026-11-30_08_56_39" src="https://github.com/user-attachments/assets/4049d224-401a-4f2e-a348-ba7ed4bdddce" />


