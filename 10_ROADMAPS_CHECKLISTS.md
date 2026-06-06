# BÖLÜM 10: ROADMAPLAR, PLANLAR VE CHECKLISTLER
## 12-Month Plan · 24-Month Plan · Skill Tree · Checklists · Reading Order

---

# 12 AYLIK ÖĞRENME PLANI

## AY 1-2: Foundation (Sıfırdan Başlayanlar İçin)

### Ay 1: Bilgisayar ve Ağ Temelleri
**Hafta 1-2:**
- [ ] CS50 (Harvard) başlat — ilk 4 haftalık konu
- [ ] VirtualBox veya VMware kur
- [ ] Kali Linux ve Ubuntu Server VM kur
- [ ] Bilgisayar mimarisi: CPU, bellek, depolama (01_FOUNDATIONS.md — Domain 1)
- [ ] OSI modeli ve TCP/IP öğren

**Hafta 3-4:**
- [ ] Linux temel komutları: `ls`, `cd`, `grep`, `awk`, `find`, permissions
- [ ] OverTheWire: Bandit 0-15 çöz
- [ ] Wireshark kur ve kendi ağını yakala
- [ ] nmap ile home lab tara
- [ ] Ağ simülasyonu: GNS3 veya Packet Tracer

**Hedef Sertifika Hazırlığı:** CompTIA Network+

---

### Ay 2: Linux + Windows + Python Temelleri
**Hafta 1-2:**
- [ ] Linux yönetimi derinlemesine: servisler, süreçler, kullanıcılar
- [ ] Bash scripting: basit otomasyon scriptleri
- [ ] Windows Event Log analizi başlat
- [ ] Sysinternals Suite kur ve keşfet

**Hafta 3-4:**
- [ ] Python başlangıç: Automate the Boring Stuff
- [ ] Python ile basit port scanner yaz
- [ ] TryHackMe: Pre-Security path başlat
- [ ] CompTIA Security+ çalışmaya başla

**Hedef:** Python'da basit araç yazabilmek, Linux'u rahat kullanmak

---

## AY 3-4: Güvenlik Temelleri

### Ay 3: Security Fundamentals + Cryptography
**Hafta 1-2:**
- [ ] CIA Triad, Risk Management, Security Controls öğren
- [ ] Threat modeling: STRIDE ile bir sistem analiz et
- [ ] Kriptografi: simetrik, asimetrik, hash, TLS
- [ ] OpenSSL ile kendi sertifika zinciri oluştur

**Hafta 3-4:**
- [ ] OWASP Top 10 — her birini oku ve anla
- [ ] PortSwigger Web Academy başlat: ilk 3 bölüm
- [ ] Burp Suite Community Edition kur ve kullanmayı öğren
- [ ] DVWA kur, SQL injection ve XSS dene

**Hedef Sertifika:** CompTIA Security+ (Ay 3 sonu veya Ay 4 başı)

---

### Ay 4: Web Güvenliği Derinleştirme
**Hafta 1-2:**
- [ ] PortSwigger Academy: SQL injection, Authentication, XSS labları
- [ ] HTTP istek/yanıt analizini mükemmelleştir
- [ ] Python ile basit web scraper ve directory brute-forcer yaz
- [ ] FFUF, Gobuster kullanımını öğren

**Hafta 3-4:**
- [ ] TryHackMe: OWASP Top 10 room tamamla
- [ ] SSRF, XXE, SSTI lablarını yap
- [ ] İlk HTB Starting Point makinelerini çöz
- [ ] Bug bounty platformlarını araştır (HackerOne, Bugcrowd)

---

## AY 5-6: Active Directory ve Network Hacking

### Ay 5: Active Directory
**Hafta 1-2:**
- [ ] AD lab kur: Windows Server 2019 DC + 2x Windows 10
- [ ] Kerberos protokolünü derinlemesine öğren
- [ ] BloodHound kur ve AD'yi analiz et
- [ ] Kerberoasting, AS-REP Roasting dene

