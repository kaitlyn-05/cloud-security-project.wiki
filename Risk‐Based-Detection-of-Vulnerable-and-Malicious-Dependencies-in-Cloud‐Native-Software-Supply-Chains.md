# Risk-Based Detection of Vulnerable and Malicious Dependencies in Cloud-Native Software Supply Chains

**Project Implementation and Team Handoff Documentation**
**Last updated:** November 2, 2026

---

# 1. Project Overview

## 1.1 Project Purpose

The purpose of this project is to develop a risk-based security system that identifies vulnerable and potentially
malicious dependencies in cloud-native software supply chains.

Modern applications rely on many third-party packages, libraries, and system dependencies. These components can
introduce security vulnerabilities into an application, even when the application itself was developed securely.

Our project addresses this problem by combining software inventory generation, container vulnerability scanning,
automated security workflows, and risk-based vulnerability prioritization.

Rather than relying on one vulnerability scanner, the system uses Grype and Trivy to identify vulnerabilities and
compares their results. Syft generates a Software Bill of Materials (SBOM) to document the components included in the
container image.

A custom Python script then combines the scanner results, identifies overlapping findings, compares packages against the
SBOM, and assigns risk scores to help determine which vulnerabilities should be investigated first.

## 1.2 Project Goals

The original project goals include:

1. Build and containerize a sample application.
2. Host the development environment in AWS.
3. Integrate automated security scanning into GitHub Actions.
4. Generate SBOMs using Syft.
5. Identify vulnerable dependencies using Grype and Trivy.
6. Combine findings from multiple vulnerability scanners.
7. Prioritize vulnerabilities using risk-based scoring.
8. Identify potentially malicious or outdated dependencies.
9. Evaluate the effectiveness and performance of the security pipeline.
10. Document the implementation and experimental results.

## 1.3 Proposed Architecture

The implemented pipeline follows this general process:

Application source code → GitHub repository → GitHub Actions → Docker image → Syft SBOM generation → Grype and Trivy
vulnerability scanning → Python risk analysis → Prioritized JSON and CSV reports.

The AWS EC2 environment is used for development, container building, scanning, and executing the Python analysis.

---

# 2. AWS Infrastructure and Development Environment

## 2.1 AWS EC2

An Ubuntu-based Amazon EC2 instance was established as the primary cloud development environment.

The EC2 instance provides a Linux environment where the team can:

- Access the GitHub repository.
- Build Docker images.
- Run the Flask application.
- Install and execute security scanning tools.
- Generate JSON scan reports.
- Generate the SBOM.
- Execute the Python vulnerability analysis.
- Store and manage project files.

The team connects to the EC2 instance through SSH.

The project directory on the instance is:

```text
~/cloud-security-project
```

## 2.2 AWS Services Used

The AWS environment uses the following services:

| AWS service | Purpose |
|---|---|
| Amazon EC2 | Hosts the cloud development environment |
| Ubuntu Server | Operating system for the EC2 instance |
| Amazon VPC | Provides the virtual networking environment |
| Security Groups | Controls inbound and outbound network access |
| AWS IAM | Manages AWS identities and permissions |
| Amazon EBS | Provides persistent storage for the EC2 instance |

The AWS environment is used for development and experimentation rather than serving as a production application
deployment.

## 2.3 Development Environment

The primary development environment includes:

- Ubuntu Linux
- Docker
- Python 3
- Git
- GitHub
- Syft
- Grype
- Trivy

The exact installed versions must be recorded in the final experimental results.

---

# 3. Application and Docker Implementation

## 3.1 Sample Application

The project uses an existing Flask-based study-room application as its test application.

The application is located in:

```text
Study-Room-Site-main/
```

The application contains components such as:

- `app.py`
- `detectionTest.py`
- `requirements.txt`
- Flask application functionality
- OpenCV-related functionality
- Static files and templates
- Upload functionality
- QR code functionality

The application was selected as the software being analyzed by the supply-chain security pipeline.

## 3.2 Docker Implementation

A Dockerfile was added to package the application and its dependencies into a container image.

The image used throughout the scanning work is:

```text
study-room-test:latest
```

The image is built with:

```bash
sudo docker build -t study-room-test:latest .
```

