# BÖLÜM 6: CYBER THREAT INTELLIGENCE (CTI)
## Intelligence Lifecycle · OSINT · ATT&CK · Threat Actor Profiling · Reporting

---

# DOMAIN 15: CYBER THREAT INTELLIGENCE

## MODULE 15.1 — CTI Temelleri

### Why It Matters
CTI, tehditler gerçekleşmeden önce anlayıp önlem almayı sağlar. Stratejik kararlar, teknik savunmalar ve proaktif hunting'i besleyen istihbarat üretimi için kritiktir.

### Prerequisites
- Güvenlik temelleri, ağ bilgisi, OS bilgisi, SIEM temelleri

### Topics & Subtopics

#### 15.1.1 İstihbarat Kavramları
- Data → Information → Intelligence farkı
- İstihbarat türleri:
  - **Tactical (Teknik):** IOC'ler, hash, IP, domain, YARA kuralları
  - **Operational (Operasyonel):** TTP'ler, attack campaign'leri, C2 altyapı
  - **Strategic (Stratejik):** geopolitik bağlam, sektöre yönelik tehditler, risk kararları
- İstihbarat güvenilirliği: kaynak güvenilirliği + bilgi doğruluğu
- Admiral scale / NATO confidence rating
- Intelligence sharing: TLP (Traffic Light Protocol) — White, Green, Amber, Red
- ISAC (Information Sharing and Analysis Center): FS-ISAC, H-ISAC, E-ISAC

#### 15.1.2 İstihbarat Döngüsü (Intelligence Cycle)
1. **Direction/Planning:** ne bilmem gerekiyor? (Intelligence Requirement - IR)
2. **Collection:** veri toplama
3. **Processing:** ham veriyi bilgiye dönüştürme, normalization
4. **Analysis:** pattern tanıma, attribution, contextualization
5. **Dissemination:** doğru kitleye, doğru formatta
6. **Feedback:** döngüyü iyileştir

#### 15.1.3 CTI Use Cases
- Vulnerability prioritization (CVE önceliklendirme)
- Alert enrichment (SIEM / SOAR entegrasyonu)
- Threat hunting hypothesis üretme
- Incident response bağlam sağlama
- Security architecture kararları
- Executive risk raporları
- Supplier/vendor risk değerlendirme

---

## MODULE 15.2 — OSINT (Open Source Intelligence)

### Why It Matters
OSINT, kamuya açık kaynaklardan istihbarat toplama sanatıdır. CTI, red teaming ve araştırma için kritik bir beceridir.

### Topics & Subtopics

#### 15.2.1 OSINT Framework ve Kategoriler
- osintframework.com kategorileri
- OSINT kaynakları:
  - **Domain/IP:** WHOIS, passive DNS, IP geolocation, ASN, BGP routing
  - **Certificate:** cert.sh, censys, shodan
  - **Social Media:** LinkedIn, Twitter/X, Facebook, Instagram
  - **Search engines:** Google dorks, Bing, Yandex, DuckDuckGo
  - **Code repositories:** GitHub, GitLab, Bitbucket
  - **Pastes:** Pastebin, Ghostbin
  - **Dark web:** Tor hidden services, marketplaces
  - **Job postings:** teknoloji stack tespiti
  - **Company filings:** SEC EDGAR, Companies House

#### 15.2.2 Google Dorking
- `site:example.com filetype:pdf`
- `intitle:"index of"` — directory listing
- `inurl:admin`
- `"password" filetype:txt`
- `site:github.com "api_key" "company"`
- Google Hacking Database (GHDB)

#### 15.2.3 OSINT Araçları
- **theHarvester:** email, domain, subdomain toplama
- **Maltego:** görsel link analizi, transforms
- **SpiderFoot:** otomatik OSINT
- **Recon-ng:** modüler framework
- **Shodan:** internet'e açık cihaz arama
  - Shodan dorks: `port:3389 country:TR`, `product:Apache`
  - Shodan Monitor, Shodan Alerts