**Hafta 3-4:**
- [ ] NTLM relay: Responder + ntlmrelayx lab
- [ ] Mimikatz: LSASS dump, Pass-the-Hash
- [ ] PowerView ile AD enumeration
- [ ] impacket: GetNPUsers, secretsdump

---

### Ay 6: Penetration Testing Temelleri
**Hafta 1-2:**
- [ ] Metasploit Framework öğren
- [ ] TCM Security: Practical Ethical Hacking başlat
- [ ] HTB Starting Point + Easy makineleri çöz (5-10 makine)
- [ ] Rapor yazma: her makine için kısa write-up

**Hafta 3-4:**
- [ ] eJPT veya PNPT exam hazırlığı
- [ ] Network scanning ve exploitation metodolojisi
- [ ] Privilege escalation: LinPEAS, WinPEAS, GTFOBins
- [ ] Initial access: phishing simulation (GoPhish lab)

**Hedef Sertifika:** eJPT veya PNPT (Ay 6)

---

## AY 7-8: Defensive Security + SIEM

### Ay 7: SOC ve Detection Engineering
**Hafta 1-2:**
- [ ] Splunk veya Elastic Stack kur
- [ ] Windows Event Log ve Sysmon'u SIEM'e bağla
- [ ] Kritik Event ID'leri öğren (4624, 4625, 4688, 4698, 7045)
- [ ] İlk detection kuralını yaz

**Hafta 3-4:**
- [ ] Sigma framework öğren ve kural yaz
- [ ] Atomic Red Team ile detection testleri çalıştır
- [ ] TryHackMe: SOC Level 1 path
- [ ] CyberDefenders: LetsDefend platform başlat

---

### Ay 8: Threat Intelligence + Hunting
**Hafta 1-2:**
- [ ] MITRE ATT&CK framework derinlemesine
- [ ] OSINT araçları: theHarvester, SpiderFoot, Shodan
- [ ] MISP kur ve IOC yönet
- [ ] CTI raporu yaz (seçilen APT grup)

**Hafta 3-4:**
- [ ] Threat hunting hypothesis oluştur ve çalıştır
- [ ] Velociraptor kur ve VQL öğren
- [ ] Network forensics: Zeek + Arkime lab
- [ ] BTL1 sınavı hazırlığı

**Hedef Sertifika:** BTL1 (Blue Team Level 1)

---

## AY 9-10: Malware Analizi Giriş + Forensics

### Ay 9: Static ve Dynamic Analiz
**Hafta 1-2:**
- [ ] FlareVM ve REMnux kur
- [ ] Practical Malware Analysis kitabı başlat (Chapter 1-5)
- [ ] PE analizi: pestudio, PE-bear ile gerçek sample incele
- [ ] FLOSS ile string analizi yap

**Hafta 3-4:**
- [ ] Dynamic analiz: Procmon, ProcExp, Regshot ile sandbox analizi
- [ ] FakeNet-NG ile ağ simülasyonu
- [ ] MalwareBazaar'dan basit bir sample analiz et
- [ ] İlk YARA kuralını yaz

---

### Ay 10: Forensics + Incident Response
**Hafta 1-2:**
- [ ] Volatility 3 ile bellek analizi: pslist, netscan, malfind
- [ ] Eric Zimmerman Tools ile Windows artifact analizi
- [ ] KAPE kur ve artifact toplama
- [ ] Disk image al ve analiz et

**Hafta 3-4:**
- [ ] TheHive + MISP + Cortex entegrasyonu kur
- [ ] CyberDefenders: Forensics challenge çöz
- [ ] IR playbook yaz (ransomware senaryosu)
- [ ] GCIH veya GCFA hazırlık başlat

---

## AY 11-12: Uzmanlık Seçimi + Sertifika

### Ay 11: OSCP veya Uzmanlaşma
**Senaryo A (Red Team):**
- [ ] OSCP lab başlat (PEN-200)
- [ ] HTB Pro Labs: RastaLabs veya Offshore
- [ ] Cobalt Strike / Havoc öğren
- [ ] Custom shellcode loader geliştir

