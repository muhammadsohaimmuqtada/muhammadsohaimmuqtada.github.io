---
layout: post
title: "The CDN Illusion: Post-Quantum TLS Readiness Across 117 Pakistani Public Domains"
date: 2026-12-31 21:00:00 -0500
categories: [pqc, security, networking]
tags: [post-quantum-cryptography, tls, ml-kem, x25519mlkem768, pakistan, cybersecurity, helloretryrequest, asn]
---

At first glance, Pakistan's public-facing web infrastructure looks nearly halfway ready for the post-quantum transition. Across **114 reachable domains** (out of 117 probed across banking, government, universities, telecoms, critical infrastructure, and major media), **52 domains (45.6%)** negotiated hybrid post-quantum key exchange (**`X25519MLKEM768`**).

Then I checked the **Autonomous System Number (ASN)** behind every single IP — and a completely different picture emerged.

> **Scope & ethics note:** This study used **one passive standard TLS handshake per public homepage** (`OpenSSL 3.6.5`, identical to a normal browser connection) plus bulk ASN resolution via Team Cymru (`whois.cymru.com:43`). No port scanning, fuzzing, exploitation, or internal/origin probing was performed. Snapshot taken `2027-01-01T01:57:22Z`.

---

## Executive Summary

- **52 / 114 reachable domains (45.6%)** negotiated hybrid post-quantum key exchange (**`X25519MLKEM768`**).
- **62 / 114 (54.4%)** remain strictly **classical** (exposed to *Harvest Now, Decrypt Later* on the key exchange).
- **17 / 114 (14.9%)** still negotiate legacy **`TLSv1.2`**, which cannot negotiate TLS 1.3 `X25519MLKEM768`.
- **0 / 114 (0%)** use post-quantum certificate signatures (`ML-DSA`); all 114 still rely on classical `RSA` or `ECDSA`.
- **44 / 114 (38.6%)** trigger a TLS 1.3 **`HelloRetryRequest` (HRR)** when a modern PQC-enabled client connects, paying ~450 extra bytes and an extra network round-trip on every handshake.

---

## Headline Finding: The "CDN Illusion"

Grouping the 114 reachable domains by **actual hosting ASN** shows that Pakistan's headline PQC number is overwhelmingly *inherited* from global edge networks rather than deployed natively on local infrastructure:

| Hosting Class (Team Cymru ASN) | Reachable | Hybrid PQC (`X25519MLKEM768`) | PQC % | `HelloRetryRequest` (HRR) |
| :--- | :---: | :---: | :---: | :---: |
| **Global CDN / WAF** *(Cloudflare, Akamai, Imperva, Sucuri, etc.)* | 54 | **45** | **83.3%** | 0 |
| **Global Cloud / Edge** *(AWS, Azure, GCP, etc.)* | 9 | **4** | **44.4%** | 4 |
| **Local PK ASN** *(NTC, PTCL, PERN, COMSATS, etc.)* | 42 | **3** | **7.1%** | **32 (76.2%)** |
| **Foreign Direct / Host** | 9 | **0** | **0.0%** | 8 |
| **Total** | **114** | **52** | **45.6%** | **44 (38.6%)** |

Two critical takeaways stand out:

1. **86.5% of PQC-enabled domains (45 / 52)** terminate TLS at a global CDN/WAF — which only protects the **browser → edge** leg. The **edge → origin server** connection inside Pakistan is invisible to passive external scans and may still run classical TLS 1.2/1.3.
2. **Only 3 of 42 locally hosted (`Local PK ASN`) domains (7.1%)** natively negotiated `X25519MLKEM768`:
   - `kp.gov.pk` (`AS23888` — National Telecommunication Corporation, PK)
   - `nu.edu.pk` (`AS7590` — COMSATS, PK)
   - `au.edu.pk` (`AS7590` — COMSATS, PK)

---

## Proving the "CDN Illusion" Without Bypassing Any WAF: Public `MX` (`STARTTLS`) Verification

External HTTPS scans cannot see behind a CDN/WAF to an organization's origin server (and bypassing WAFs or hunting hidden origin IPs without authorization is unethical and out of scope). Instead, we used a standard internet-measurement technique: **probing the publicly advertised email (`MX`) servers of the exact same 117 domains** via a single passive SMTP `STARTTLS` handshake on port `25` (no emails sent).

