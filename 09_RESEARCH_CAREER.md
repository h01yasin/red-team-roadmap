# BÖLÜM 9: GÜVENLİK ARAŞTIRMASI & KARİYER GELİŞİMİ
## Security Research · Vulnerability Research · Bug Bounty · Portfolio · Career

---

# DOMAIN 20: GÜVENLİK ARAŞTIRMASI

## MODULE 20.1 — Araştırma Metodolojisi

### Why It Matters
Güvenlik araştırmacıları, sektörün bilgi tabanını genişletir. Yeni güvenlik açıkları, tehdit aktörleri ve savunma mekanizmaları keşfederler. Bu alan en yüksek teknik uzmanlığı gerektirdiği için diğer tüm alanların birikimi üzerine kurulur.

### Prerequisites
- Tüm önceki domainler, özellikle: RE, malware analizi, web güvenliği, sistem programlama

### Topics & Subtopics

#### 20.1.1 Araştırma Türleri
- **Vulnerability Research:** yazılımda güvenlik açığı bulma
- **Malware Research:** yeni malware ailelerini analiz ve belgeleme
- **Threat Actor Research:** APT grubu TTP ve altyapı araştırması
- **Protocol Research:** ağ protokolleri, kriptografi tasarım hataları
- **Hardware/Firmware Research:** gömülü sistem, IoT güvenliği
- **AI/ML Security Research:** adversarial ML, model güvenliği

#### 20.1.2 Vulnerability Research Temelleri
- Code review: manual ve automated (SAST)
- Fuzzing: AFL++, libFuzzer, WinAFL, boofuzz
  - Coverage-guided fuzzing
  - Grammar-based fuzzing
  - Mutation vs generation
  - Corpus oluşturma
  - Crash triage: ASan, sanitizers
- Binary diffing: Bindiff, Diaphora — patch analizi için CVE keşfi
- Symbolic execution: angr, S2E — automated path exploration
- Taint analysis: veri akışı izleme
- Source code audit: tehlikeli pattern arama
- Patch diffing: CVE kamuoyuna açılmadan önce yama ile güvenlik açığını keşfet

#### 20.1.3 CVE Süreci
- CVSS (Common Vulnerability Scoring System) hesaplama: Base, Temporal, Environmental
  - Attack Vector, Complexity, Privilege Required, User Interaction, Scope, CIA impact
- CWE (Common Weakness Enumeration): güvenlik açığı kategorileri
- CVE numbering: CNA (CVE Numbering Authority) başvurusu
- Responsible Disclosure vs Full Disclosure
- Coordinated Vulnerability Disclosure (CVD) süreci:
  1. Araştırmacı güvenlik açığını bulur
  2. Satıcıya bildirir (private)
  3. Satıcı düzeltme yapar (genellikle 90 gün)
  4. Yama yayınlanır
  5. Kamuoyuna açıklama
- Bug Bounty programları (coordinated disclosure)

#### 20.1.4 Exploit Geliştirme (Kavramsal)
- Stack buffer overflow exploitation:
  - EIP kontrol (32-bit) / RIP kontrol (64-bit)
  - Offset hesaplama: cyclic pattern
  - Shellcode yerleştirme
  - Return address overwrite
- Return-Oriented Programming (ROP):
  - ROP gadget: ret ile biten instruction sequence
  - ROP chain: birden fazla gadget zinciri
  - DEP/NX bypass
  - Araçlar: ROPgadget, Ropper, pwntools
- Heap exploitation:
  - Heap layout manipulation
  - Use-after-free
  - Double-free
  - tcache/fastbin poisoning (glibc)
- Format string exploitation
- ASLR bypass: info leak → address calculation
- Stack canary bypass: overwrite canary via separate leak
- Kernel exploitation (kavramsal): privilege escalation via kernel bug
- Browser exploitation (kavramsal): JIT, sandbox escape

#### 20.1.5 Fuzzing Lab
- AFL++ kurulum ve kullanımı
- Vulnerable target compile with ASan
- Corpus minimize
- Crash analizi
- PoC geliştirme

