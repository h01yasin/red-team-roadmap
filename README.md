# 🛡️ Complete Cybersecurity Learning Roadmap

> **Sıfırdan Uzman Seviyesine — Kapsamlı Siber Güvenlik Müfredatı**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Last Updated](https://img.shields.io/badge/Updated-June%202026-orange)
![Coverage](https://img.shields.io/badge/Domains-22%20Domains%20%7C%2060%2B%20Modules-purple)

---

## 🎯 Bu Roadmap Ne İçin?

Bu müfredat, siber güvenlikte **"Sırada ne öğrenmeliyim?"** sorusunu bir daha sormak istemeyenler için hazırlanmıştır.

Hedef: Aşağıdaki alanlarda **üst düzey siber güvenlik profesyoneli** olmak:

| Alan | Kapsanan |
|------|----------|
| 🔴 Red Team Operations | ✅ |
| 🕵️ Cyber Threat Intelligence (CTI) | ✅ |
| 🏹 Threat Hunting | ✅ |
| 🔍 Detection Engineering | ✅ |
| 🔬 Security Research | ✅ |
| 🦠 Malware Analysis | ✅ |
| ⚙️ Reverse Engineering | ✅ |
| 🚨 Incident Response | ✅ |
| 🏗️ Security Architecture | ✅ |
| ☁️ Cloud Security | ✅ |
| 🏢 Enterprise Security | ✅ |

---

## 📚 Roadmap Dosyaları

| # | Dosya | İçerik | Seviye |
|---|-------|--------|--------|
| 00 | [📋 INDEX](roadmap/00_INDEX.md) | Ana rehber, başlangıç kılavuzu | Tüm Seviyeler |
| 01 | [🖥️ FOUNDATIONS](roadmap/01_FOUNDATIONS.md) | Bilgisayar mimarisi, Networking, Linux, Windows | Başlangıç |
| 02 | [💻 PROGRAMMING](roadmap/02_PROGRAMMING.md) | Python, C, Bash, PowerShell, Algoritmalar, API | Başlangıç–Orta |
| 03 | [🌐 WEB & DB](roadmap/03_WEB_AND_DB.md) | HTTP, Auth, OAuth, Kriptografi, Risk, GRC | Orta |
| 04 | [⚔️ OFFENSIVE](roadmap/04_SECURITY_CORE.md) | OWASP Top 10, AD Attacks, Red Team, C2, OPSEC | İleri |
| 05 | [🛡️ DEFENSIVE](roadmap/05_DEFENSIVE.md) | SOC, SIEM, Detection Engineering, Forensics, IR | İleri |
| 06 | [🧠 INTELLIGENCE](roadmap/06_INTELLIGENCE.md) | CTI Lifecycle, OSINT, ATT&CK, APT Profiling | İleri |
| 07 | [🦠 MALWARE & RE](roadmap/07_MALWARE_RE.md) | Statik/Dinamik Analiz, Assembly, Ghidra, x64dbg | İleri–Uzman |
| 08 | [☁️ CLOUD & ARCH](roadmap/08_CLOUD_ARCH.md) | AWS/Azure/GCP, K8s, Zero Trust, Güvenlik Mimarisi | İleri–Uzman |
| 09 | [🎓 RESEARCH & CAREER](roadmap/09_RESEARCH_CAREER.md) | Güvenlik Araştırması, Bug Bounty, Sertifikalar, Kariyer | Uzman |
| 10 | [🗺️ ROADMAPS](roadmap/10_ROADMAPS_CHECKLISTS.md) | 12/24 Aylık Plan, Skill Tree, Checklist | Tüm Seviyeler |
| 11 | [🎬 YOUTUBE](roadmap/11_YOUTUBE_RESOURCES.md) | Her Domain İçin En İyi YouTube Kaynakları | Tüm Seviyeler |

---

## 🗺️ Öğrenme Hiyerarşisi

```
LEVEL 0 — ABSOLUTE BEGINNER
├── Bilgisayar Mimarisi, Networking, Linux, Windows

LEVEL 1 — BEGINNER
├── Python / Bash, Web Teknolojileri, DB, Security Temelleri

LEVEL 2 — INTERMEDIATE
├── Kriptografi, Web Security, Active Directory, Cloud Temelleri

LEVEL 3 — ADVANCED
├── Red Teaming, Malware Analysis, CTI, SOC, IR, Forensics

LEVEL 4 — EXPERT
├── Reverse Engineering, Security Research, Exploit Dev, Security Architecture
```

---

## ⚡ Hızlı Başlangıç — Kariyer Yoluna Göre

### 🔴 Red Team
```
01 → 02 → 03 → 04 → 07 → 09
```

### 🔵 Blue Team / SOC
```
01 → 02 → 03 → 05 → 06 → 09
```

### 🧠 Cyber Threat Intelligence
```
01 → 03 → 05 → 06 → 09
```

### 🦠 Malware Analyst
```
01 → 02 → 04 → 07 → 09
```

### ☁️ Cloud Security
```
01 → 03 → 04 → 08 → 09
```

---

## 📊 Roadmap Kapsamı

- **22 Domain** — Bilgisayar mimarisinden güvenlik araştırmasına
- **60+ Modül** — Her alan derinlemesine
- **500+ Subtopic** — Hiçbir konu atlanmadı
- **Her Modül İçin:**
  - 🎯 Neden önemli
  - 📋 Önkoşullar
  - 🛠️ Önerilen araçlar
  - 🧪 Lab projeleri
  - 📖 Kitap önerileri
  - 🎬 YouTube kaynakları
  - 🔗 Ücretsiz kaynaklar

---

## 🏆 Sertifika Yol Haritası

```
BAŞLANGIÇ:   Security+ → eJPT → BTL1
ORTA:        PNPT → OSCP → CySA+ → SC-200
İLERİ:       CRTO → OSEP → GCFA → GCTI
UZMAN:       CISSP → GREM → OSED
```

---

## 🧪 Önerilen Home Lab

| Bileşen | Araç | Amaç |
|---------|------|-------|
| Hypervisor | Proxmox / VMware | VM yönetimi |
| Saldırı Platformu | Kali Linux / Parrot | Pentest araçları |
| Malware Lab | FlareVM + REMnux | Malware analizi |
| AD Lab | Windows Server 2019 + 2x Win10 | AD saldırıları |
| SIEM | Elastic Stack / Splunk Free | Log analizi |
| Network | pfSense + Zeek | Ağ güvenliği |
| CTI | MISP + OpenCTI + TheHive | Tehdit istihbaratı |

---

## 🎬 Önerilen YouTube Kanalları

| Kanal | Odak |
|-------|------|
| [The Cyber Mentor](https://www.youtube.com/@TheCyberMentor) | Pentest, Etik Hacking |
| [IppSec](https://www.youtube.com/@ippsec) | HTB Metodoloji |
| [John Hammond](https://www.youtube.com/@_JohnHammond) | Malware, CTF, Araçlar |
| [Professor Messer](https://www.youtube.com/@professormesser) | Sertifika Hazırlık |
| [13Cubed](https://www.youtube.com/@13Cubed) | DFIR, Forensics |
| [OALabs](https://www.youtube.com/@OALABS) | Malware Analizi |
| [LiveOverflow](https://www.youtube.com/@LiveOverflow) | Binary Exploitation |
| [Simply Cyber](https://www.youtube.com/@SimplyCyber) | SOC, GRC, Kariyer |
| [OpenSecurityTraining2](https://www.youtube.com/@OpenSecurityTraining) | Assembly, RE |

---

## 📜 Lisans

Bu proje [MIT Lisansı](LICENSE) altında dağıtılmaktadır. Dilediğin gibi kullanabilir, paylaşabilir ve katkıda bulunabilirsin.

---

## 🤝 Katkıda Bulunma

Eksik gördüğün bir konu, güncel olmayan kaynak veya yeni önerin mi var?

1. Fork et
2. Branch oluştur: `git checkout -b feature/yeni-konu`
3. Değişikliklerini yap
4. PR aç

---

<div align="center">

**⭐ Faydalı bulduysan yıldız vermeyi unutma!**

*Hazırlayan: [@h01yasin](https://github.com/h01yasin)*

</div>