HTTP CDNs like Cloudflare cannot proxy SMTP — so public `MX` records reveal each organization's **real non-CDN TLS posture**:

| Mail Infrastructure Class (Team Cymru ASN) | Reachable `MX` | Hybrid PQC (`X25519MLKEM768`) | PQC % | Legacy `TLSv1.2` |
| :--- | :---: | :---: | :---: | :---: |
| **Google Infrastructure** *(22 Google Workspace `AS15169` + 1 Mailgun on GCP `AS396982`)* | 23 | **23** | **100.0%** | 0 |
| **Microsoft 365** *(Exchange Online)* | 28 | **0** | **0.0%** | 0 |
| **Cloud Email Gateways** *(Proofpoint, Trend Micro, Barracuda, etc.)* | 8 | **0** | **0.0%** | 1 |
| **Other / Foreign Mail Hosts** | 9 | **0** | **0.0%** | 5 |
| **Self-Hosted PK ASN** *(Local Pakistani Mail Servers)* | **38** | **0** | **0.0%** | **6** |
| **Total Reachable `MX`** | **106** | **23** | **21.7%** | **12** |

### Same-Organization Proof: PQC at the CDN Edge vs. Classical on Local PK Infrastructure

Across **all 38 self-hosted Pakistani mail servers (`0 / 38 = 0.0%` PQC)**, not a single one negotiated `X25519MLKEM768`. Even more strikingly, **8 major organizations** whose CDN-fronted websites appear "PQC-ready" run strictly classical TLS on their own locally hosted Pakistani mail servers:

| Organization | Web Homepage (CDN Edge) | Self-Hosted Pakistani `MX` Server (ASN) | `MX` TLS Negotiated |
| :--- | :--- | :--- | :--- |
| **`meezanbank.com`** | `X25519MLKEM768` (Cloudflare) | `mail1.meezanbank.com` (`AS38193`, PK) | Classical `TLSv1.3` (`X25519`) |
| **`nadra.gov.pk`** | `X25519MLKEM768` (Akamai) | `mail1.nadra.gov.pk` (`AS38264`, PK) | Classical `TLSv1.3` (`X25519`) |
| **`secp.gov.pk`** | `X25519MLKEM768` (Cloudflare) | `mx1.secp.gov.pk` (`AS9260`, PK) | Classical `TLSv1.3` (no PQC) |
| **`telenor.com.pk`** | `X25519MLKEM768` (Cloudflare) | `a0310peesa02.telenor.com.pk` (`AS24499`, PK) | **Legacy `TLSv1.2`** (`secp384r1`) |
| **`cyber.net.pk`** | `X25519MLKEM768` (Cloudflare) | `mx-pm1.cyber.net.pk` (`AS9541`, PK) | Classical `TLSv1.3` (`X25519`) |
| **`geo.tv`** | `X25519MLKEM768` (Cloudflare) | `mx1.geoit.tv` (`AS37973`, PK) | Classical `TLSv1.3` (`prime256v1`) |
| **`thenews.com.pk`** | `X25519MLKEM768` (Cloudflare) | `mx2.janggroup.com.pk` (`AS37973`, PK) | Classical `TLSv1.3` (`prime256v1`) |
| **`tribune.com.pk`** | `X25519MLKEM768` (Cloudflare) | `rcmail.rapidcompute.com` (`AS24440`, PK) | Classical `TLSv1.3` (`X25519`) |

And even among the **45 Web-PQC domains** whose `MX` servers were reachable, only **13 / 45 (28.9%)** had PQC on email — and **100% of those 13** were inherited from Google infrastructure (`AS15169` / `AS396982`), not self-hosted in Pakistan.

---

## Sector-by-Sector Breakdown

| Sector | Reachable | PQC KEX (`X25519MLKEM768`) | PQC % | Legacy `TLSv1.2` | HRR Triggered |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Media / Platforms** | 11 | 8 | **72.7%** | 2 | 1 |
| **Banking / Finance** | 25 | 17 | **68.0%** | 3 | 5 |
| **Critical Infra** *(Aviation, Power, Gas, Rail, Health)* | 13 | 6 | **46.2%** | 1 | 6 |
| **Education / Universities** | 27 | 10 | **37.0%** | 8 | 9 |
| **Government / Regulators** | 26 | 8 | **30.8%** | 2 | 15 |
| **Telecom / ISPs** | 12 | 3 | **25.0%** | 1 | 8 |
| **Total** | **114** | **52** | **45.6%** | **17** | **44** |

