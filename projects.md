---
layout: page
title: Projects
permalink: /projects/
---

Selected public post-quantum cryptography and security research repositories on [GitHub](https://github.com/muhammadsohaimmuqtada?tab=repositories).

## Flagship PQC & Embedded Research

- **[pq-zk](https://github.com/muhammadsohaimmuqtada/pq-zk)** (Rust / SP1 zkVM)  
  Verifies ML-DSA-44 (FIPS 204) signatures inside an SP1 zkVM and settles them on Ethereum Sepolia as a Groth16 proof — **222,469 gas** vs **8,272,903 gas** direct EVM (**37.2× cheaper**).
- **[pq-signer-spike](https://github.com/muhammadsohaimmuqtada/pq-signer-spike)** (C / ESP32-S3)  
  Hybrid ML-DSA-44 + Ed25519 signer on a $5 ESP32-S3 over framed UART0 (`PQS\x01` / `PQS\x81`), gated by a physical BOOT-button press (WYSIWYS). Measured **16.2 ms** keygen, **47.8 ms** sign, **16.4 ms** verify, **52.7 KB** peak stack.
- **[pq-account](https://github.com/muhammadsohaimmuqtada/pq-account)** (Solidity / Foundry)  
  ERC-4337 v0.7 2-of-2 hybrid smart account (`HybridAccountZK.sol`), deployment registry, gas-measurement harness, and research report.
- **[esp32-hybrid-pqc-key-exchange](https://github.com/muhammadsohaimmuqtada/esp32-hybrid-pqc-key-exchange)** (C / ProVerif 2.05)  
  Hybrid X25519 + ML-KEM-768 (FIPS 203) key exchange and secure telemetry on ESP32, formally verified with ProVerif 2.05.

## PQC Readiness & Experimental Research

- **[CryptoHawk](https://github.com/muhammadsohaimmuqtada/CryptoHawk)** (Python)  
  Cryptographic exposure management and PQC readiness platform with deterministic exposure scoring and CycloneDX 1.7 export (`0.9` pilot candidate).
- **[lnat-pqc](https://github.com/muhammadsohaimmuqtada/lnat-pqc)** (Python)  
  Research harness exploring noisy state-transition primitives (`LNAT KEM-v1` explicitly archived as **broken**), alongside an operational `LNAT-MLKEM768-HYBRID-v1` profile.
- **[securiot-quantum](https://github.com/muhammadsohaimmuqtada/securiot-quantum)** (C)  
  Experimental ESP32 prototype combining Kyber/ML-KEM-family key establishment, lightweight telemetry, and local anomaly-response logic.