- **Censys:** ASN, sertifika araştırma
- **SecurityTrails:** DNS geçmişi, subdomain
- **Passive DNS:** VirusTotal, RiskIQ, Farsight DNSDB
- **WhoisXML API**
- **Have I Been Pwned (HIBP):** credential leak kontrolü
- **Dehashed:** credential search
- **Hunter.io:** email format tahmini
- **Phonebook.cz**
- **OSINT Industries:** çok kaynaklı profil
- **IntelX (Intelligence X):** dark web + leak arama

#### 15.2.4 Sosyal Medya OSINT
- Twitter/X: advanced search, timeline analizi, geolocation
- LinkedIn: çalışan profili, departman yapısı, teknoloji stack
- Instagram: lokasyon metadata, EXIF
- Yüz tanıma araçları: PimEyes (etik kullanım sınırları)
- Username lookup: Sherlock, WhatsMyName
- Reverse image search: Google, TinEye, Yandex
- EXIF data extraction: ExifTool

#### 15.2.5 Infrastructure OSINT
- Domain araştırma: registrar, creation date, nameservers
- IP adres araştırma: ASN, PTR, abuse contact
- SSL sertifika araştırma: organization, SAN, history
- BGP routing analizi: bgp.he.net
- Shodan internet scanner verisi
- Censys Search
- GreyNoise: internet scanner sınıflandırması
- Spamhaus / AbuseIPDB: reputation

---

## MODULE 15.3 — MITRE ATT&CK

### Why It Matters
MITRE ATT&CK, gerçek dünya saldırı davranışlarını yapılandırılmış bir çerçevede belgeler. Tehdit tespiti, red team operasyonları ve CTI raporlaması için endüstri standardıdır.

### Topics & Subtopics

#### 15.3.1 ATT&CK Framework Yapısı
- **Tactics (14 adet):** saldırganın genel hedefi
  - TA0001 Initial Access → TA0043 Reconnaissance → TA0042 Resource Development → TA0002 Execution → TA0003 Persistence → TA0004 Privilege Escalation → TA0005 Defense Evasion → TA0006 Credential Access → TA0007 Discovery → TA0008 Lateral Movement → TA0009 Collection → TA0011 C&C → TA0010 Exfiltration → TA0040 Impact
- **Techniques (~200+):** nasıl yapılır
- **Sub-techniques (~400+):** spesifik varyant
- **Procedures:** gerçek dünya saldırganların nasıl uyguladığı

#### 15.3.2 ATT&CK Matrices
- Enterprise Matrix: Windows, macOS, Linux, Cloud, Network, Containers
- Mobile Matrix: Android, iOS
- ICS Matrix: endüstriyel kontrol sistemleri
- PRE Matrix (Resource Development + Reconnaissance)

#### 15.3.3 ATT&CK Navigator
- Layer oluşturma: tehdit aktörünü seç, tekniklerini görselleştir
- Coverage analizi: hangi tekniklerin detection'ı var
- Gap analizi
- Heat map: frequency of technique usage
- Export: Excel, JSON, SVG

#### 15.3.4 ATT&CK Tabanlı Tehdit Aktörü Analizi
- Threat actor profili ATT&CK ile haritalama
- Campaign analizi: hangi TTP'ler kullanıldı
- Malware → ATT&CK mapping: neden bu malware bu grubu gösteriyor
- Sahte attribution önleme: farklı gruplarda ortak TTP'ler

---

## MODULE 15.4 — IOC Analizi

### Why It Matters
IOC (Indicator of Compromise), bir saldırının izlerini gösteren teknik artefaktlardır. Hızlı triage ve alert enrichment için kritiktir.

### Topics & Subtopics

#### 15.4.1 IOC Türleri
- **File-based IOC:**
  - MD5, SHA1, SHA256 hash
  - Dosya adı, boyut
  - İmport hash (imphash)
  - Fuzzy hash (ssdeep, TLSH)
  - Authentihash (authenticode)
  - PE metadata (compile time, PDB path)
