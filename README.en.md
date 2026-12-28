# Projects

**Software engineering and cybersecurity.** I build, attack, fix, then measure what changed.

[Lire en français](README.md)

## Contents

| Area | Project | In short |
|---|---|---|
| **Flagship** | [E-SCOLIS](#e-scolis) | Internal PKI, hash-chained evidence, 23 services |
| **Systems** | [Debian 13 hardening](#debian-13-hardening) | Lynis 63-65 → **82** |
|  | [Active Directory](#active-directory) | Privileged accounts: risk **50 → 0** |
| **Applications and networks** | [Android security](#android-security) | 13 DIVA flaws, Frida, repackaging |
|  | [API and web](#api-and-web) | JWT, OAuth2/OIDC, XSS, CSRF, injections |
|  | [Network security](#network-security) | GNS3, Suricata, Metasploit |
| **Cryptography** | [Random number generators](#random-number-generators) | Mersenne Twister rebuilt |
|  | [Secure communications](#secure-communications) | Man-in-the-middle, AES-GCM, RSA-PSS |
|  | [Functional encryption](#functional-encryption) | From inner products to Turing machines |
| **Low level** | [8-bit processor and x86](#8-bit-processor-and-x86-assembly) | From logic gates to assembly |
|  | [Seismic detector](#seismic-detector) | ESP32, Telegram alerts |
|  | [Systems programming](#systems-programming) | C, POSIX |
| **Also** | [Other projects](#other-projects) | Java, Python, Node.js, networking, risk |
|  | [CTF](#ctf) | Pwn, reverse, web |

---

## Flagship project

### E-SCOLIS
*Team project · Java, Spring Boot, MariaDB, Rust, Docker Compose, ACME, EBIOS RM*

A school management platform split into services and built by several teams. Our group answered one question: how can you trust what the platform records?

- **Evidence:** attendance and signatures sealed with SHA-256 in a chained log; any change breaks the chain. Tests grew from 9 to 88.
- **Access control:** token checked with the identity service, role matrix, rate limiting.
- **Internal PKI:** ACME certificate authority with an embedded Rust client, 45-day certificates.
- **Coordination:** progress tracking, delivery pipeline, deployments, GDPR records and EBIOS RM risk analysis.
- **Cross-audit:** 5 vulnerabilities confirmed by another team, none critical. The default root keystore password was fixed, the rest scheduled.

---

## Systems

### Debian 13 hardening
*Group work · Debian 13, ANSSI-BP-028, Lynis, Debsecan, AppArmor, auditd, fail2ban*

Apply the French cybersecurity agency (ANSSI) guide to a Linux server and prove that each measure holds.

- One sheet per measure: command, before and after test, side effects.
- SSH, firewall, sudo, partitions, kernel, isolation, logging, integrity checking.
- Mapping to MITRE ATT&CK and attack scenarios. Lynis index: **63-65 → 82**.

**Repository:** [linux-hardening-anssi](https://github.com/dns-114-academic/linux-hardening-anssi)

### Active Directory
*Pair work · Windows Server, AD DS, DNS, GPO, LAPS, PingCastle, Invoke-ADAudit · ongoing*

A lab domain deliberately weakened, then repaired while measuring each step.

- Privileged accounts: risk **50 → 0**. Anomalies: 45 → 20.
- LAPS, least privilege, password policy, cleanup of former administrators’ leftovers.

---

## Applications, networks and mobile

### Android security
*Android Studio, adb, jadx, apktool, smali, Frida · teaching apps*

Understand what a mobile app leaks and what a malicious user can tamper with.

- **13 vulnerabilities** in the DIVA app: logs, storage, exported components, SQL injection, native code, each with a countermeasure.
- Frida: reading a decrypted secret and bypassing client-side checks.
- Repackaging a lab APK: injected smali code, alignment, new signature.

### API and web
*FastAPI, Node.js, Express, Keycloak, Helmet, Docker*

Attack an application locally, then close the flaw.

- API: HMAC signing, JWT algorithm confusion, broken object-level authorisation, OAuth2/OIDC with PKCE.
- Web: XSS and CSP, CSRF, CORS, SQL and command injection.

### Network security
*GNS3, Debian, Kali Linux, iptables, Suricata, Fail2Ban, nmap, Metasploit*

Filter and monitor a network in GNS3, then audit a deliberately vulnerable machine.

- **Filtering:** two VLANs, DHCP, NAT and a default-deny firewall; eight traffic rules tested one by one.
- **Detection:** Suricata as IDS then inline IPS (network bridge, NFQUEUE), Fail2Ban against SSH brute force.
- **Attack:** reconnaissance with nmap and dirb, exploitation of vulnerable services (Metasploitable2) with Metasploit, and countermeasures.
- **Protocol:** step-by-step hardening of a chat client, from encoding to RSA encryption, with the limits of each step.

---

## Cryptography

### Random number generators
*Team of three · Python*

A generator can pass statistical tests and still be predictable.

- 7 generators: LCG, Mersenne Twister, Blum-Blum-Shub, SP 800-90A DRBG and others.
- Attacks: LCG seed recovered, MT19937 state rebuilt from 624 outputs, nonce reuse and predictable IV.

**Repository:** [cryptographic-rng](https://github.com/dns-114-academic/cryptographic-rng)

### Secure communications
*Python, Flask, mitmproxy*

Show why encryption is not enough without authentication.

- Man-in-the-middle on unauthenticated Diffie-Hellman, impersonation with a valid signature.
- End-to-end encrypted chat: AES-GCM, RSA-PSS signatures, audit log.

**Repository:** [secure-messaging](https://github.com/dns-114-academic/secure-messaging)

### Functional encryption
*Team · Python, LaTeX*

Computing on encrypted data without revealing it: from inner products to Turing machines.

- Teaching scripts and a proof document.

**Repository:** [functional-encryption](https://github.com/dns-114-academic/functional-encryption)

---

## Low level and embedded

### 8-bit processor and x86 assembly
*Pair work · Logisim Evolution, MASM32, Win32 API*

Going down to the logic gates.

- Complete processor: ALU, registers, ROM, RAM and jumps.
- Recursive file listing in x86, console and GUI, without macros.

**Repository:** [low-level-cpu](https://github.com/dns-114-academic/low-level-cpu)

### Seismic detector
*Team of three · ESP32, Lua, LuaRTOS, MQTT, Telegram Bot API*

A low-cost sensor that raises the alarm when things shake.

- Sensor, OLED screen, three Telegram alert levels, local alarm without network.
- Extended version: several sensors that must agree before raising an alert (MQTT).

**Repository:** [iot-alert-system](https://github.com/dns-114-academic/iot-alert-system)

### Systems programming
*C, POSIX*

The mechanisms system security takes for granted.

- Processes, signals, shared memory, semaphores, message queues, threads.

---

## Other projects

| Project | Topic | Tools |
|---|---|---|
| [Maze Runner](https://github.com/dns-114-academic/maze-runner) | Randomly generated mazes solved with Dijkstra, then with a genetic algorithm | Python |
| [Glitch](https://github.com/dns-114-academic/glitch) | Small French-keyword language: specification, grammar and parser (team of three) | JavaCC, JJTree |
| Robots | Team robot-battle game: rule tests and two AIs | Java, Gradle |
| [Task manager](https://github.com/dns-114-academic/task-manager) | Multi-user desktop application: shared lists and notifications | Java Swing, MVC, UML |
| [Inventory](https://github.com/dns-114-academic/inventory) | REST API and page updated without reload, low-stock alert | Node.js, Express, MongoDB |
| Rush Hour | 6×6 sliding puzzle: team-designed interfaces, model and GUI | Java |
| Company network | Full redesign: VLANs, routing, guest Wi-Fi, DHCP, DNS, NAT, IPv6 prototype | Cisco Packet Tracer |
| Remote Proxmox | Hypervisor installed inside a VM on a shared server, managed through chained SSH tunnels | Proxmox VE, SSH |
| Risk analysis | All five workshops applied to a fictional biotech company | EBIOS RM |
| Systems engineering | Requirements and preliminary design of a fictional video analysis system (team) | IBIS, EVM |

---

## CTF

**Pwn**, **reverse** and **web** write-ups, in French and English: [dns-114-ctf/writeups](https://github.com/dns-114-ctf/writeups)