**Senaryo B (Blue Team / CTI):**
- [ ] SANS FOR578 materyalleri çalış
- [ ] OpenCTI kur ve entegre et
- [ ] Tam APT campaign analizi yap ve rapor yaz
- [ ] Sentinel/Splunk gelişmiş detection kuralları

**Senaryo C (Cloud Security):**
- [ ] AWS Security Specialty hazırlığı
- [ ] CloudGoat pentest et
- [ ] Terraform ile güvenli altyapı yaz
- [ ] Container/K8s security hardening

---

### Ay 12: Portfolio + Sertifika + İş Başvurusu
**Hafta 1-2:**
- [ ] GitHub portfolio düzenle
- [ ] En az 3 CTF write-up veya blog post yayınla
- [ ] LinkedIn profili optimize et
- [ ] İlk sertifika sınavı (OSCP, GCIH, BTL1, veya GCTI)

**Hafta 3-4:**
- [ ] Özgeçmiş hazırla
- [ ] Mülakat hazırlığı: teknik sorular
- [ ] Community katılımı artır: Discord, Twitter
- [ ] İlk iş başvuruları

---

# 24 AYLIK ÖĞRENME PLANI (Detaylı)

## Ay 1-12: Yukarıdaki 12 Aylık Plan

## Ay 13-14: Derinleştirme

### Red Team Yolu:
- [ ] OSCP tamamla (eğer bitmemişse)
- [ ] CRTO kurs başlat (Zero-Point Security)
- [ ] Advanced evasion: AMSI bypass, EDR bypass tekniklerini öğren
- [ ] C2 infrastructure: Cobalt Strike malleable profiles
- [ ] HTB Pro Labs: Cybernetics

### Blue Team Yolu:
- [ ] SANS FOR508 (GCFA) hazırlığı
- [ ] Advanced SIEM: correlation rules, ML detection
- [ ] Deception technology: honeypot kurulumu
- [ ] MITRE Shield (aktif defense)
- [ ] Purple team egzersizleri

---

## Ay 15-16: Assembly ve Reverse Engineering

- [ ] x86/x64 Assembly derinlemesine öğren
- [ ] Ghidra ile crackme çözmeye başla
- [ ] x64dbg ile debug etmeyi öğren
- [ ] Practical Malware Analysis Chapters 9-19
- [ ] OpenSecurityTraining2: RE courses
- [ ] Process injection tekniklerini RE'den incele

---

## Ay 17-18: Cloud Security + Security Architecture

- [ ] AWS Security Specialty sertifikası al
- [ ] Azure AZ-500 veya Microsoft Defender for Cloud
- [ ] Kubernetes security hardening projesi
- [ ] Zero Trust architecture tasarım projesi
- [ ] CCSK (Cloud Security Alliance)
- [ ] CISA advisory'lerini takip et ve analiz et

---

## Ay 19-20: Advanced Offensive (Red Team Yolu)

- [ ] CRTO veya OSEP tamamla
- [ ] Custom C# / C++ implant geliştir
- [ ] Kernel driver temelleri
- [ ] OPSEC ileri seviye
- [ ] Internal red team exercise yönet

## Ay 19-20: Advanced Defensive (Blue Team Yolu)

- [ ] GREM (malware RE) hazırlık
- [ ] Threat intelligence program kur
- [ ] Deception grid: distributed honeypots
- [ ] Security metrics program geliştir
- [ ] CISSP hazırlığı başlat

---

## Ay 21-22: Araştırma ve Katkı

- [ ] Black Hat / DEF CON CFP başvurusu
- [ ] Açık kaynak projeye katkı (Sigma, BloodHound, Volatility)
- [ ] Orijinal araştırma yayınla
- [ ] CVE keşfi veya bug bounty kritik buluş
- [ ] Konferans sunumu yap

---

## Ay 23-24: İleri Sertifikalar + Kariyer

- [ ] CISSP (5 yıl deneyim gerekli, bu süreye sayılıyor)
- [ ] GREM, GCIA, GCFE (odağa göre)
- [ ] Mentorluk: junior analistlere mentorluk yap
- [ ] Blog aktif tut: ayda 2+ yazı
- [ ] Konferans konuşmacısı olarak katılım
- [ ] Kıdemli pozisyon veya uzmanlık geçişi

