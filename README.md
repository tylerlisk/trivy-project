### Objective / Tools Used

**Objective:** Scan container images with Trivy on every build, track CVE status over time (new, active, mitigated, accepted), and open remediation tickets when a base image or dependency crosses a severity threshold. The goal is to turn one-off scan output into a managed vulnerability lifecycle: documented decisions, owners, expiry dates, and a measurable drop in exposure.

**Tools used:** Trivy (image scanning), Docker (multi-stage Alpine build), GitHub (Actions for CI and the security gate, Issues for remediation tickets), DefectDojo (triage, risk acceptance), Cloudflare Tunnel (runner to DefectDojo), Shell/curl (upload script), Python (prototype parser), Flask (sample app)