---

## MODULE 20.2 — Bug Bounty

### Topics & Subtopics

#### 20.2.1 Bug Bounty Programları
- HackerOne: program tipleri (public/private), ranking, reputation
- Bugcrowd: VRT (Vulnerability Rating Taxonomy)
- Intigriti, YesWeHack
- Synack: invite-only, enterprise
- Google VRP, Microsoft MSRC, Apple Security Research Device Program
- Private programlar: invite-only, yüksek kapsam, yüksek bounty

#### 20.2.2 Bug Bounty Metodolojisi
- Kapsam okuma: in-scope vs out-of-scope
- Asset keşfi: subdomain, API endpoint
- Reconnaissance otomasyonu
- Yüksek reward alan güvenlik açığı türleri: RCE, Auth bypass, SSRF, SQLi
- Duplicate önleme: başlamadan önce kamuya açık raporları oku
- PoC kanıtı: açık kapatma adımları
- Rapor yazımı: title, summary, steps to reproduce, impact, screenshots/videos, PoC code

#### 20.2.3 Örnek Yüksek Değerli Raporlar (Öğrenme)
- HackerOne disclosed reports (hakcer one.com/hacktivity)
- Google Project Zero (project-zero.blogspot.com)
- Portswigger Research
- NCC Group blog
- Orange Tsai araştırmaları

---

## MODULE 20.3 — Teknik Yazım ve İletişim

### Topics & Subtopics

#### 20.3.1 Teknik Blog Yazımı
- Neden blog önemli: personal brand, topluluk katkısı, öğrenme pekiştirme
- Blog platformları: Medium, Substack, GitHub Pages (Jekyll/Hugo), self-hosted
- İyi teknik blog yapısı:
  - Problem tanımı
  - Araştırma süreci (methodology)
  - Bulgular
  - PoC / demo
  - Öneriler / mitigasyon
  - Kaynaklar
- CTF write-up yazımı: en kolay başlangıç
- Malware analiz raporu yazımı
- Araştırma makalesi (academic)

#### 20.3.2 Konferans Sunumları
- Konferans türleri:
  - Black Hat USA/Europe/Asia
  - DEF CON (CFP: Call for Papers)
  - RSA Conference
  - CCC (Chaos Communication Congress)
  - SecTor, DerbyCon, BSides (yerel/bölgesel)
- CFP süreci
- Demo-driven presentation
- Sunum yapısı: problem → araştırma → bulgular → impact → mitigasyon

#### 20.3.3 Akademik Araştırma
- IEEE S&P, CCS, USENIX Security, NDSS — top 4 güvenlik konferansları
- Academic paper yazım formatı: abstract, introduction, background, methodology, evaluation, related work, conclusion
- LaTeX kullanımı
- Peer review süreci
- Artifact submission

---

# DOMAIN 21: KARİYER GELİŞİMİ

## MODULE 21.1 — Sertifika Yol Haritası

### Why It Matters
Sertifikalar, bilgiyi doğrular ve işe alım sürecinde görünürlük sağlar. Doğru sıralamayla alındığında hem öğrenmeye yol gösterir hem de karriyer kapıları açar.

### Topics & Subtopics

#### 21.1.1 Başlangıç Seviyesi Sertifikalar (0-12 ay)
- **CompTIA A+:** IT temelleri (opsiyonel, IT geçmişi yoksa)
- **CompTIA Network+:** ağ temelleri
- **CompTIA Security+:** güvenlik temelleri — geniş kabul görür
- **Google Cybersecurity Certificate (Coursera):** entry-level, uygun fiyat
- **ISC2 CC (Certified in Cybersecurity):** ücretsiz exam, entry-level
- **eJPT (eLearnSecurity Junior Penetration Tester):** pratik odaklı, uygun fiyat