- **Network IOC:**
  - IP adresi (single, CIDR range)
  - Domain, subdomain, FQDN
  - URL pattern
  - JA3/JA3S (TLS fingerprint)
  - User-Agent string
  - HTTP header patterns
- **Host-based IOC:**
  - Registry key / value
  - File path / mutex
  - Named pipe
  - Process name / command line
  - Scheduled task name
  - Service name
- **Email IOC:**
  - Sender email / domain
  - Email subject pattern
  - Attachment hash
  - URL in email body

#### 15.4.2 IOC Yaşam Döngüsü ve Sınırlamaları
- Pyramid of Pain: IOC ne kadar zor değiştirilir?
  - Hash → kolay (dosyayı 1 bit değiştir)
  - IP/Domain → nispeten kolay (altyapı değiştir)
  - Network artifacts → zor
  - Host artifacts → zor
  - Tools → çok zor
  - TTPs → en zor
- IOC expiry: stale IOC sorunları
- False positive yönetimi
- Context olmadan IOC değersiz

#### 15.4.3 IOC Analiz Araçları
- **VirusTotal:** multi-AV, WHOIS, passive DNS, sandbox, community notes
  - VT Graph: IOC ilişki haritası
  - VT Intelligence (ücretli): gelişmiş arama
- **AbuseIPDB:** IP reputation
- **URLScan.io:** URL analizi, screenshot
- **Hybrid Analysis / Joe Sandbox:** sandbox analizi
- **MalwareBazaar:** malware sample repository
- **Any.run:** interactive sandbox
- **Shodan, Censys:** IP infrastructure analizi
- **GreyNoise:** benign/malicious scanner ayrımı
- **Pulsedive:** IOC enrichment
- **OTX (AlienVault):** community IOC sharing

#### 15.4.4 STIX ve TAXII
- **STIX 2.1 (Structured Threat Information Expression):**
  - STIX Objects: Indicator, Malware, Threat Actor, Attack Pattern, Campaign, Course of Action, Tool, Vulnerability, Identity, Observed Data, Report, Relationship, Sighting
  - STIX Relationship: Indicator indicates Malware, Threat Actor uses Tool, Campaign uses Malware
  - JSON format
- **TAXII 2.1 (Trusted Automated Exchange of Intelligence Information):**
  - Collection, API Root, Discovery
  - Push (TAXII Client → Server) vs Pull (Server → Client)
- **MISP (Malware Information Sharing Platform):**
  - Event yapısı: Attributes, Objects, Tags, Galaxies
  - MISP Galaxies: ATT&CK, ransomware, threat actor
  - MISP Feeds: liste ve entegrasyon
  - Sharing groups ve trust circles
  - API kullanımı
  - MISP → SIEM entegrasyonu

---

## MODULE 15.5 — Tehdit Aktörü Profili ve Campaign Analizi

### Topics & Subtopics

#### 15.5.1 Tehdit Aktörü Kategorileri
- **Nation-State APT:**
  - China: APT1, APT10, APT41, Volt Typhoon
  - Russia: APT28 (Fancy Bear), APT29 (Cozy Bear), Sandworm, Turla
  - Iran: APT33, APT34 (OilRig), Charming Kitten
  - North Korea: Lazarus Group, Kimsuky, Andariel
  - US/Five Eyes: Equation Group (NSA)
- **Ransomware Groups (Financially Motivated):**
  - LockBit, BlackCat/ALPHV, Cl0p, Hive, BlackBasta, REvil/Sodinokibi, Conti (çözülmüş)
  - RaaS (Ransomware-as-a-Service) modeli
- **Cybercriminal Organizations:** FIN7, FIN6, TA505
- **Hacktivists:** Anonymous, KillNet
- **Insider Threats**
- **Script Kiddies**

