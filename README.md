# Automated Security Checks Inside CI/CD

A small FastAPI app with a GitHub Actions pipeline that checks security on every push and pull request. Passing unit tests does not mean code is secure.

## Pipeline jobs
| Job | Tool | Purpose |
|---|---|---|
| test | pytest | Checks the app works |
| secrets-scan | Gitleaks | Finds committed secrets |
| dependency-scan | Trivy | Finds vulnerable packages |
| image-scan | Docker, Trivy | Finds vulnerabilities in the image |

## Tests I ran
- A fake API key on a test branch: Gitleaks failed the run.
- PyYAML 5.3 on a test branch: Trivy reported CVE-2020-1747.
- Real finding: the image had setuptools 70.3.0 (CVE-2025-47273). I removed setuptools and pip, and the scan passed.

## Limitations
- Only HIGH and CRITICAL flaws fail the build.
- The image scan ignores flaws with no available fix.
- Scans run after code is pushed, so a leaked secret must still be rotated.
- A failed check does not block merging unless branch protection is enabled.

## Proof
### Gitleaks catches a fake secret
![Gitleaks failure](docs/gitleaks.png)

### Trivy catches a vulnerable package
![Dependency scan](docs/trivy-deps.png)

### Real finding in the Docker image
![Image scan](docs/trivy-image.png)

### All checks passing after the fix
![All green](docs/all-green.png)

## Proof
### Gitleaks catches a fake secret
![Gitleaks failure](docs/gitleaks.png)

### Trivy catches a vulnerable package
![dependency-scan  failed](docs/trivy-deps.png)

### Real finding in the Docker image
![image-scan failed](docs/trivy-image.png)

### All checks passing after the fix
![All green](docs/all-green.png)

## Proof
### Gitleaks catches a fake secret
![Gitleaks failure](docs/gitleaks.png)

### Trivy catches a vulnerable package
![dependency-scan  failed](docs/trivy-deps.png)

### Real finding in the Docker image
![image-scan failed](docs/trivy-image.png)

### All checks passing after the fix
![All green](docs/all-green.png)