#### 21.1.2 Orta Seviye Sertifikalar (12-24 ay)
**Offensive/Pentest:**
- **PNPT (Practical Network Penetration Tester)** — TCM Security, uygun fiyat, pratik
- **CEH (Certified Ethical Hacker)** — EC-Council, geniş tanınırlık ama teorik
- **GPEN (GIAC Penetration Tester)** — SANS, pahalı ama saygın
- **OSCP (Offensive Security Certified Professional)** — endüstri standardı, 24h hands-on exam

**Defensive/SOC:**
- **CompTIA CySA+:** blue team
- **BTL1 (Blue Team Level 1)** — Security Blue Team, pratik
- **GCIH (GIAC Certified Incident Handler)** — SANS
- **SC-200 (Microsoft Security Operations Analyst)**
- **Splunk Core Certified User/Power User**

**Cloud:**
- **AWS Cloud Practitioner** → **AWS Security Specialty**
- **Microsoft AZ-900** → **AZ-500 (Azure Security Engineer)**
- **CCSK (Cloud Security Alliance)**

#### 21.1.3 İleri Seviye Sertifikalar (24+ ay)
**Offensive:**
- **OSEP (Offensive Security Experienced Penetration Tester):** evasion, AD
- **CRTO (Certified Red Team Operator)** — Zero-Point Security, Cobalt Strike
- **CRTE (Certified Red Team Expert)** — Altered Security
- **OSED (Offensive Security Exploit Developer):** exploit dev, Windows
- **OSWE (Offensive Security Web Expert):** white-box web testing
- **OSMR / KLCP / CKAD** (spesifik alan)

**Defensive:**
- **GCFA (GIAC Certified Forensic Analyst)** — SANS FOR508
- **GCFE (GIAC Certified Forensic Examiner)**
- **GREM (GIAC Reverse Engineering Malware)** — SANS FOR610
- **GCTI (GIAC Cyber Threat Intelligence)** — SANS FOR578

**Architecture/Management:**
- **CISSP (Certified Information Systems Security Professional)** — ISC2, geniş kapsam, 5 yıl deneyim
- **CISM (Certified Information Security Manager)** — ISACA
- **CRISC (Certified in Risk and Information Systems Control)** — ISACA
- **CISA (Certified Information Systems Auditor)**

**CTI:**
- **CTIA (Certified Threat Intelligence Analyst)** — EC-Council
- **GCTI (GIAC Cyber Threat Intelligence)**

#### 21.1.4 Önerilen Sertifika Sıralaması

**Red Team Kariyer Yolu:**
```
Security+ → eJPT → PNPT → OSCP → CRTO → OSEP → OSED
```

**Blue Team/SOC Yolu:**
```
Security+ → BTL1 → CySA+ → SC-200 → GCIH → GCFA
```

**CTI Yolu:**
```
Security+ → BTL1 → FOR578/GCTI → GCFA
```

**Cloud Security Yolu:**
```
Security+ → AWS Security Specialty → AZ-500 → CCSK → CISSP
```

**All-Rounder Yolu:**
```
Security+ → OSCP → GCIH → CISSP
```

---

## MODULE 21.2 — Home Lab Kurulumu

### Why It Matters
Pratik deneyim olmadan teori anlamsızdır. Home lab, güvenli, kontrollü ortamda saldırı ve savunma tekniklerini denemenin tek yoludur.

### Topics & Subtopics

#### 21.2.1 Temel Lab Gereksinimler
- **Donanım:**
  - Minimum: 16GB RAM, SSD, modern CPU (hyperthreading)
  - Önerilen: 32GB RAM, 1TB SSD NVMe, Intel i7/Ryzen 7 veya server CPU
  - Server seçeneği: Dell R720/R730, HP DL380 Gen9 — eBay'den ekonomik
- **Hypervisor:**
  - VMware Workstation Pro (ücretsiz personal use 2024+)
  - VirtualBox (ücretsiz)
  - Proxmox (bare metal, ücretsiz) — en çok önerilen ev lab için

