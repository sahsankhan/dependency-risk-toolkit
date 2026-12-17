# Dependency Risk Toolkit

Dependency Risk Toolkit is a Python project for Java and Maven applications. It creates a Software Bill of Materials (SBOM), sends the SBOM to OWASP Dependency-Track, and helps teams review, report, and reduce third-party dependency risks.

The project uses CycloneDX to identify the libraries used by an application and Dependency-Track to match those libraries with known vulnerabilities. It can work across one project or across a GitLab portfolio.

## What This Project Does

- Builds a CycloneDX BOM for Java/Maven projects.
- Uploads BOM files to Dependency-Track.
- Finds vulnerabilities in direct and transitive dependencies.
- Compares vulnerability findings between builds.
- Identifies newly introduced vulnerable dependencies.
- Reports newly disclosed CVEs on existing dependencies separately.
- Warns or blocks builds when CVSS scores pass a set threshold.
- Posts a formatted Jira comment for important new risks.
- Emails scan summaries to the developer who made the commit.
- Generates CSV and Excel reports for the full project portfolio.
- Reviews all branches and supports scheduled portfolio reports.

## Main Concepts

### Dependency Tracker

A dependency tracker records the third-party libraries used by an application and links them to security findings. This project uses Dependency-Track as the central tracking system.

### Software Bill of Materials (SBOM)

An SBOM is a list of software components included in an application. This project creates an SBOM in CycloneDX JSON format. The SBOM includes direct dependencies and transitive dependencies resolved by Maven.

### Direct and Transitive Dependencies

A direct dependency is listed in the project POM file. A transitive dependency is added by another dependency. Both types are important because a safe direct library can still include a vulnerable library.

### CVSS Score

The Common Vulnerability Scoring System (CVSS) gives a vulnerability a score from low to critical. The project supports two CVSS settings:

- `CVSS_THRESHOLD` adds a Jira nudge for newly introduced vulnerabilities.
- `BLOCK_THRESHOLD` or `SECURITY_CVE_MAX_CVSS` can stop a build when a new finding is above the limit.

### Dependency Vulnerability Management

Dependency vulnerability management means finding known risks, understanding their impact, choosing a fixed version, and confirming that the vulnerability is resolved in a later scan.

## Project Files

| File | Purpose |
| --- | --- |
| `dt_common.py` | Shared configuration, Dependency-Track API methods, and report helpers |
| `dt_onboard_repos.py` | Finds Java/Maven GitLab projects and uploads their initial BOMs |
| `dt_scan_and_notify.py` | Runs a per-build scan, compares findings, and sends notifications |
| `dt_scan_all_branches.py` | Scans every branch of one project or every Java/Maven project |
| `dt_generate_vuln_report.py` | Creates a portfolio or project vulnerability report in CSV format |
| `dt_email_vuln_report.py` | Creates an Excel report and sends it by email |
| `dt_threshold_analysis.py` | Reviews possible block-threshold levels using real portfolio findings |
| `requirement.txt` | Python package requirements |

## Requirements

- Python 3.8 or newer
- Java and Maven
- Git
- An OWASP Dependency-Track server
- A GitLab project or GitLab access token for portfolio features
- Optional: Jira and SMTP access for Jira comments and email notifications

Install the Python packages:

```bash
python -m pip install -r requirement.txt
python -m pip install openpyxl
```

Maven must be available on the system `PATH`. The project uses the CycloneDX Maven plugin:

```text
org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom
```

## Configuration

Set credentials as environment variables or GitLab CI/CD variables. Keep API tokens and passwords private.

### Required for Most Scripts

| Variable | Description |
| --- | --- |
| `DTRACK_URL` | Dependency-Track server URL |
| `DTRACK_API_KEY` | Dependency-Track API key |

### Build Scan and Threshold Settings

| Variable | Default | Description |
| --- | --- | --- |
| `CVSS_THRESHOLD` | `8.0` | CVSS level used for Jira nudge comments |
| `BLOCK_THRESHOLD` | `9.0` | CVSS level used to block a build |
| `SECURITY_CVE_MAX_CVSS` | Not set | Optional alternative for `BLOCK_THRESHOLD` |
| `CACHE_DIR` | `.dtrack-cache` | Directory used to compare findings between builds |

`SECURITY_CVE_MAX_CVSS` is checked first. If it is not set, `BLOCK_THRESHOLD` is used.

### GitLab Settings

| Variable | Description |
| --- | --- |
| `GITLAB_URL` | GitLab server URL |
| `GITLAB_TOKEN` | GitLab token with project and repository read access |

GitLab settings are required for repository discovery and full branch scanning. They are optional for a single CI build.

### Jira Settings

| Variable | Description |
| --- | --- |
| `JIRA_URL` | Jira server URL |
| `JIRA_API_TOKEN` | Jira API token |
| `JIRA_USER_EMAIL` | Jira service account email |

Jira comments are posted only when a build introduces a vulnerable dependency above `CVSS_THRESHOLD` and the commit message contains a ticket reference such as `ABC-123`.

### SMTP Email Settings

| Variable | Default | Description |
| --- | --- | --- |
| `SMTP_HOST` | Required | SMTP server host |
| `SMTP_PORT` | `587` | SMTP server port |
| `SMTP_USER` | Not set | SMTP login name |
| `SMTP_PASSWORD` | Not set | SMTP password |
| `SMTP_FROM` | `dependency-track@co-ventech.example` | Sender email address |
| `SMTP_USE_STARTTLS` | `true` | Use STARTTLS when connecting |