The image can be inspected using:

```bash
sudo docker images study-room-test
```

The application was successfully built and run in Docker.

During initial setup, the container encountered an OpenCV-related error:

```text
ImportError: libxcb.so.1
```

This was addressed by installing the required system libraries in the container environment.

There was also an initial Docker socket permission issue when building images. This was resolved by running Docker
commands with `sudo`.

The Flask application was subsequently accessible through its container port.

---

# 4. GitHub Repository and Version Control

## 4.1 GitHub Repository

The project repository is:

https://github.com/kaitlyn-05/cloud-security-project

GitHub is used to store:

- Application source code
- Docker configuration
- Python analysis scripts
- GitHub Actions workflows
- Project documentation
- Security scanning configuration
- Generated reports, where appropriate

The EC2 instance is connected to the GitHub repository through Git.

## 4.2 Git Operations

The team uses the following commands to synchronize EC2 changes with GitHub:

```bash
cd ~/cloud-security-project

git status
git add .
git commit -m "Describe project changes"
git push origin main
```

A GitHub authentication issue occurred when attempting to push from EC2.

The original account password was not accepted because GitHub does not support normal account passwords for HTTPS Git
authentication.

A Personal Access Token (PAT) was used as the recommended authentication method.

A 403 permission error was also encountered. The repository permissions and token access needed to be checked to resolve
that issue.

The project files were subsequently reported as uploaded to GitHub.

---

# 5. Automated GitHub Actions Workflows

## 5.1 Overview

GitHub Actions automates the security scanning process when repository changes are pushed or pull requests are opened.

Three primary workflows were developed:

1. Grype Security Scan
2. Trivy Security Scan
3. Generate SBOM

These workflows are intended to build and analyze the same Docker application image.

## 5.2 Grype Security Scan

Workflow file:

```text
.github/workflows/Grype-Scan.yml
```

The Grype workflow performs the following operations:

1. Checks out the GitHub repository.
2. Builds the Docker image.
3. Runs Grype against the image.
4. Generates a SARIF security report.
5. Uploads the SARIF report to the GitHub Security tab.

The configured image is:

```text
study-room-test:latest
```

The scanner uses:

```yaml
uses: anchore/scan-action@v7
```

The scan configuration includes:

```yaml
image: study-room-test:latest
fail-build: false
output-format: sarif
output-file: results.sarif
```

The `fail-build: false` setting allows the workflow to finish successfully even when vulnerabilities are found.

This is useful because identifying vulnerabilities and failing the build are separate decisions. The team wants to
collect and analyze vulnerability results rather than automatically stop every build containing vulnerabilities.

The workflow also uploads the SARIF report through:

```yaml
uses: github/codeql-action/upload-sarif@v4
```

## 5.3 Trivy Security Scan

Workflow file:

```text
.github/workflows/Secuirty-scan.yml
```

The Trivy workflow:

1. Checks out the repository.
2. Builds the Docker image.
3. Scans the image for vulnerabilities.
4. Generates a SARIF report.
5. Uploads the report to the GitHub Security tab.
6. Saves the report as a workflow artifact.

The image reference used is:

```text
study-room-test:latest
```

The original configuration used a dynamically generated image tag based on the GitHub commit SHA:

```text
my-app:${{ github.sha }}
```

This was changed to the consistent project image tag:

```text
study-room-test:latest
```

The scanner uses:

```yaml
uses: aquasecurity/trivy-action@master
```

The severity configuration is:

```yaml
severity: CRITICAL,HIGH
```

The exit code is configured as:

```yaml
exit-code: '1'
```

This means the workflow can fail when Trivy finds vulnerabilities at the configured severity levels.

The workflow also saves the SARIF report:

```yaml
name: trivy-sarif-results
```

Trivy's JSON output is also required for the custom Python risk analysis. The JSON report must be generated and retained
as a workflow artifact or otherwise transferred to the analysis environment.

## 5.4 Syft SBOM Generation

Workflow file:

```text
.github/workflows/SBOM-Generation.yml
```

The Syft workflow:

1. Checks out the repository.
2. Installs Syft.
3. Scans the Docker image or configured project target.
4. Generates a CycloneDX JSON SBOM.
5. Uploads the SBOM as a GitHub Actions artifact.