#### 21.2.2 VM Kütüphanesi
- **Kali Linux / Parrot OS:** saldırı platformu
- **REMnux:** malware analiz (Linux)
- **FlareVM:** malware analiz (Windows)
- **Windows Server 2019/2022:** Active Directory lab
- **Windows 10/11:** client sistemler
- **Ubuntu Server 20.04/22.04:** Linux hedef ve araç platformu
- **Metasploitable 3:** intentionally vulnerable Linux/Windows
- **DVWA:** web güvenliği
- **VulnHub makineleri:** pratik challenge

#### 21.2.3 Active Directory Lab
- 1x Windows Server DC (Domain Controller)
- 2x Windows 10 client
- Tüm AD zafiyetleri yapılandır: Kerberoastable accounts, AS-REP roastable, weak GPO, LLMNR enabled
- BloodHound kurulu SOC monitoring VM
- Kaynak: "Building an Active Directory Lab" (otolearning.com)

#### 21.2.4 SOC Lab
- ELK Stack (Elasticsearch + Logstash + Kibana) veya Splunk Free
- Sysmon tüm Windows VM'lerde
- Suricata/Snort IDS
- TheHive + MISP
- Velociraptor
- OpenCTI

#### 21.2.5 Network Lab
- pfSense: firewall ve router
- GNS3 veya EVE-NG: network simulation
- Zeek: ağ trafik analizi
- Arkime (Moloch): full packet capture

#### 21.2.6 Cloud Lab
- AWS Free Tier hesabı
- Azure Free Account ($200 kredi)
- GCP Free Tier
- CloudGoat (TF tabanlı vulnerable AWS)

---

## MODULE 21.3 — Portfolio ve Görünürlük

### Topics & Subtopics

#### 21.3.1 GitHub Portfolio
- Profil README.md: kimsin, ne yapıyorsun
- Pinned repos: en iyi projeler
- Araçlar: güvenlik araçları, scripts, automation
- CTF write-ups: repo olarak
- Lab dokümantasyonu
- Katkıda bulunulan açık kaynak projeler
- Commit geçmişi: aktif olmak önemli

#### 21.3.2 Teknik Blog
- CTF write-ups → malware analiz raporları → orijinal araştırma
- Düzenli yayın
- Social media paylaşımı: Twitter/X, LinkedIn
- Dev.to, Security community blogs

#### 21.3.3 CTF Yarışmaları
- **Başlangıç:** PicoCTF, CTFlearn, TryHackMe, OverTheWire
- **Orta:** HackTheBox (aktif makineler), CTFtime.org etkinlikleri
- **İleri:** DEF CON CTF Quals, PlaidCTF, Google CTF, Real World CTF
- CTF kategorileri: Web, Crypto, Pwn (binary exploit), Reversing, Forensics, OSINT, Misc
- Takım oluşturma (CTF team)

#### 21.3.4 Topluluk Katılımı
- Twitter/X güvenlik topluluğu: sektör uzmanlarını takip et
- Discord sunucuları: HTB, THM, SANS, Magnet Virtual Summit
- LinkedIn: networking, iş fırsatları
- Reddit: r/netsec, r/cybersecurity, r/AskNetsec
- Local BSides, DEF CON groups, OWASP Chapter
- Mentorship alma ve verme

#### 21.3.5 İş Arama
- CV hazırlama: teknik beceriler, projeler, sertifikalar
- LinkedIn optimizasyonu
- Hangi pozisyonlar: SOC Analyst, Pentest, CTI, IR, Security Engineer, Red Team
- Teknik mülakat hazırlığı:
  - Ağ soruları: TCP handshake, DNS çalışması, HTTP vs HTTPS
  - Güvenlik soruları: XSS vs CSRF farkı, SQL injection nasıl çalışır, DDoS mitigation
  - Senaryo soruları: "Sistemde zararlı trafik gördün, ne yaparsın?"
  - Lab/pratik testler: CTF tipi sorular
- STAR metodolojisi (Situation, Task, Action, Result)
- Salary benchmarking: Levels.fyi, Glassdoor, LinkedIn Salary

---

*→ Devam: [10_ROADMAPS.md](./10_ROADMAPS.md)*