#### 15.5.2 Tehdit Aktörü Profil Bileşenleri
- **Identification:** isim, takma ad, alias
- **Attribution confidence:** high/medium/low
- **Motivation:** espionage, financial, disruption, ideology
- **Targets:** sektörler, ülkeler, organizasyon büyüklüğü
- **TTPs:** ATT&CK mapping
- **Malware toolset:** kullandıkları özgün araçlar
- **Infrastructure patterns:** domain naming convention, hosting provider
- **Operational history:** timeline of campaigns
- **Intelligence sources:** public reports, government advisories
- **Counter-attribution:** birden fazla aktörün aynı tool kullanması

#### 15.5.3 Campaign Analizi
- Campaign tanımı: belirli hedefe yönelik, belirli süredeki saldırı serisi
- Campaign clustering: ortak IOC, TTP, altyapı
- Attribution chain: malware → infrastructure → operator → sponsor
- Diamond Model of Intrusion Analysis:
  - Adversary ←→ Infrastructure
  - ↕                    ↕
  - Capability ←→ Victim
  - Meta-features: timestamp, phase, result, direction, methodology
- Temporal analysis: when → when detected → when contained
- Campaign overlap: hangi grubun hangi campaign'de olduğu

#### 15.5.4 Malware Family Analizi (CTI Perspektifi)
- Malware naming conventions: vendor, CISA, community
- Malware capability mapping (ATT&CK)
- Malware code similarity analizi (Bindiff, TLSH)
- Code reuse tespiti
- Malware geliştirme ortamı artifact'ları: PDB paths, compile timestamps, strings
- Shared infrastructure: same C2, same certificate

---

## MODULE 15.6 — İstihbarat Raporlama

### Topics & Subtopics

#### 15.6.1 Rapor Türleri
- **Tactical Alert:** hızlı, IOC odaklı, SOC için
- **Malware Analysis Report:** teknik derinlik, RE bulgular
- **Campaign Report:** bir saldırı kampanyasının tam analizi
- **Threat Actor Profile:** aktörün kapsamlı tanımı
- **Strategic Threat Assessment:** yönetim için, iş riski odaklı
- **Vulnerability Intelligence:** CVE bağlamı, istismar olasılığı

#### 15.6.2 Rapor Kalitesi
- Structured Analytic Techniques (SAT):
  - Analysis of Competing Hypotheses (ACH)
  - Key Assumptions Check
  - Devil's Advocacy
- Bias farkındalığı: confirmation bias, anchoring bias
- Source citation ve güvenilirlik değerlendirme
- Confidence level belirtme
- Actionable intelligence: ne yapmalı?

#### 15.6.3 Yayım Kanalları
- TLP ile kısıtlama
- ISAC paylaşımı
- MISP event olarak yayım
- Blog/public report
- Government sharing: CISA, NCSC advisories
- Internal stakeholder briefing

### Recommended Tools
- MISP (Malware Information Sharing Platform)
- OpenCTI (knowledge management platform)
- Maltego
- SpiderFoot HX
- theHarvester
- Shodan, Censys
- VirusTotal Intelligence
- Yeti (Yet Another Threat Intelligence)
- CRITs

### Recommended Books
- *Intelligence-Driven Incident Response* — Rebekah Brown, Scott Roberts
- *The Threat Intelligence Handbook* — CyCognito (ücretsiz)
- *Structured Analytic Techniques for Intelligence Analysis* — Heuer, Pherson

### Recommended Courses
- SANS FOR578: Cyber Threat Intelligence
- Recorded Future University (ücretsiz online)
- MITRE ATT&CK Defender (MAD) — ücretsiz
- IBM CTI for Beginners (Coursera)

### Practical Projects
1. Bir APT grubunun (örn. APT29) tüm kamuya açık raporlarını topla, ATT&CK'a haritalandır
2. MISP kur, kendi private instance'ında IOC yönet
3. OpenCTI kur ve MISP + ATT&CK entegrasyonu yap
4. Bir malware sample için CTI raporu yaz
5. OSINT ile bir threat actor'ün altyapısını haritalandır
6. ATT&CK Navigator ile detection coverage analizi yap
7. Bir kampanyayı Diamond Model ile analiz et

---

*→ Devam: [07_MALWARE_RE.md](./07_MALWARE_RE.md)*
