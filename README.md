# Layer 7 WAF Defense Against PHP-to-Shell Exploits

## 1. Project Overview

This project demonstrates a Layer 7 Web Application Firewall (WAF) using ModSecurity, NGINX, and Containerlab.

The WAF protects a PHP Apache backend against suspicious requests and PHP-to-shell exploitation attempts.

## 2. Network Topology

Network: `10.0.1.0/24`

| Device | IP Address | Purpose |
|---|---|---|
| Attacker | 10.0.1.1 | Sends test requests |
| PHP Server | 10.0.1.2 | Backend web application |
| WAF | 10.0.1.3 | NGINX and ModSecurity |
| sw0 | Layer 2 bridge | Connects the devices |

## 3. Project Structure

- `lab.clab.yml` – Containerlab network topology
- `images/php/Dockerfile` – PHP backend image
- `images/php/index.php` – PHP test homepage
- `images/modsec/Dockerfile` – ModSecurity WAF image
- `rules/custom_rules.conf` – Custom ModSecurity security rules

## 4. Build Docker Images

```bash
sudo docker build -t custom-php:latest ./images/php
sudo docker build -t custom-waf:latest ./images/modsec
```

## 5. Deploy the Lab

```bash
sudo containerlab deploy -t lab.clab.yml
```

## 6. Security Testing Results

### Test 1: Legitimate Traffic

Request: `GET /index.php?page=home`

Expected response: HTTP 200 OK

Actual response: HTTP 200 OK

Result: PASS

### Test 2: Malformed Multipart Content-Type

Expected response: HTTP 403 Forbidden

Actual response: HTTP 403 Forbidden

Result: PASS

### Test 3: PHP Session Upload Progress

Expected response: HTTP 403 Forbidden

Actual response: HTTP 403 Forbidden

Result: PASS

## 7. Conclusion

The Containerlab network was deployed successfully. The PHP application was accessible through the NGINX WAF, and all three HTTP validation tests returned the expected status codes.

The custom ModSecurity rules provide protection against suspicious request patterns.