The `GITHUB_TOKEN` variable is optional and is used when looking up fixed versions for GitHub Security Advisory (GHSA) findings.

## Recommended Setup

1. Start Dependency-Track and create a service account API key.
2. Configure a Java/Maven project to produce a CycloneDX SBOM.
3. Set the Dependency-Track environment variables.
4. Run a test build scan.
5. Review the project and branch in Dependency-Track.
6. Configure Jira and SMTP for optional notifications.
7. Run a portfolio onboarding or scheduled report job.

Never put real tokens or passwords directly in source code or a public CI configuration file.

## Usage

### Onboard GitLab Repositories

Discover all accessible Java/Maven projects through GitLab:

```bash
python dt_onboard_repos.py
```

Use a repository list instead:

```bash
python dt_onboard_repos.py --repo-list repos.txt
```

Check what would be discovered without uploading BOMs:

```bash
python dt_onboard_repos.py --dry-run
```

The repository list format is one project path per line:

```text
example-group/example-project
example-group/another-project
```

### Scan All Branches

Scan every branch of one project:

```bash
python dt_scan_all_branches.py --project example-group/example-project
```

Scan every Java/Maven project visible to the GitLab token:

```bash
python dt_scan_all_branches.py --all
```

Preview branch scans without uploading:

```bash
python dt_scan_all_branches.py --project example-group/example-project --dry-run
```

### Run a Per-Build Scan

The script reads build details from GitLab CI environment variables:

```bash
python dt_scan_and_notify.py
```

It builds and uploads the BOM, waits for Dependency-Track analysis, compares current findings with the previous build, sends notifications, and applies the block threshold.

The build can set `allow_failure: true` if security findings should warn without stopping the pipeline. The threshold logic remains in the Python script.

### Generate a CSV Report

For one project and its default branch:

```bash
python dt_generate_vuln_report.py --project example-project
```

For a specific branch:

```bash
python dt_generate_vuln_report.py --project example-project --branch main
```

For every known project:

```bash
python dt_generate_vuln_report.py --all
```

Use a custom output path:

```bash
python dt_generate_vuln_report.py --all --output portfolio.csv
```

The default output file is `vulnerability_report.csv`.

### Send a Portfolio Email Report

The Excel report is useful for weekly or monthly reviews:

```bash
python dt_email_vuln_report.py --to security@example.com,team@example.com
```

For one project:

```bash
python dt_email_vuln_report.py --project example-project --to security@example.com
```

The script sends an Excel attachment and includes a separate sheet for projects excluded in Dependency-Track.

### Analyze Block Thresholds

Review candidate thresholds with real portfolio data:

```bash
python dt_threshold_analysis.py
```

Choose a target number of additional findings:

```bash
python dt_threshold_analysis.py --current-threshold 9.0 --target-reduction 200
```

This is a decision-support report. The security owner should approve the final threshold.

## Build Workflow

A typical build workflow is:

1. Maven creates the project BOM.
2. The BOM is uploaded to Dependency-Track.
3. Dependency-Track analyzes all components.
4. The project retrieves active findings.
5. The script compares them with findings from the previous build.
6. Jira or email notifications are sent when needed.
7. The build is blocked only when the configured block threshold is exceeded.

Findings marked as `NOT_AFFECTED` or `FALSE_POSITIVE` in Dependency-Track are excluded from project findings. Review this status carefully before relying on a suppressed result.

## CI/CD Examples

The scripts can run in GitLab CI/CD scheduled pipelines or normal merge-request pipelines.

Suggested masked and protected CI variables include:

- `DTRACK_API_KEY`
- `GITLAB_TOKEN`
- `JIRA_API_TOKEN`
- `SMTP_PASSWORD`
- `GITHUB_TOKEN`

The same service identity and environment should be used consistently so project names and branch names match the Dependency-Track project records.

## Logging and Troubleshooting

Set the log level if needed:

```bash
set LOG_LEVEL=DEBUG
python dt_scan_and_notify.py
```

On Linux or macOS:

```bash
export LOG_LEVEL=DEBUG
python dt_scan_and_notify.py
```

Common checks:

- Confirm that `mvn` is available on `PATH`.
- Confirm that Maven can access the required repositories.
- Confirm that `target/bom.json` is created.
- Confirm that `DTRACK_URL` has no trailing slash.
- Confirm that the Dependency-Track API key has BOM upload and finding access.
- Confirm that GitLab read access is available for onboarding and branch scripts.
- Confirm that SMTP settings allow the account to send email.
- Add `--dry-run` before the first large repository or branch operation.

## Security Notes

- Use a dedicated service account instead of personal credentials.
- Restrict API tokens to the permissions they need.
- Store tokens as masked CI/CD variables.
- Do not commit `.dtrack-cache` scan results or generated reports if they contain sensitive project details.
- Review remediation advice. A recommended upgrade may require code or compatibility testing.
- Treat CVSS automation as a risk indicator, not as a complete security decision.

## Output Files

Depending on the command, the project may create:

- `target/bom.json`
- `vulnerability_report.csv`
- `vulnerability_report_YYYYMMDD.xlsx`
- `.dtrack-cache/<project>-<branch>-findings.json`

These files can contain dependency and vulnerability details. Store generated reports according to the organization's security policy.

## License

Add the project license information here if the repository has a license file.