The initial implementation scanned the application directory:

```bash
syft scan dir:./Study-Room-Site-main \
-o cyclonedx-json=sbom.cdx.json
```

The implementation was subsequently moved toward scanning the Docker image so the SBOM represents the same container
image being analyzed by Grype and Trivy.

The local SBOM is named:

```text
sbom.json
```

The generated SBOM follows the CycloneDX format.

## 5.5 Workflow Testing and Troubleshooting

Several workflow failures occurred during development.

### Docker image naming

Different workflows initially used:

```text
my-app:${{ github.sha }}
```

The image name was standardized to:

```text
study-room-test:latest
```

This made the scanner configuration consistent.

### Grype SARIF generation

An earlier Grype workflow used a minimum severity threshold that caused the scan action to return a failure when
high-severity vulnerabilities were found.

The workflow was updated to use:

```yaml
fail-build: false
```

This allows the report to be generated without automatically failing the workflow because of detected vulnerabilities.

An additional issue occurred when an empty SARIF file was uploaded. The upload failed because the JSON report was
incomplete.

The output format and output file were subsequently configured explicitly.

### Trivy workflow failures

Trivy successfully detected vulnerabilities in the container image.

Some workflow failures were expected because the scanner was configured to return exit code 1 when qualifying
vulnerabilities were detected.

This does not necessarily indicate that the scanner failed to run.

The distinction is:

- Scanner execution: successfully identifies vulnerabilities.
- Build policy: determines whether findings should fail the workflow.

### GitHub Actions versions

The workflows were updated during development to newer action versions.

The current Grype configuration uses:

- Checkout v5
- Anchore scan action v7
- CodeQL upload action v4

The Trivy configuration uses:

- Checkout v4 in the previously shared configuration
- Trivy action `@master`
- CodeQL upload action v3 in the previously shared configuration
- Upload artifact v4

The Trivy workflow should be checked for action-version consistency before the final evaluation.

---

# 6. Software Bill of Materials (SBOM)

## 6.1 What Is an SBOM?

A Software Bill of Materials is an inventory of software components included in an application or container image.

It identifies the packages and dependencies that make up the software being analyzed.

The SBOM helps the project understand what software is present before attempting to identify vulnerabilities.

## 6.2 Syft Implementation

Syft was selected to generate the SBOM.

The command used for the Docker image is:

```bash
sudo syft study-room-test:latest -o cyclonedx-json > sbom.json
```

The generated file is:

```text
sbom.json
```

The file contains information such as:

- Component names
- Component versions
- Component types
- Package identifiers
- CPE information when available
- Component relationships
- Dependency information

The generated SBOM was successfully loaded by the Python risk-analysis script.

## 6.3 Initial SBOM Results

The first successful analysis identified:

**3,179 software components.**

This demonstrates that the container contains a substantial number of software components beyond the application code
itself.

The SBOM is used as a reference when comparing vulnerability findings against the software inventory.

---

# 7. Vulnerability Scanning

## 7.1 Grype

Grype is used to identify known vulnerabilities in the Docker image.

The local scan command is:

```bash
sudo grype study-room-test:latest -o json > grype-results.json
```

The generated report is:

```text
grype-results.json
```

The Grype report includes:

- CVE identifiers
- Package names
- Installed versions
- Severity classifications
- CVSS information
- EPSS information when available
- Available fixes
- Vulnerability descriptions
- References and advisories

The initial Grype report contained:

**268 vulnerability matches.**

Grype also provides a built-in `--fail-on` option.

An earlier Python scanner script used this option to select a severity threshold.

An important distinction was identified during development: `--fail-on` controls the process exit status. It does not
filter the displayed vulnerability findings.

## 7.2 Trivy

Trivy is used as the second vulnerability scanner.

The local scan command is:

```bash
sudo trivy image \
--format json \
--output trivy-results.json \
study-room-test:latest
```

The generated report is:

```text
trivy-results.json
```

The Trivy report includes:

- Vulnerability identifiers
- Package names
- Installed versions
- Severity classifications
- CVSS information when available
- Fixed versions when available
- Vulnerability descriptions
- References
- Package identifiers

