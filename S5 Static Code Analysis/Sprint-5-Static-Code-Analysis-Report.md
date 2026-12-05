# Sprint 5 Static Code Analysis — BJJ Fitness App

## 1. Tools Used

- **Programming languages:** Dart (Flutter), Kotlin (Android configuration), YAML (GitHub Actions).
- **SonarQube:** SonarQube Cloud — Advanced Security.
- **SonarQube execution:** GitHub Actions CI on Ubuntu, `main` branch.
- **Trivy:** Version 0.76.0; filesystem scan for vulnerabilities and misconfigurations.
- **Trivy execution:** Locally in VS Code using Windows PowerShell.

## 2. Required Metrics

### SonarQube

| Metric | Count / Status |
|---|---:|
| Bugs (reliability issues) | 0 |
| Vulnerabilities (security issues) | 0 |
| Code Smells (maintainability issues) | 0 |
| Security Hotspots | 0 |
| Quality Gate | Passed |

### Trivy

| Severity | Count |
|---|---:|
| CRITICAL | 0 |
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 0 |

## 3. Scope

- **SonarQube:** Scanned the Flutter application source code (`sonar.sources=lib`) and included tests from the `test` directory. Excluded generated files, build artifacts, `.git`, Pods, and generated Dart files. Coverage reporting was configured using `coverage/lcov.info`.
- **Trivy:** Scanned the repository filesystem for vulnerabilities and misconfigurations. Vulnerability results covered `pubspec.lock`, with no vulnerabilities detected. No supported configuration files were detected.

## 4. Trend

Compared with Sprint 4, reliability issues decreased from 4 to 0, while security issues, maintainability issues, and security hotspots remained at 0. Trivy continued to report no vulnerabilities across all four severity levels. Overall code coverage increased from 26.9% to 85.6%, and new code coverage increased from 45.32% to 94.54%. Overall code duplication decreased from 21.3% to 9.6%. The SonarQube Quality Gate changed from Failed to Passed.

## 5. Reflection (Short)

The main challenge this sprint was improving automated test coverage and addressing the remaining reliability issues. By expanding automated tests and improving CI coverage reporting, we exceeded the required 80% new code coverage threshold and passed the Quality Gate. In the future, we plan to focus on maintaining test coverage, reducing code duplication, and continuing automated security scans.

## Required Statement

“This static analysis was generated using automated tools during this sprint.”