---

# TAM YETKİNLİK AĞACI (Skill Tree)

```
CYBERSECURITY SKILL TREE
│
├── FOUNDATION (Level 0-1)
│   ├── Computer Architecture [✓ required for all]
│   ├── Networking [✓ required for all]
│   ├── Linux Administration [✓ required for all]
│   ├── Windows Administration [✓ required for all]
│   └── Programming Basics [✓ required for all]
│
├── CORE SECURITY (Level 2)
│   ├── Security Fundamentals ──→ [requires: Foundation]
│   ├── Cryptography ──────────→ [requires: Math, Programming]
│   ├── Web Technologies ──────→ [requires: Networking, Programming]
│   └── Database Security ──────→ [requires: SQL, Web Tech]
│
├── INTERMEDIATE (Level 3)
│   ├── Web Security ──────────→ [requires: Web Tech, Crypto]
│   ├── Active Directory ──────→ [requires: Windows, Networking, Crypto]
│   ├── Network Security ──────→ [requires: Networking, Security Core]
│   └── Cloud Basics ──────────→ [requires: Networking, Linux, Web Tech]
│
├── ADVANCED (Level 4)
│   ├── Red Teaming ───────────→ [requires: Web Security, AD, Network]
│   ├── SOC/SIEM ──────────────→ [requires: Logging, Network, OS]
│   ├── Detection Engineering ─→ [requires: SOC, ATT&CK, Scripting]
│   ├── Threat Hunting ────────→ [requires: SOC, CTI, SIEM]
│   ├── Incident Response ─────→ [requires: Forensics, SOC, Malware]
│   ├── Threat Intelligence ───→ [requires: OSINT, Security Core, SIEM]
│   ├── Digital Forensics ─────→ [requires: OS Internals, Filesystems]
│   └── Cloud Security ────────→ [requires: Cloud Basics, IAM, Network]
│
└── EXPERT (Level 5)
    ├── Malware Analysis ──────→ [requires: RE, C, Windows Internals]
    ├── Reverse Engineering ───→ [requires: Assembly, C, OS Internals]
    ├── Exploit Development ───→ [requires: RE, C, Memory Mgmt]
    ├── Security Research ─────→ [requires: All Advanced + RE]
    ├── Security Architecture ─→ [requires: All Domains]
    └── Advanced Cloud/K8s ────→ [requires: Cloud, Container, Network]
```

---

# ÖĞRENİM BAĞIMLILIK GRAFİĞİ

```
Computer Architecture
        ↓
    OS Fundamentals
    /           \
Linux          Windows
   \           /
    Networking
        ↓
Security Fundamentals + Cryptography
        ↓               ↓
    Web Tech        Programming (Python, C, Bash)
        ↓               ↓
    Web Security ←── Scripting Automation
        ↓
    Active Directory
        ↓
  ┌─────┴─────────────────────┐
  ↓                           ↓
Red Teaming              SOC/SIEM/Detection
  ↓                           ↓
C2/OPSEC              Threat Hunting
  ↓                           ↓
  └──────────→ CTI ←──────────┘
                ↓
           Forensics/IR
                ↓
        Malware Analysis
                ↓
        Reverse Engineering
                ↓
       Security Research / Exploit Dev
```

---

# ÖNERİLEN OKUMA SIRASI (KİTAPLAR)

## Aşama 1: Foundation (Ay 1-3)
1. *The Linux Command Line* — William Shotts (ücretsiz)
2. *TCP/IP Illustrated Vol. 1* — W. Richard Stevens (referans)
3. *Automate the Boring Stuff with Python* — Al Sweigart (ücretsiz)

## Aşama 2: Security Core (Ay 3-6)
4. *The Web Application Hacker's Handbook* — Stuttard & Pinto
5. *Serious Cryptography* — Jean-Philippe Aumasson
6. *Hacking: The Art of Exploitation* — Jon Erickson