Trivy is configured to focus on critical and high vulnerabilities in the GitHub Actions security reporting workflow.

The full JSON report is retained for the Python analysis.

## 7.3 Why Two Scanners Are Used

Using two vulnerability scanners provides an opportunity to compare their results.

Grype and Trivy may use different vulnerability databases, matching approaches, and severity information.

Consequently, they may not identify exactly the same vulnerabilities.

The project combines their results to:

- Identify overlapping vulnerabilities.
- Identify findings unique to Grype.
- Identify findings unique to Trivy.
- Reduce duplicate records.
- Provide additional context when prioritizing vulnerabilities.

---

# 8. Python Risk Prioritization System

## 8.1 Purpose

A custom Python script was developed to combine vulnerability information from Grype and Trivy and produce a prioritized
vulnerability report.

The script is located at:

```text
risk_analysis/prioritize_findings.py
```

It reads three input files:

```text
grype-results.json
trivy-results.json
sbom.json
```

It generates two reports:

```text
risk_analysis/prioritized-findings.json
risk_analysis/prioritized-findings.csv
```

## 8.2 Data Processing

The Python script performs several operations.

### Stage 1: Load JSON Reports

The script reads the Grype, Trivy, and Syft reports.

It extracts vulnerability and component information from the different report structures.

### Stage 2: Normalize Findings

The scanner reports use different JSON structures and field names.

The Python script extracts the information needed for comparison and organizes it into a common finding structure.

### Stage 3: Deduplicate Findings

The script compares findings using:

- CVE identifier
- Package name
- Installed package version

When Grype and Trivy identify the same vulnerability affecting the same package and installed version, the findings are
combined.

The record identifies both scanners rather than counting the same finding twice.

Different packages affected by the same CVE remain separate findings.

### Stage 4: Compare Against the SBOM

The script compares vulnerability package information with the software components identified by Syft.

This provides an additional field indicating whether the finding matches a component in the SBOM.

The matching process depends on package names and versions, so differences in package naming can affect the results.

### Stage 5: Calculate Risk Scores

Each finding receives a calculated risk score.

The factors used in the prioritization model include:

- Vulnerability severity
- CVSS information
- EPSS information when available
- Scanner agreement

The calculated score is used to rank findings from highest to lowest priority.

The score is a custom project measurement, not an official CVSS score.

The exact scoring weights and missing-data handling should be verified against the committed Python script before being
reported as final methodology.

## 8.3 Generated Reports

### JSON Report

The JSON report contains structured findings and analysis information.

It can be used by other scripts or applications for additional processing.

### CSV Report

The CSV report provides a spreadsheet-friendly version of the prioritized findings.

It can be opened in Microsoft Excel and used to:

- Sort by risk score.
- Filter by severity.
- Compare scanner coverage.
- Identify packages with available fixes.
- Select vulnerabilities for remediation.

## 8.4 Running the Script

From the EC2 project directory:

```bash
cd ~/cloud-security-project

python3 risk_analysis/prioritize_findings.py
```

The script requires the three JSON input files to be available in the expected locations.

---

# 9. Initial Experimental Results

The first complete risk analysis successfully processed the Grype, Trivy, and Syft JSON reports.

These are preliminary baseline results, not yet the final post-remediation evaluation.

## 9.1 Overall Results

| Measurement | Result |
|---|---:|
| Grype vulnerability matches | 268 |
| Combined unique findings | 279 |
| Detected by both scanners | 221 |
| SBOM components | 3,179 |

The combined dataset contains 279 unique CVE/package/version findings.

The results show that combining multiple scanners provides additional findings beyond those identified by either scanner
alone.

## 9.2 Scanner Comparison

| Scanner coverage | Findings | Percentage |
|---|---:|---:|
| Both scanners | 221 | 79.2% |
| Grype only | 47 | 16.8% |
| Trivy only | 11 | 3.9% |
| **Total** | **279** | **100%** |

### Interpretation

Approximately 79.2% of the combined findings were detected by both Grype and Trivy.

Grype identified 47 findings that were not identified by Trivy in the combined dataset.

Trivy identified 11 findings that were not identified by Grype.

This demonstrates the value of using multiple scanners because each tool can identify findings that the other tool does
not report.

