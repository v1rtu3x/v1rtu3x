<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/header-light-mobile.png">
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="assets/header-dark-mobile.png">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/header-light.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/header-dark.png">
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/header-light-mobile.gif">
  <source media="(max-width: 640px)" srcset="assets/header-dark-mobile.gif">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.gif">
  <img src="assets/header-dark.gif" alt="Mark-Paul Tamas, Product Security Engineer. Cryptography, secure software and embedded systems. A terminal-style identity reveal and AES state illustration accompany selected merged contributions to Mbed TLS, libspdm and Zephyr." width="1600">
</picture>

## `01 / profile`

I'm **Mark-Paul Tamas**, a **Product Security Engineer** working across security architecture, threat modeling and risk assessment, vulnerability assessment, and secure software engineering. My professional experience spans automotive, industrial/OT, and medical-device security contexts.

I'm particularly interested in where architecture meets implementation: cryptographic key handling, protocol state management, embedded software, and reproducible security testing.

## `02 / selected projects`

**[BootLab](https://github.com/v1rtu3x/BootLab)** · `secure boot / embedded verification`<br>
A reproducible MCUboot lab that separates host `imgtool` checks, direct simulator cases with declared images, and upstream-fixture simulator proxies, with inspectable evidence records and explicit board-level limits.<br>
[Quick start](https://github.com/v1rtu3x/BootLab#quick-start) · [Sample result](https://github.com/v1rtu3x/BootLab/blob/main/docs/examples/sample-direct-run-report.md) · [Limitations](https://github.com/v1rtu3x/BootLab/blob/main/docs/LIMITATIONS.md)

**[Diffie–Hellman Simulator](https://github.com/v1rtu3x/Diffie_Hellman_Simulator)** · `embedded demonstration / protocol visualization`<br>
An educational two-ESP32 exchange with a Python relay and React view; the repository documents the tiny demonstration parameters, unauthenticated transport boundary, and separate software-only versus physical-hardware evidence.

## `03 / merged upstream work`

**Mbed TLS / TF-PSA-Crypto** · `cryptographic key handling`  
Fixed missing zeroization of sensitive shared-secret material in `psa_key_agreement()` across return paths.  
[Merged fix](https://github.com/Mbed-TLS/TF-PSA-Crypto/pull/886) · [1.1 backport](https://github.com/Mbed-TLS/TF-PSA-Crypto/pull/890)

**DMTF / libspdm** · `protocol security`  
Fixed stale peer DIGESTS and pending-request state retained by `libspdm_reset_context()`, including cached request data, and added regression coverage.  
[Merged fix](https://github.com/DMTF/libspdm/pull/4199)

**Zephyr RTOS** · `embedded software and testing`  
Added 11 regression tests for Bluetooth Host key-pool behavior and persisted-key loading. Also improved `ROM_START_OFFSET` defaults for Cortex-M vector-table alignment in MCUboot configurations.  
[Bluetooth tests](https://github.com/zephyrproject-rtos/zephyr/pull/122133) · [Boot configuration](https://github.com/zephyrproject-rtos/zephyr/pull/120785)

## `04 / published research`

**[A Comparative Entropy Analysis of BJT Avalanche Noise, SDR Noise and Algorithmic PRNGs](https://ieeexplore.ieee.org/document/11583673)**  
IEEE · 2026  
Experimental analysis of physical-noise and algorithmic randomness sources.

**[Threat Analysis and Risk Assessment of the Takeover Request Component in Advanced Driver Assistance Systems for SAE Level 2–3](https://doi.org/10.3390/electronics15112446)**  
*Electronics* · 2026  
Cybersecurity analysis of automated-driving handover functions.

**[Threat Analysis and Risk Assessment (TARA) of an Autonomous Emergency Braking (AEB) System](https://doi.org/10.3390/app15031400)**  
*Applied Sciences* · 2025  
Threat modeling and risk assessment of a safety-critical automotive function.

## `05 / connect`

[LinkedIn](https://www.linkedin.com/in/mark-paul-tamas-7a77b0264/) · [Merged pull requests](https://github.com/search?q=author%3Av1rtu3x+is%3Apr+is%3Amerged&type=pullrequests)

<sub>[Static version](README-static.md)</sub>