## Aşama 3: Offensive (Ay 6-12)
7. *The Hacker Playbook 3* — Peter Kim
8. *Penetration Testing* — Georgia Weidman
9. *Red Team Development and Operations* — Vest & Tubberville
10. *Bug Bounty Bootcamp* — Vickie Li

## Aşama 4: Defensive + Intelligence (Ay 8-14)
11. *The Practice of Network Security Monitoring* — Richard Bejtlich
12. *Applied Incident Response* — Steve Anson
13. *Intelligence-Driven Incident Response* — Brown & Roberts
14. *The Art of Memory Forensics* — Ligh, Case, Levy, Walters

## Aşama 5: Malware + RE (Ay 9-18)
15. *Practical Malware Analysis* — Sikorski & Honig (ZORUNLU)
16. *Malware Analyst's Cookbook* — Ligh et al.
17. *Reversing: Secrets of Reverse Engineering* — Eilam
18. *The Shellcoder's Handbook* — Koziol et al.

## Aşama 6: Architecture + Research (Ay 18-24)
19. *Security Engineering* — Ross Anderson (ücretsiz online)
20. *Zero Trust Networks* — Gilman & Barth
21. *Windows Internals Part 1 & 2* — Russinovich et al.
22. *Cryptography Engineering* — Ferguson, Schneier, Kohno

---

# ÖNERİLEN PLATFORM SIRASI

## Ücretsiz Platformlar
1. **OverTheWire Bandit** (Linux temelleri) — Başlangıç
2. **TryHackMe** — Structured path, beginner-friendly
3. **PortSwigger Web Academy** — Web security (ZORUNLU)
4. **PicoCTF** — Genel CTF başlangıç
5. **CyberDefenders** — Blue team challenges
6. **HackTheBox** — Active machine, harder
7. **CTFtime.org** — CTF takvimi
8. **SANS Cyber Aces** — Ücretsiz kurs

## Ücretli Platformlar (Değeri Yüksek)
1. **TCM Security** — Uygun fiyat, pratik
2. **HTB Academy** — Structured, kapsamlı
3. **Offensive Security (OSCP, OSEP)** — Endüstri standardı
4. **Zero-Point Security (CRTO)** — Red team
5. **Sektor7** — Malware geliştirme

---

# KENDİ KENDİNE DEĞERLENDİRME CHECKLİSTLERİ

## ✅ Level 0: Absolute Beginner Checklist
- [ ] TCP three-way handshake'i açıklayabilirim
- [ ] OSI'ın 7 katmanını ve her birinin görevini sayabilirim
- [ ] Linux'ta dosya bulma, filtreleme, metin işleme yapabilirim
- [ ] Bash scripti yazabilirim
- [ ] Windows Event Viewer'ı açıp log okuyabilirim
- [ ] Wireshark'ta basit packet capture yapabilirim
- [ ] VM kurabilir ve snapshot alabilirim
- [ ] Python'da basit script yazabilirim
- [ ] HTTP request/response yapısını açıklayabilirim
- [ ] nmap ile port taraması yapabilirim

## ✅ Level 1: Beginner Checklist
- [ ] SQL injection attack'i açıklayabilir ve lab ortamında yapabilirim
- [ ] XSS reflected, stored, DOM-based'i ayırt edebilirim
- [ ] Kali Linux'ta temel araçları kullanabilirim
- [ ] Metasploit Framework'ü kullanabilirim
- [ ] Linux privilege escalation vektörlerini sayabilirim
- [ ] Simetrik ve asimetrik şifrelemeyi açıklayabilirim
- [ ] TLS handshake'i adım adım açıklayabilirim
- [ ] OWASP Top 10'u ezberlemeden açıklayabilirim
- [ ] Temel firewalling: iptables kuralı yazabilirim
- [ ] Bir CTF makinesini (easy) bağımsız çözebilirim

