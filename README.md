# OWASP ZAP DAST Lab – Juice Shop

A hands-on **Dynamic Application Security Testing (DAST)** lab using **OWASP ZAP** and the intentionally vulnerable **OWASP Juice Shop** application. The lab is designed for Ubuntu EC2 and runs both tools with Docker.

## Learning objectives

By completing this lab, you will be able to:

- Explain DAST and how it differs from SAST.
- Deploy OWASP Juice Shop using Docker.
- Run a ZAP Baseline Scan (passive scanning).
- Run a ZAP Full Scan (active scanning).
- Generate and review HTML security reports.
- Understand alert risk levels and discuss remediation.

## Lab architecture

Both containers join a dedicated Docker network. ZAP reaches Juice Shop using its container name, so the scan target is:

`http://juice-shop:3000`

The application is also published on the EC2 host at port `3000` so that you can open it in a browser.

| Component | Docker image | Port |
|---|---|---:|
| OWASP Juice Shop | `bkimminich/juice-shop` | 3000 |
| OWASP ZAP | `zaproxy/zap-stable` | No host port required for CLI scans |

## Requirements

- Ubuntu EC2 instance (or another Ubuntu host)
- SSH access and sudo privileges
- Docker installed
- Inbound TCP port 3000 allowed from **your own public IP** if you want to access Juice Shop from your browser
- Enough free disk space for Docker images and scan reports

> **Safety:** Juice Shop is deliberately vulnerable. Do not expose it publicly or deploy it in production. Restrict access to your own IP and stop the container when the lab is finished. Only scan systems that you own or have explicit permission to test. Active scans send attack traffic and may modify application data.

## 1. Install Docker on Ubuntu

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker
```

Verify:

```bash
docker --version
docker ps
```

If Docker commands still require sudo, log out and reconnect to SSH, then try again.

## 2. Create a Docker network

```bash
docker network create zap-network
```

## 3. Deploy OWASP Juice Shop

Pull the official image:

```bash
docker pull bkimminich/juice-shop
```

Run the application:

```bash
docker run -d \
  --name juice-shop \
  --network zap-network \
  -p 3000:3000 \
  --restart unless-stopped \
  bkimminich/juice-shop
```

Check the container and logs:

```bash
docker ps
docker logs juice-shop
```

Open the application in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Replace `YOUR_EC2_PUBLIC_IP` with your instance's public IPv4 address. If the page does not load, check that the EC2 security group allows TCP 3000 from your IP and that the container is running.

## 4. Pull the OWASP ZAP image

```bash
docker pull zaproxy/zap-stable
```

ZAP will run as a temporary container for each scan. It does not need a public EC2 security-group port for these command-line scans.

## 5. Create a report directory

```bash
mkdir -p ~/zap-reports
cd ~/zap-reports
```

## 6. Run a ZAP Baseline Scan

A **Baseline Scan** performs a traditional spider crawl and passive security checks. It observes application responses and looks for potential issues; it does **not** perform active attack testing.

Examples of passive checks include:

- Missing or weak security headers
- Cookie configuration concerns
- Information disclosure
- Other security observations detectable from normal HTTP responses

Run:

```bash
docker run --rm \
  --network zap-network \
  -v "$PWD:/zap/wrk/:rw" \
  zaproxy/zap-stable \
  zap-baseline.py \
  -t http://juice-shop:3000 \
  -r zap-baseline-report.html
```

The HTML report is saved on the EC2 host at:

```text
~/zap-reports/zap-baseline-report.html
```

## 7. Run a ZAP Full Scan

A **Full Scan** includes crawling and passive checks, then performs active security tests by sending attack payloads to the target. It can take longer and may change data or affect the target application.

Run this only against your isolated Juice Shop lab:

```bash
docker run --rm \
  --network zap-network \
  -v "$PWD:/zap/wrk/:rw" \
  zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://juice-shop:3000 \
  -r zap-full-report.html
```

The report is saved at:

```text
~/zap-reports/zap-full-report.html
```

## 8. Baseline Scan vs Full Scan

| Feature | Baseline Scan | Full Scan |
|---|---|---|
| Crawls the website | Yes | Yes |
| Passive security checks | Yes | Yes |
| Active attack tests | No | Yes |
| Typical runtime | Usually shorter | Usually longer |
| Potential to affect application data | Low | Higher |
| Best suited for | Routine checks and CI pipelines | Authorized security testing in a test environment |

**Simple explanation:** Baseline Scan is like inspecting a building without trying to break in. Full Scan is like an authorized penetration tester actively testing doors, windows and entry points to find weaknesses.

A Baseline Scan is not a guarantee that an application is secure. A Full Scan also cannot guarantee that every vulnerability will be found.

## 9. Understand the HTML report

Open the downloaded HTML report in a browser. ZAP groups alerts by risk:

| Risk | Meaning |
|---|---|
| High | Potentially serious issue requiring prompt investigation |
| Medium | Meaningful weakness that should be investigated |
| Low | Lower-impact issue or security hardening recommendation |
| Informational | Observation that may help with security review |

An alert is a finding to investigate, not automatically proof that the application is exploitable. Review the evidence, affected URL, request and response, and recommended solution.

## 10. Download reports from EC2 to your computer

Run this command from your **local computer**, not from the EC2 SSH session. Replace the key path and public IP:

```bash
scp -i your-key.pem \
  ubuntu@YOUR_EC2_PUBLIC_IP:~/zap-reports/zap-baseline-report.html .
```

For the Full Scan report:

```bash
scp -i your-key.pem \
  ubuntu@YOUR_EC2_PUBLIC_IP:~/zap-reports/zap-full-report.html .
```

Open the downloaded HTML files in your browser.

## 11. Useful Docker commands

```bash
# List running containers
docker ps

# View Juice Shop logs
docker logs juice-shop

# Stop Juice Shop
docker stop juice-shop

# Start Juice Shop
docker start juice-shop

# Remove Juice Shop container
docker rm -f juice-shop

# Remove the lab network (only after containers are removed)
docker network rm zap-network
```

## Student practical tasks

1. Deploy Juice Shop and confirm that it opens in a browser.
2. Run the ZAP Baseline Scan.
3. Open the Baseline HTML report and record at least five alerts.
4. Run the ZAP Full Scan in the lab environment.
5. Compare the two reports. Which additional findings appeared after active scanning?
6. Select two alerts and explain their impact and possible remediation.
7. Explain why active scans should not be run against production systems without authorization and preparation.

## Key concepts

- **DAST:** Tests a running application from the outside, by interacting with it over the network.
- **SAST:** Examines source code or compiled code without needing to attack a running application.
- **Passive scanning:** Observes traffic and responses without sending attack payloads.
- **Active scanning:** Sends crafted requests to test whether vulnerabilities can be triggered.

## Official resources

- [OWASP ZAP – Docker documentation](https://www.zaproxy.org/docs/docker/)
- [ZAP Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP Full Scan](https://www.zaproxy.org/docs/docker/full-scan/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [Juice Shop documentation](https://pwning.owasp-juice.shop/)

---

**Lab:** OWASP ZAP + OWASP Juice Shop  
**Environment:** Ubuntu EC2 + Docker  
**Category:** DevSecOps – Dynamic Application Security Testing (DAST)
