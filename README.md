# Privacy-Preserving CI/CD Pipeline

## 1. Project Overview

The **Privacy-Preserving CI/CD Pipeline** is a security automation project designed to identify security risks in source code before the application is accepted into the development workflow.

The project integrates Gitleaks, Semgrep, Open Policy Agent (OPA), and GitHub Actions to automate secret detection, source-code security scanning, and policy-based validation.

The pipeline automatically allows secure code and rejects code containing detected security violations.

## 2. Objectives

- Detect hardcoded passwords, API keys, and exposed secrets.
- Identify insecure coding practices and vulnerabilities.
- Automate security scanning using GitHub Actions.
- Apply security rules using Open Policy Agent.
- Prevent insecure code from passing the CI/CD pipeline.
- Improve code security through automated validation.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Git and GitHub | Source-code management |
| GitHub Actions | CI/CD automation |
| Gitleaks | Detects exposed secrets and credentials |
| Semgrep | Identifies insecure coding practices |
| Open Policy Agent (OPA) | Evaluates security policies |
| Python | Application security testing |
| Rego | Defines security policies |
| YAML | Configures GitHub Actions workflow |

## 4. System Architecture

The project follows this workflow:

1. Developer pushes source code to GitHub.
2. GitHub Actions automatically triggers the pipeline.
3. Gitleaks scans the repository for exposed secrets.
4. Semgrep scans the application source code for security issues.
5. The scan results are converted into JSON input.
6. OPA evaluates the results against the defined security policy.
7. The pipeline either passes or fails based on the policy decision.

## 5. Working of Each Tool

### Gitleaks – Secret Detection

Gitleaks scans the Git repository to identify exposed credentials, passwords, API keys, and other sensitive information.

A custom rule was also configured in `.gitleaks.toml` for demonstration purposes.

### Semgrep – Source Code Security

Semgrep performs static application security testing (SAST).

A custom rule was created in `.semgrep.yml` to detect hardcoded passwords in Python source code.

Example of insecure code:

```python
username = "admin"
password = "DemoPassword123"
```

Semgrep identifies this as a security finding and returns a failed scan status.

### Open Policy Agent (OPA) – Policy Validation

OPA is used to make security decisions based on the results from Gitleaks and Semgrep.

The security policy is written in Rego and stored in `policies/security.rego`.

The pipeline is allowed only when both security scans pass.

### GitHub Actions – Automation

GitHub Actions automatically executes the security workflow whenever code is pushed to the `main` branch or a pull request targets `main`.

The workflow is defined in `.github/workflows/security.yml`.

## 6. Project Directory Structure

```text
Privacy-CI-CD-Simple/
│
├── app/
│   ├── index.html
│   └── test.py
│
├── policies/
│   └── security.rego
│
├── .github/
│   └── workflows/
│       └── security.yml
│
├── .gitleaks.toml
├── .semgrep.yml
└── README.md
```

## 7. Implementation Steps

1. Created the project folder and application files using VS Code.
2. Installed and configured Gitleaks.
3. Created custom Gitleaks detection rules.
4. Installed and configured Semgrep.
5. Created a custom Semgrep rule to detect hardcoded passwords.
6. Installed Open Policy Agent.
7. Created a Rego security policy to validate scan results.
8. Initialized a local Git repository.
9. Created a GitHub repository and pushed the project.
10. Configured GitHub Actions to automate all security checks.
11. Integrated Gitleaks and Semgrep results with OPA.
12. Tested the pipeline using secure and insecure code.

## 8. Testing Scenarios

### Scenario 1: Secure Code

When the application contains no detected security violations:

- Gitleaks: Passed
- Semgrep: Passed
- OPA Decision: `true`
- Pipeline Status: Successful

### Scenario 2: Insecure Code

When the application contains a hardcoded password:

- Gitleaks: Passed, if no secret rule matches the test value.
- Semgrep: Failed
- OPA Decision: `false`
- Pipeline Status: Failed

GitHub Actions displays a red failure mark when the security policy rejects the code.

## 9. Expected Results

The project successfully demonstrates automated security validation.

- Secure code is allowed to pass the pipeline.
- Hardcoded passwords detected by Semgrep cause the security policy to reject the code.
- Gitleaks identifies exposed secrets according to its configured detection rules.
- OPA provides centralized policy-based decisions.
- GitHub Actions displays the pipeline execution status.

## 10. Advantages

- Automated security validation.
- Early detection of security issues.
- Reduced manual security checking.
- Centralized security policy enforcement.
- Easy integration with GitHub repositories.
- Clear pass and fail results.

## 11. Future Enhancements

- Integrate additional vulnerability-scanning tools.
- Add dependency vulnerability scanning.
- Generate automated security reports.
- Introduce notification alerts for failed pipelines.
- Extend scanning to infrastructure configuration files.

## 12. Conclusion

The Privacy-Preserving CI/CD Pipeline demonstrates how security tools can be integrated into an automated software development workflow.

By combining Gitleaks, Semgrep, OPA, and GitHub Actions, the project provides automated secret detection, source-code security analysis, and policy-based validation.

The pipeline helps ensure that code containing detected security violations is rejected before it passes the CI/CD validation process.

---

**Project Name:** Privacy-Preserving CI/CD Pipeline  
**Primary Tools:** Gitleaks, Semgrep, Open Policy Agent, GitHub Actions  
**Development Environment:** Windows 11, VS Code, GitHub