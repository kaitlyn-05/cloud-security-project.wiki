# Trivy Installation and Container Security Scanning

## 1. Overview

As part of the project **Risk-Based Detection of Vulnerable and Malicious Dependencies in Cloud-Native Software Supply Chains**, Trivy was used to scan a Docker container image for known vulnerabilities and potential security issues.

Trivy is an open-source security scanner that can inspect container images, operating system packages, application dependencies, and exposed secrets. It provides security findings that can be used to evaluate risk and identify components that may require remediation.

The work documented here was performed on an AWS EC2 instance running Ubuntu.

## 2. Environment

| Component | Details |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Compute environment | EC2 instance |
| Operating system | Ubuntu |
| Container platform | Docker |
| Application | Flask-based Study Room application |
| Docker image | `study-room-test:latest` |
| Scanner | Trivy |
| Scan report | `trivy-results.json` |

## 3. Trivy Installation

Trivy can be installed on Ubuntu using Aqua Security's official Debian package repository.

### Step 1: Install required utilities

The following commands update Ubuntu's package information and install the utilities required to configure the repository.

```bash
sudo apt-get update
sudo apt-get install -y wget gnupg
```

- `apt-get update` refreshes the package index.
- `wget` downloads files from the internet.
- `gnupg` provides cryptographic key-management utilities.

### Step 2: Download the repository signing key

```bash
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
```

This downloads the repository's public signing key, converts it to the required format, and saves it in Ubuntu's keyring directory.

The signing key allows the package manager to verify packages signed by the corresponding trusted key.

### Step 3: Add the Trivy repository

```bash
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | \
  sudo tee /etc/apt/sources.list.d/trivy.list
```

This creates a repository configuration file so Ubuntu can retrieve Trivy packages.

### Step 4: Install Trivy

```bash
sudo apt-get update
sudo apt-get install -y trivy
```

The package index is refreshed to include the new repository, and Trivy is installed.

### Step 5: Verify the installation

```bash
trivy --version
```

This command displays the installed Trivy version and confirms that the command is available.

## 4. Docker Image Scanning

After installation, Trivy was used to scan the Docker image built for the Study Room application.

### Step 1: Run a vulnerability scan

```bash
sudo trivy image study-room-test:latest
```

This command scans the local Docker image and displays the results in the terminal.

The scan can identify vulnerabilities in operating system packages and application dependencies. Trivy can also perform secret detection to identify potentially exposed credentials or other sensitive information.

### Step 2: Generate a JSON report

To save the results for later analysis, the following command was executed:

```bash
sudo trivy image \
  --format json \
  --output trivy-results.json \
  study-room-test:latest
```

The command performs the following operations:

- `sudo` runs the scan with administrator privileges.
- `trivy image` selects the container-image scanner.
- `--format json` requests machine-readable JSON output.
- `--output trivy-results.json` saves the report to a file.
- `study-room-test:latest` identifies the image being scanned.

JSON output makes it possible to analyze the results programmatically, calculate severity counts, and integrate the scan into automated security workflows.

### Step 3: Verify the report

```bash
ls -lh trivy-results.json
```

The command confirmed that the report was created.

Observed output:

```text
-rw-r--r-- 1 root root 1.1M Oct 28 18:12 trivy-results.json
```

The report was approximately 1.1 MB and was owned by `root`, because the scan was run with `sudo`.

The report's size confirms that output was written to disk, but vulnerability counts must be extracted from the report before drawing conclusions about the scan's findings.

## 5. Initial Scan Observations

The scan output included the following messages:

```text
INFO    [vuln] Vulnerability scanning is enabled
INFO    [secret] Secret scanning is enabled
INFO    Detected OS family="debian" version="13.7"
INFO    [debian] Detecting vulnerabilities... os_version="13" pkg_num=127
INFO    Number of language-specific files num=1
INFO    [python-pkg] Detecting vulnerabilities...
WARN    Using severities from other vendors for some vulnerabilities.
```

These messages establish that:

1. Vulnerability scanning was enabled.
2. Secret scanning was enabled.
3. Trivy identified Debian 13.7 as the container's operating system.
4. Trivy evaluated 127 operating-system packages for vulnerability detection.
5. Trivy detected a language-specific file and began Python package vulnerability detection.
6. Trivy displayed a warning that some vulnerability severity ratings came from other vendors.

The output does not, by itself, establish how many vulnerabilities were found. The saved JSON report must be inspected to determine the actual findings.

## 6. Understanding the Results

The JSON report can be analyzed to identify findings by severity.

Typical severity categories include:

- **Critical:** Findings requiring urgent investigation.
- **High:** Significant findings that should be prioritized.
- **Medium:** Findings requiring risk assessment and remediation planning.
- **Low:** Lower-severity findings that should still be documented.
- **Unknown:** Findings for which a severity classification is unavailable.

Severity is only one factor in determining risk. The project will also consider whether a fix exists, whether the vulnerable functionality is reachable in the application, and whether exploitation is practical.

A vulnerability should not automatically be considered exploitable merely because Trivy reports it.

### Extracting vulnerability counts

The following Python script reads the saved report and counts vulnerability findings by severity:

```bash
sudo python3 - <<'PY'
import json
from collections import Counter

with open("trivy-results.json") as f:
    report = json.load(f)

counts = Counter()

for result in report.get("Results", []):
    for vuln in result.get("Vulnerabilities") or []:
        counts[vuln.get("Severity", "UNKNOWN")] += 1

print("Vulnerability findings by severity:")
for severity in ["CRITICAL", "HIGH", "MEDIUM", "LOW", "UNKNOWN"]:
    print(f"{severity}: {counts[severity]}")

print("Total:", sum(counts.values()))
PY
```

This script reads the report without modifying the Docker image. It counts reported vulnerability findings, not necessarily unique CVEs, and does not count secret findings.

## 7. Role in the Supply-Chain Security Project

Trivy is one component of the project's multi-tool security pipeline.

| Tool | Primary purpose |
|---|---|
| Syft | Generates a Software Bill of Materials (SBOM). |
| Grype | Scans container images or SBOMs for known vulnerabilities. |
| Trivy | Scans container images and application dependencies for vulnerabilities and other security issues. |

Using multiple tools allows the team to compare results, investigate discrepancies, and develop a more informed risk-prioritization process.

Trivy's JSON output can later be used in scripts that organize findings by severity and other available metadata.

## 8. Future Improvements

The following activities remain part of the planned project work:

1. Review the actual vulnerability findings and severity counts.
2. Investigate Critical and High findings and determine whether fixes are available.
3. Record scan metadata, including the image tag, date, duration, and finding counts.
4. Rebuild and rescan the image after approved dependency updates.
5. Compare Trivy's findings with Grype's results.
6. Integrate Trivy into GitHub Actions so scans run automatically on code changes.
7. Evaluate whether risk prioritization reduces unnecessary alerts while identifying important vulnerabilities.

## 9. Conclusion

Trivy was used to scan the Study Room Docker image on an AWS EC2 Ubuntu instance. The scan identified the container operating system, inspected operating-system packages, began scanning Python dependencies, and produced a JSON report approximately 1.1 MB in size.

The saved report provides a starting point for vulnerability analysis and future automation. The next step is to extract the actual findings, assess their risk, and compare them with results from the other security tools in the project.