The 79.2% figure represents overlap in the combined dataset. It should not be interpreted as a formal scanner accuracy
measurement because there is no independently verified ground-truth vulnerability dataset.

## 9.3 Severity Distribution

| Severity | Number of findings |
|---|---:|
| Critical | 1 |
| High | 93 |
| Medium | 93 |
| Low | 91 |
| Unknown | 1 |
| **Total** | **279** |

The majority of findings were classified as High, Medium, or Low.

There was one Critical finding.

This demonstrates why prioritization is useful: a large number of findings can make it difficult to determine which
vulnerabilities should be investigated first.

## 9.4 Risk Score Distribution

| Measurement | Score |
|---|---:|
| Highest risk score | 79.47 |
| Lowest risk score | 0.05 |
| Average risk score | 47.36 |

The highest-ranked finding was:

| Field | Value |
|---|---|
| CVE | CVE-2026-6653 |
| Package | libxml2 |
| Severity | Critical |
| Risk score | 79.47 |
| Scanner coverage | Grype and Trivy |

Other high-ranked findings included:

| CVE | Package | Severity | Risk score |
|---|---|---|---:|
| CVE-2026-6653 | libxml2 | Critical | 79.47 |
| CVE-2026-16742 | libsystemd0 | High | 68.41 |
| CVE-2026-16742 | libudev1 | High | 68.41 |
| CVE-2026-115506 | libexpat1 | High | 68.19 |
| CVE-2026-74860 | libxml2 | High | 67.63 |
| CVE-2026-76642 | bsdutils | High | 67.54 |

These findings provide starting points for selecting vulnerabilities to investigate and remediate.

---

# 10. Issues Encountered and Resolutions

The project encountered several implementation problems.

## 10.1 Docker Permissions

**Problem:** Docker returned a permission-denied error when accessing the Docker socket.

**Resolution:** Docker commands were executed with `sudo`.

## 10.2 OpenCV Container Dependency

**Problem:** The application failed to start because the container was missing the `libxcb.so.1` library.

**Resolution:** Required system dependencies were installed in the Docker environment.

## 10.3 GitHub Authentication

**Problem:** GitHub rejected the normal account password when pushing from EC2.

**Resolution:** A GitHub Personal Access Token was used for HTTPS authentication.

A 403 permission error also required checking repository access and token permissions.

## 10.4 Docker Image Naming

**Problem:** The workflows used inconsistent image names and tags.

**Resolution:** The scanner workflows were standardized around:

```text
study-room-test:latest
```

## 10.5 Grype Workflow Failure

**Problem:** The Grype workflow failed when vulnerabilities exceeded the configured severity threshold.

**Resolution:** The workflow was changed to:

```yaml
fail-build: false
```

This separates vulnerability reporting from build failure policy.

## 10.6 SARIF Upload Failure

**Problem:** GitHub rejected an empty or incomplete SARIF file.

**Resolution:** Grype output configuration was adjusted to explicitly generate a SARIF report.

## 10.7 Trivy Workflow Exit Code

**Problem:** The Trivy workflow returned exit code 1.

**Resolution/Interpretation:** Trivy was configured to fail when Critical or High findings were detected. A nonzero exit
code is therefore an expected policy outcome when qualifying findings exist, rather than proof that the scan itself
failed.

---

# 11. Project Documentation and Repository Organization

The project documentation has been developed alongside the implementation.

The intended repository structure is:

```text
cloud-security-project/
│
├── .github/
│ └── workflows/
│ ├── Grype-Scan.yml
│ ├── Secuirty-scan.yml
│ └── SBOM-Generation.yml
│
├── Study-Room-Site-main/
│ ├── app.py
│ ├── detectionTest.py
│ ├── requirements.txt
│ ├── static/
│ ├── templates/
│ └── ...
│
├── risk_analysis/
│ ├── prioritize_findings.py
│ ├── prioritized-findings.json
│ └── prioritized-findings.csv
│
├── run_grype/
│
├── Dockerfile
├── RISK-ANALYSIS.md
├── PROJECT-IMPLEMENTATION.md
├── grype-results.json
├── trivy-results.json
└── sbom.json
```

