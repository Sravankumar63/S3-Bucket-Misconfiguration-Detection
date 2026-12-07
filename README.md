# CloudGuard | S3 Bucket Misconfiguration Detection

**A rule-based, read-only cloud security assessment and reporting project built with Python and Streamlit.**

[Live demonstration](https://cloudguard-s3-auditor.streamlit.app/) · [Original project repository](https://github.com/lakshmiamulyabellapu-byte/CloudGuard-S3-Security-Auditor)

## 1. Project overview

Amazon S3 stores objects in buckets. Incorrect access policies, public grants, incomplete public access protection and missing recovery or monitoring controls can increase security risk. CloudGuard provides a single interface for reviewing configuration evidence, identifying potential misconfigurations, prioritizing findings and documenting remediation.

The project was developed using a simulation-first approach because an AWS account was not available for practical testing. The application implements its own automated rule-based assessment engine; Scout Suite report attachment is a separate manual comparison feature. No real cloud resources were modified.

## 2. Objectives

- Identify potential public exposure using supplied configuration evidence.
- Review bucket policy structure and ACL evidence.
- Classify synthetic sample data and incorporate sensitivity into risk scoring.
- Assess versioning, logging and available encryption evidence.
- Generate findings with evidence and remediation recommendations.
- Compare assessment history before and after simulated remediation.
- Export JSON and CSV reports and attach existing Scout Suite reports.
- Provide a browser-based demonstration without requiring AWS credentials.

## 3. Technology stack and environment

| Technology | Purpose |
| --- | --- |
| Python | Assessment logic, JSON processing and application development |
| Streamlit | Interactive dashboard and report downloads |
| pandas | Tabular results and CSV export |
| SQLite | Assessment history |
| boto3 | Optional authorized AWS configuration retrieval |
| Regular expressions | Heuristic sample classification |
| VS Code / Windows | Local development environment |
| GitHub | Source control and collaboration |
| Streamlit Community Cloud | Original online demonstration |

## 4. System architecture

```mermaid
flowchart TD
    A[Demo Lab] --> D[Configuration evidence]
    B[JSON configuration import] --> D
    C[Authorized AWS configuration retrieval] --> D
    D --> E[Rule-based assessment]
    E --> F[Risk scoring and severity]
    F --> G[Streamlit dashboard]
    F --> H[SQLite scan history]
    G --> I[JSON and CSV reports]
    H --> J[Before and after comparison]
    K[Synthetic sample text] --> L[Heuristic classification]
    M[Sanitized policy evidence] --> N[Policy structure review]
    O[Existing Scout Suite report] --> P[Manual comparison notes]
    P --> I
```

The classification tab is a separate demonstration; its output does not automatically change a bucket's assigned classification. Bucket sensitivity used for scoring comes from the configuration or administrator selection.

## 5. Repository structure

```text
S3-Bucket-Misconfiguration-Detection/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
└── examples/
    ├── example.json
    ├── remediated.json
    └── scout_suite_synthetic_sample.json
```

The application creates cloudguard.db at runtime. The database and local secrets are excluded from version control. The examples in this repository were recreated from the original demonstration configurations.

## 6. Implementation: beginning to end

### Step 1 — Environment setup

Install Python, open the project folder in VS Code, install the dependencies listed in requirements.txt and launch Streamlit.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Open the local address printed in the terminal (normally http://localhost:8501). No AWS account is required for Demo Lab or Configuration Import.

### Step 2 — Configuration acquisition

The application provides three assessment modes:

| Mode | Input | Validation status |
| --- | --- | --- |
| Demo Lab | Four built-in synthetic bucket configurations | Demonstrated |
| Configuration Import | Sanitized JSON configuration list | Demonstrated |
| AWS Live Audit | Administrator-authorized bucket configuration | Implemented, not live-tested |

Each configuration records a bucket name, public policy status, public access protection, ACL evidence, versioning, logging, encryption and classification. JSON import checks that the input is a nonempty list; it is not a comprehensive schema validator.

### Step 3 — Public exposure detection

The assess() function evaluates reported public policy status and incomplete public access protection. It records a finding containing the bucket, control, points, evidence and recommended remediation. A reported public policy is a signal requiring review, not proof of effective public access.

### Step 4 — Bucket policy and ACL analysis

The Policy & ACL review tab parses sanitized policy JSON and displays Effect, Principal, Action and whether a Condition is present. ACL review uses administrator-provided evidence and a checklist covering object ownership and approved grants. The assessment flags a reported public ACL grant. This is not a complete IAM policy evaluator or an object-level access test.

### Step 5 — Data classification

The classification tab uses regular expressions on synthetic text:

| Classification | Example indicator |
| --- | --- |
| Restricted | password, secret, bank_account |
| Confidential | employee_id, customer_id, salary |
| Public | public brochure, public announcement |
| Internal | Default when no other pattern matches |

Restricted patterns take precedence over Confidential and Public patterns. The sample employee_id,department with DEMO-001,Finance demonstrates Confidential classification. The method is heuristic, not a trained AI model or validated DLP system.

### Step 6 — Risk assessment

| Finding | Points |
| --- | ---: |
| Public policy status reported | 35 |
| Incomplete public access protection | 15 |
| Public ACL grant reported | 20 |
| Versioning disabled | 5 |
| Logging disabled | 5 |
| Unknown encryption or other unavailable evidence | 0 (requires review) |

The two public policy/protection contributions are capped together at 35. Other finding points are added separately. Sensitivity contributes Public 0, Internal 10, Confidential 20 or Restricted 25 only when exposure or a public ACL grant is reported.

```text
Exposure = min(35, public policy points + public protection points)
Score = min(100, Exposure + other finding points + conditional sensitivity)
```

| Score | Severity |
| --- | --- |
| 0–24 | Low |
| 25–49 | Medium |
| 50–74 | High |
| 75–100 | Critical |

These are illustrative project rules, not official AWS severity ratings. Unknown evidence must not be treated as a successful security check.

### Step 7 — Encryption, versioning and logging

The engine reports disabled versioning and logging when the supplied values are false. It flags encryption evidence when the value is explicitly Unknown. All four original demo buckets use AES256. The current implementation does not comprehensively validate encryption settings or alternative logging coverage.

### Step 8 — Optional AWS Live Audit

The optional boto3 module retrieves configuration evidence for an explicitly selected authorized bucket: public policy status, public access block, versioning, logging and encryption. ACL evidence is left unknown for separate review. This module performs read-only configuration requests, not automatic remediation. It was not tested against a real AWS account during the project. Do not configure cloud credentials on a public demonstration instance.

### Step 9 — Scout Suite report integration

The Scout Suite tab accepts an existing HTML or JSON report, confirms attachment, permits downloading the original file and provides a manual comparison notes field. Use examples/scout_suite_synthetic_sample.json to demonstrate this workflow. This file is synthetic and was not produced by Scout Suite. Automated Scout Suite execution and automated report parsing are not implemented.

### Step 10 — Dashboard development

| Tab | Function |
| --- | --- |
| Overview | Bucket count, findings, high/critical count, unknown checks, risk table and chart |
| Findings | Evidence, points and remediation recommendations |
| Data classification | Synthetic sample classification |
| Policy & ACL review | Policy structure and ACL checklist |
| Scout Suite | Existing report attachment and comparison notes |
| History | Stored assessments and score comparisons |
| Reports | JSON assessment and CSV findings downloads |

### Step 11 — Database and scan history

SQLite stores each assessment in the scans table:

| Column | Type | Purpose |
| --- | --- | --- |
| id | INTEGER PRIMARY KEY | Scan identifier |
| time | TEXT | UTC assessment timestamp |
| mode | TEXT | Assessment source |
| results | TEXT | JSON-serialized results |

The history tab compares scores for bucket names common to two selected scans. It warns when assessment modes differ. Cloud-hosted local database history may reset and is not isolated by user.

### Step 12 — Simulated remediation

Run Configuration Import with examples/example.json. Review the findings and then import examples/remediated.json. The second configuration removes the simulated public exposure and enables the relevant controls. Select the two assessments in History to compare scores. No actual AWS settings are changed.

### Step 13 — Report generation

- JSON report: assessment mode, bucket results, scores, findings and Scout Suite comparison notes.
- CSV findings: bucket, control, points, evidence and remediation.

The application exports these files as assessment.json and findings.csv. Scout Suite notes are included in JSON export, not in the scan history database.

### Step 14 — Deployment and collaboration

The original application was deployed using GitHub and Streamlit Community Cloud. The existing online demonstration is linked above. This shared repository contains the original application source and dependencies plus recreated examples. It has not been independently deployed to a new Streamlit URL.

## 7. Results and observations

The original Demo Lab demonstration produced the following results, consistent with the assessment rules in app.py:

| Bucket | Classification | Findings | Risk score | Severity |
| --- | --- | ---: | ---: | --- |
| secure-demo | Internal | 0 | 0 | Low |
| employee-demo | Confidential | 3 | 60 | High |
| backup-demo | Internal | 2 | 10 | Low |
| policy-demo | Restricted | 2 | 60 | High |
| **Total** | | **7** | **130** | |

Four buckets, seven findings, two high-risk buckets and zero unknown checks were reported for the synthetic demo.

### Before and after simulated remediation

| Bucket | Before | After | Change |
| --- | ---: | ---: | ---: |
| secure-demo | 0 | 0 | 0 |
| employee-demo | 60 | 0 | -60 |
| backup-demo | 10 | 0 | -10 |
| policy-demo | 60 | 0 | -60 |
| **Total** | **130** | **0** | **-130** |

This is a 100% reduction in the calculated synthetic aggregate score, not a measurement of real-world security improvement.

## 8. Practical demonstration checklist

1. Launch the application and select Demo Lab.
2. Run assessment and inspect Overview and Findings.
3. Classify the default synthetic employee sample.
4. Review a sanitized policy in Policy & ACL review.
5. Import the example configuration and run assessment.
6. Import the remediated configuration and run assessment.
7. Compare the two configuration-import scans in History.
8. Attach the synthetic Scout Suite sample and record manual notes.
9. Download the JSON report and CSV findings.

The original project demonstrated these workflows manually. A fresh automated test suite or live AWS validation has not been run for this shared repository.

## 9. Limitations and future scope

- Full IAM policy evaluation and object-level ACL analysis require additional implementation.
- Live AWS auditing remains unverified.
- Automated Scout Suite execution is not implemented.
- Classification and scoring are illustrative and require broader validation.
- JSON validation, encryption checks and account-level control coverage can be improved.
- Authentication, per-user isolation, persistent storage and automated tests are future improvements.

## 10. Conclusion

CloudGuard demonstrates an end-to-end, simulation-based S3 security assessment workflow, from configuration input and rule-based detection to risk prioritization, remediation comparison and report export. It provides a practical educational environment without requiring a paid cloud account. The optional live integration and Scout Suite report workflow are explicitly distinguished from validated live scanning.

## 11. Technical references

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Boto3 S3 reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html)
- [Streamlit documentation](https://docs.streamlit.io/)
- [Python SQLite documentation](https://docs.python.org/3/library/sqlite3.html)
- [Scout Suite project](https://github.com/nccgroup/ScoutSuite)

## 12. Responsible use

Use only synthetic or sanitized configuration evidence and explicitly authorized resources. Do not upload personal information, credentials, production policies or confidential reports to the public demonstration. CloudGuard is an educational decision-support tool, not a certification of security.