---

## Two Practical Findings Operators Can Fix Today

### 1. Eight Domains Behind Cloudflare (`AS13335`) Are Stuck on `TLSv1.2`
These domains already sit behind a PQC-capable CDN, yet still negotiate **`TLSv1.2`** — preventing `X25519MLKEM768` simply due to TLS version policy:

- **Banking / Finance:** `abl.com`, `askaribank.com`, `jazzcash.com.pk`
- **Government:** `ogra.org.pk`, `ignite.org.pk`
- **Education:** `uet.edu.pk`, `kmu.edu.pk`
- **Media:** `dawn.com`

Enabling TLS 1.3 on these properties would immediately give them hybrid post-quantum key exchange at the edge.

### 2. The Hidden `HelloRetryRequest` (HRR) Latency Penalty
When a modern client (Chrome, OpenSSL 3.5+) sends a hybrid `X25519MLKEM768` key share (`1,616–1,631 bytes`, exceeding a single 1,500-byte Ethernet MTU) to a classical TLS 1.3 server, the server rejects it and forces a second `ClientHello` via a **`HelloRetryRequest` (HRR)**.

Directly verified with `openssl s_client -msg` on `pkcert.gov.pk` (`AS23888`):

```text
>>> TLS 1.3, Handshake [length 065f (1,631 bytes)], ClientHello   (offers X25519MLKEM768)
<<< TLS 1.3, Handshake [length 0058 (   88 bytes)], ServerHello   (HelloRetryRequest)
>>> TLS 1.3, Handshake [length 01bf (  447 bytes)], ClientHello   (fallback to X25519)
<<< TLS 1.3, Handshake [length 007a (  122 bytes)], ServerHello   (negotiated)
SSL handshake has read 7011 bytes and written 2168 bytes
```

Across Pakistan, **32 of 42 `Local PK ASN` domains (76.2%)** currently trigger HRR — adding **~450 extra bytes and one full extra network round-trip** to every modern browser handshake.

---

## Limitations & Methodology

- **Edge-only visibility:** Passive external probes observe only public TLS termination (CDN/WAF or load balancer), not internal banking rails, origin servers, mobile app pinning, or API subdomains.
- **Unreachable domains (excluded from percentages):** `silkbank.com.pk`, `gov.pk` (no TLS handshake), and `szabist.edu.pk` (timeout).
- **Parser edge case:** `supremecourt.gov.pk` (Akamai `AS20940`) negotiated `TLSv1.3` with `<NULL>` parsed for the key exchange line; it should be manually inspected before individual citation.
- **Constructive framing:** Classical TLS does **not** mean a site is trivially compromised today. It reflects exposure to long-term *Harvest Now, Decrypt Later* risks on key exchange and current HRR latency overhead on local networks.

## Recommended Remediation Steps

1. **Quick win:** Enable TLS 1.3 on CDN-fronted domains currently capped at TLS 1.2.
2. **Local edge upgrades:** Upgrade locally managed reverse proxies and load balancers (e.g., OpenSSL 3.5+/NGINX/HAProxy) to support hybrid `X25519MLKEM768` — eliminating both HNDL key-exchange exposure and the HRR round-trip penalty.
3. **Audit CDN-to-origin:** Verify that edge-to-origin connections inside local networks use modern TLS 1.3 and strong authentication.
4. **Certificate inventory:** Track RSA/ECDSA certificate dependencies now to prepare for future `ML-DSA` migration once browser/CA ecosystems finalize rollout.

---

## Reproducibility

```bash
# Passive HTTPS handshake (with HRR message trace)
openssl s_client -connect example.com:443 -servername example.com \
  -groups X25519MLKEM768:X25519:P-256:P-384 -msg < /dev/null

# Passive public MX STARTTLS handshake (port 25, no email sent)
openssl s_client -starttls smtp -connect mail.example.com:25 -servername mail.example.com \
  -groups X25519MLKEM768:X25519:P-256:P-384 < /dev/null
```

For bulk ASN classification, resolved IPv4 addresses were queried against Team Cymru's public bulk whois service (`whois.cymru.com:43`).