The structure is representative of the project organization. The actual committed repository should be checked for exact
filenames and locations.

Generated reports should be retained as reproducible experiment artifacts. Large or changing reports may be better
stored as GitHub Actions artifacts rather than committed repeatedly.

---

# 12. Instructor Feedback and Remaining Requirements

The instructor provided feedback identifying the next implementation and research requirements.

The following table tracks those requirements.

| Requirement | Current status | Remaining work |
|---|---|---|
| 1. Commit triggers Docker build, SBOM, scans, and saved reports | Partially demonstrated | Verify one commit runs all
workflows and retains all required artifacts |
| 2. Record dependency, scanner, and application versions | In progress | Record exact versions and application/image
identification |
| 3. Describe six vulnerability findings | In progress | Select six findings and document CVEs, packages, severity, and
fixes |
| 4. Prioritize, fix vulnerabilities, and compare before/after | In progress | Apply selected fixes and repeat the scans
|
| 5. Dependency-Track and malicious-dependency analysis | Incomplete | Evaluate Dependency-Track, investigate malicious
dependency detection, and justify pipeline overhead |
| 6. Owners, due dates, and AWS budget | Needs verification | Update task assignments, deadlines, and actual AWS charges
|
| 7. Update Google Drive with project materials | Needs verification | Verify code, scripts, README, dependencies, and
documentation are shared |

## 12.1 Automated Pipeline Demonstration

The final demonstration should show one GitHub commit triggering:

1. Docker image building.
2. Syft SBOM generation.
3. Grype vulnerability scanning.
4. Trivy vulnerability scanning.
5. Saving the generated reports.

The team should retain the workflow run URL and artifacts as evidence.

## 12.2 Version Reproducibility

The final results must record:

- Docker version.
- Syft version.
- Grype version.
- Trivy version.
- Python version.
- Application version or Git commit.
- Docker image identifier.
- Relevant dependency versions.

The scanner versions and image identity should be associated with each experimental run.

## 12.3 Six Vulnerability Findings

The final paper should include six actual findings from the generated reports.

For each finding, record:

- CVE identifier.
- Affected package.
- Installed version.
- Severity.
- CVSS score, when available.
- EPSS score, when available.
- Grype and Trivy detection status.
- Available fixed version.
- Whether the finding matches the SBOM.
- Calculated risk score.

The findings should come directly from the actual JSON reports.

## 12.4 Vulnerability Remediation

The team should select vulnerabilities with available fixes.

The remediation process should include:

1. Record the original finding.
2. Identify the affected dependency or base image.
3. Apply an appropriate update.
4. Rebuild the Docker image.
5. Regenerate the SBOM.
6. Run Grype.
7. Run Trivy.
8. Execute the Python analysis again.
9. Compare the before-and-after results.

The comparison should identify which vulnerabilities disappeared, remained, or changed severity.

A vulnerability should not be considered resolved simply because one scanner no longer reports it. Both scanner results
and package versions should be examined.

## 12.5 Dependency-Track and Malicious Dependencies

The original proposal included Dependency-Track and malicious-dependency detection.

These areas still require evaluation.

Dependency-Track can be considered for SBOM ingestion and ongoing component vulnerability management.

The team should also distinguish between:

- Known vulnerabilities in legitimate packages.
- Outdated dependencies.
- Potentially malicious packages.
- Packages that may have been compromised.

Grype and Trivy primarily identify known vulnerabilities. Their vulnerability findings alone do not establish whether a
dependency is malicious.

If malicious-dependency analysis is not implemented, the final paper must clearly identify it as a limitation rather
than claim that the scanners detect malicious packages.

## 12.6 Pipeline Overhead

The final evaluation should measure:

- Docker build duration.
- Syft SBOM generation duration.
- Grype scan duration.
- Trivy scan duration.
- Python risk-analysis duration.
- Total pipeline duration.

These measurements can be used to justify the computational and execution overhead introduced by automated security
analysis.

## 12.7 Project Budget and Responsibilities

The project schedule should identify remaining tasks, responsible team members, and due dates.

The proposed AWS budget should also be compared with actual AWS charges.

---

# 13. Final Evaluation Metrics

The final research evaluation should use fresh scan results after the implementation and remediation work is complete.