## ✅ Level 2: Intermediate Checklist
- [ ] Active Directory'de Kerberoasting yapabilirim
- [ ] BloodHound ile attack path bulabilirim
- [ ] Mimikatz ile LSASS dump ve PtH yapabilirim
- [ ] NTLM relay saldırısı gerçekleştirebilirim
- [ ] SIEM'de custom detection kuralı yazabilirim
- [ ] Sigma kuralı yazabilir ve SIEM'e dönüştürebilirim
- [ ] Basit bir malware'ı statik analiz edebilirim (PE analizi, strings)
- [ ] Volatility ile memory analizi yapabilirim (pslist, netscan, malfind)
- [ ] OSINT ile bir hedefi araştırabilirim
- [ ] Web uygulamasında SSRF ve XXE bulup exploit edebilirim

## ✅ Level 3: Advanced Checklist
- [ ] Full red team methodology uygulayabilirim (recon → exfil)
- [ ] Custom C2 implant kavramını anlayabilirim ve lab'da çalıştırabilirim
- [ ] EDR evasion tekniklerini (kavramsal olarak) açıklayabilirim
- [ ] Assembly kodunu okuyup anlamlandırabilirim
- [ ] x64dbg ile malware debug edebilirim
- [ ] Malware için full analiz raporu yazabilirim
- [ ] Threat actor profili oluşturabilirim (ATT&CK mapping dahil)
- [ ] Incident Response plan yürütebilirim (triage → contain → eradicate)
- [ ] AWS/Azure'da IAM privilege escalation yapabilirim (lab)
- [ ] Kubernetes cluster'ı pentest edebilirim

## ✅ Level 4: Expert Checklist
- [ ] Sıfırdan shellcode yazabilirim
- [ ] Buffer overflow exploit geliştirebilirim (stack ve heap)
- [ ] Yeni bir malware ailesini bağımsız analiz edip raporlayabilirim
- [ ] Kernel-level malware'ı anlayabilir ve tespitini yapabilirim
- [ ] Güvenlik mimarisi tasarlayabilir ve tehdit modelleyebilirim
- [ ] CVE process'ini yönetebilirim ve PoC geliştirebilirim
- [ ] Black Hat / DEF CON kalitesinde araştırma üretebilirim
- [ ] Büyük ölçekli purple team exercise yönetebilirim
- [ ] Kapsamlı CTI programı kurabilir ve yönetebilirim
- [ ] Junior/mid-level analistleri mentorluk ile yetiştirebilirim

---

# ÜCRETSİZ KAYNAK LİSTESİ (Tüm Bölümler)

## Kitaplar (Ücretsiz Online)
- *The Linux Command Line*: linuxcommand.org
- *Operating Systems: Three Easy Pieces*: ostep.org
- *Security Engineering* (3rd ed): cl.cam.ac.uk/~rja14
- *Automate the Boring Stuff*: automatetheboringstuff.com
- *Cryptopals Challenges*: cryptopals.com

## Kurslar (Ücretsiz / Audit)
- CS50 (Harvard): edx.org
- Dan Boneh Cryptography: Coursera
- Google Cybersecurity Certificate: Coursera (ilk ay ücretsiz)
- Cisco NetAcad: CCNA materials ücretsiz
- MIT OpenCourseWare: 6.858 Computer Systems Security

## Platformlar (Ücretsiz Tier)
- TryHackMe: 30+ ücretsiz room
- HackTheBox: retired machines (free account)
- PortSwigger Web Academy: tamamen ücretsiz
- PicoCTF: ücretsiz CTF
- CyberDefenders: ücretsiz challenges
- OverTheWire: tamamen ücretsiz

## Araçlar (Tamamen Ücretsiz)
- Kali Linux, Parrot OS, REMnux, FlareVM
- Ghidra (NSA), x64dbg, Volatility 3
- Wireshark, Zeek, Suricata
- Metasploit (Community)
- BloodHound, Impacket
- TheHive, MISP, OpenCTI
- Elastic Stack (ELK), Splunk Free (500MB/day)
- Atomic Red Team, CALDERA, Velociraptor

---

*Bu roadmap tamamlandı. Toplam 11 dosya, 22 domain, 60+ modül.*
*Başarılar kral! 🛡️*