The following measurements are planned:

| Metric | Purpose |
|---|---|
| Total Grype findings | Measures findings identified by Grype |
| Total Trivy findings | Measures findings identified by Trivy |
| Combined unique findings | Measures deduplicated vulnerability records |
| Scanner agreement | Measures overlapping findings |
| Grype-only findings | Measures Grype-specific findings |
| Trivy-only findings | Measures Trivy-specific findings |
| Severity distribution | Measures vulnerability severity |
| Average risk score | Measures average calculated priority |
| Highest risk score | Identifies the highest-priority finding |
| SBOM component count | Measures software inventory size |
| SBOM matching | Measures vulnerability-to-inventory matches |
| Vulnerabilities remediated | Measures the effect of dependency updates |
| Pipeline duration | Measures automated scanning overhead |
| Workflow success rate | Measures pipeline reliability |

Where possible, the evaluation should also compare the number of findings before and after remediation.

The final metrics should be tied to the exact image version, source commit, scanner versions, and scan date.

---

# 14. Current Project Accomplishments

The following work has been completed or demonstrated:

- Established an AWS EC2 Ubuntu development environment.
- Configured the project directory and GitHub repository.
- Built the Flask application into a Docker image.
- Resolved Docker permission problems.
- Resolved missing OpenCV system dependencies.
- Installed Syft, Grype, and Trivy.
- Generated a CycloneDX SBOM.
- Generated Grype JSON vulnerability results.
- Generated Trivy JSON vulnerability results.
- Created GitHub Actions workflows for the three tools.
- Standardized the Docker image tag.
- Configured SARIF reporting for GitHub Security.
- Configured the Trivy workflow to enforce Critical and High severity thresholds.
- Configured Grype reporting to avoid failing the workflow solely because vulnerabilities were found.
- Developed a Python risk-analysis script.
- Combined Grype and Trivy findings.
- Deduplicated matching vulnerability records.
- Compared findings against the Syft SBOM.
- Calculated vulnerability risk scores.
- Generated prioritized JSON and CSV reports.
- Performed an initial scanner comparison.
- Documented the risk-analysis implementation.
- Prepared project implementation documentation.
- Uploaded project changes to GitHub, as reported during development.

---

# 15. Next Steps and Team Priorities

The remaining work should be completed in this order.

| Priority | Task | Expected deliverable |
|---|---|---|
| 1 | Rebuild the Docker image and generate fresh reports | Updated SBOM, Grype JSON, and Trivy JSON |
| 2 | Record software and scanner versions | Reproducibility record |
| 3 | Select six vulnerability findings | Six documented vulnerability examples |
| 4 | Apply selected dependency fixes | Updated Docker image and dependency versions |
| 5 | Perform before-and-after scans | Remediation comparison |
| 6 | Evaluate Dependency-Track and malicious dependency analysis | Documented evaluation and limitations |
| 7 | Measure pipeline overhead | Execution-time measurements |
| 8 | Verify GitHub Actions artifact retention | Workflow run evidence |
| 9 | Update Google Drive | Shared code, scripts, README, and documentation |
| 10 | Review AWS charges and task assignments | Budget and responsibility record |
| 11 | Collect final metrics | Final experimental results |
| 12 | Complete the research manuscript | Final paper and demonstration |

---

# 16. Conclusion

The project has progressed from an initial cloud development environment and manual vulnerability scanning setup to a
working multi-tool container security analysis pipeline.

The implementation combines Docker, Syft, Grype, Trivy, GitHub Actions, and Python to automate the identification and
prioritization of vulnerabilities in a cloud-native application.

The initial experiment generated an SBOM containing 3,179 components and identified 279 combined vulnerability findings.
Of these, 221 were detected by both Grype and Trivy, demonstrating substantial overlap while also showing that each
scanner contributes additional findings.

The custom Python analysis provides a way to organize these results and rank findings using a project-defined risk
score.

The next phase is to improve the experimental evidence through vulnerability remediation, repeatable scanning, version
recording, pipeline performance measurements, and final evaluation.

The project has established its core technical implementation. The remaining work focuses on validating the solution,
documenting its limitations, measuring its effectiveness, and preparing the final research paper.