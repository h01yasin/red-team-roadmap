# BÖLÜM 5: DEFENSIVE SECURITY
## SOC · SIEM · Detection Engineering · Threat Hunting · Forensics · Incident Response

---

# DOMAIN 12: SOC OPERATIONS

## MODULE 12.1 — SOC Temelleri

### Why It Matters
Security Operations Center, kurumların siber tehditlere karşı 7/24 savunma hattıdır. SOC analistleri; triage, detection ve response için metodolojik yaklaşım geliştirir.

### Prerequisites
- Networking, Windows/Linux temelleri, Web güvenliği, temel güvenlik kavramları

### Topics & Subtopics

#### 12.1.1 SOC Yapısı ve Roller
- **SOC Tier 1 (Alert Analyst):** alert triage, false positive filtreleme, ticket açma
- **SOC Tier 2 (Incident Responder):** derinlemesine analiz, IR sürecini yürütme
- **SOC Tier 3 (Threat Hunter / Senior):** proaktif hunting, detection geliştirme
- **SOC Manager:** ekip yönetimi, metrik takibi, reporting
- **Detection Engineer:** SIEM kuralları, analitik geliştirme
- MSSP (Managed Security Service Provider) modeli
- Hybrid SOC modeli

#### 12.1.2 SOC Metrikleri
- Mean Time to Detect (MTTD)
- Mean Time to Respond (MTTR)
- Mean Time to Contain (MTTC)
- Alert volume ve false positive oranı
- MTTA (Mean Time to Acknowledge)
- SLA (Service Level Agreement) metrikleri
- Dwell time (ihlal fark edilene kadar geçen süre)
- SOC maturity model

#### 12.1.3 Alert Triage Metodolojisi
- Alert bağlamı: kaynak, hedef, zaman, protokol
- False positive değerlendirme
- Önceliklendirme: severity + business impact
- Enrichment: tehdit istihbaratı ile ilişkilendirme
- Pivot: benzer olaylar, host, network context
- Decision: escalate, close, investigate
- Documentation

---

## MODULE 12.2 — SIEM

### Why It Matters
SIEM (Security Information and Event Management), log aggregation, correlation ve alert'lerin merkezi sistemidir. Her SOC analistinin derinlemesine bilmesi gereken temel platformdur.

### Topics & Subtopics

#### 12.2.1 SIEM Mimarisi
- Log collection: agent (Beats, NXLog, Splunk UF), agentless (Syslog, WEF)
- Normalization ve parsing
- Indexing ve storage
- Correlation engine
- Alerting
- Dashboards ve visualization
- Case management entegrasyonu

#### 12.2.2 Log Kaynakları
- **Windows:** Security Event Log, Sysmon, PowerShell, WMI, Firewall
- **Linux:** auth.log, syslog, auditd, application logs
- **Network:** Firewall logs, IDS/IPS alerts, NetFlow, Proxy logs, DNS logs
- **Active Directory:** DC security events, Kerberos events
- **Web Server:** Apache/Nginx access log, error log
- **EDR:** Process events, network events, file events
- **Cloud:** CloudTrail (AWS), Unified Audit Log (O365), Azure Monitor
- **Email:** Exchange logs, spam filter logs
- **VPN:** Connection logs, failed auth

#### 12.2.3 Splunk
- Splunk mimarisi: Indexer, Search Head, Forwarder, Deployment Server
- SPL (Search Processing Language):
  - `index=windows EventCode=4625 | stats count by src_ip`
  - `| timechart`, `| table`, `| eval`, `| rex`, `| lookup`
  - Subsearches
  - Macros, saved searches
  - CIM (Common Information Model) data models
  - Splunk ESCU (Enterprise Security Content Update)
  - Notable Events ve Risk Framework
- Splunk ES (Enterprise Security)
- SOAR entegrasyonu (Splunk SOAR / Phantom)

#### 12.2.4 Elastic Stack (ELK)
- Elasticsearch: indexing, sharding, query DSL
- Logstash: log pipeline, input/filter/output
- Kibana: dashboards, Discover, Alerts, Lens
- Beats: Filebeat, Winlogbeat, Packetbeat, Metricbeat
- Fleet ve Elastic Agent
- EQL (Event Query Language): sequence queries
- KQL (Kibana Query Language)
- Detection Rules: Elastic Security prebuilt rules

#### 12.2.5 Microsoft Sentinel
- Connector'lar: Office 365, Azure AD, Defender, CEF, Syslog
- KQL (Kusto Query Language) detaylı:
  - `SecurityEvent | where EventID == 4625 | summarize count() by Computer`
  - `join`, `extend`, `project`, `mv-expand`
  - `arg_max`, `arg_min`, time series
- Analytics Rules: NRT (Near Real-Time), Scheduled, ML
- Hunting queries
- Workbooks
- Playbooks (Azure Logic Apps) — SOAR
- UEBA (User and Entity Behavior Analytics)
- Threat Intelligence integration

#### 12.2.6 Diğer SIEM Platformları
- IBM QRadar: offense management, DSM
- Chronicle (Google): YARA-L, UDM
- Securonix
- LogRhythm

---

## MODULE 12.3 — Detection Engineering

### Why It Matters
Detection Engineering, tehdit istihbaratını eyleme dönüştürür. İyi detection mühendisleri hem offensive hem defensive bilgiye sahiptir.

### Topics & Subtopics

#### 12.3.1 Detection Mühendisliği Temelleri
- Detection yaklaşımları:
  - Signature-based (IoC): specific hash, IP, domain
  - Anomaly-based: baseline'dan sapma
  - Behavior-based (TTP): saldırgan davranış pattern'i
  - Heuristic: kural kombinasyonu
- Detection lifecycle: idea → design → build → test → tune → retire
- Pyramid of Pain: Hash → IP → Domain → Network/Host Artifacts → Tools → TTPs

#### 12.3.2 ATT&CK Tabanlı Detection
- ATT&CK tekniğini seç
- Saldırı davranışını anla
- Log kaynaklarını belirle
- Hypothesis oluştur
- SIEM kuralı yaz
- Test: Atomic Red Team ile simüle et
- Tune: false positive azalt

#### 12.3.3 Sigma Kuralları
- Sigma formatı: title, description, logsource, detection, condition, falsepositives, level
- Sigma repository (github.com/SigmaHQ)
- sigma-cli: SIEM'e dönüştürme (Splunk, Elastic, Chronicle)
- Custom Sigma kural yazımı
- Sigma detection coverage analizi

#### 12.3.4 YARA Kuralları
- YARA syntax: rule, meta, strings, condition
- String türleri: text, hex, regex
- Wildcards, jumps, alternation
- Modifiers: ascii, wide, nocase, fullword
- Conditions: all of them, any of them, for loops, pe., math., cuckoo.
- YARA-Python entegrasyonu
- YARA kural geliştirme: malware sample'dan

#### 12.3.5 Sysmon Detectionları
- Sysmon event ID'leri:
  - 1: Process Create
  - 3: Network Connection
  - 7: Image Loaded (DLL)
  - 8: CreateRemoteThread
  - 10: Process Access (LSASS dump detection)
  - 11: File Create
  - 13: Registry Value Set
  - 15: File Create Stream Hash (ADS)
  - 22: DNS Query
  - 25: Process Tampering
- SwiftOnSecurity Sysmon config
- Florian Roth Sysmon config
- Sysmon + SIEM entegrasyonu

#### 12.3.6 Kritik Detection'lar
- **Pass-the-Hash:** Event ID 4624 (Type 3, no Kerberos, NtLmSsp)
- **Kerberoasting:** Event ID 4769 (RC4, service accounts)
- **DCSync:** Event ID 4662 (replication rights, DS-Replication-Get-Changes)
- **Golden Ticket:** Event ID 4769 (anomalous ticket lifetime)
- **LSASS Access:** Sysmon 10, lsass.exe access
- **PowerShell Download Cradle:** Event ID 4104 (Script Block Logging)
- **Lateral Movement:** EventID 4624 Type 3, remote service creation
- **Scheduled Task Creation:** Event ID 4698
- **New Service:** Event ID 7045

#### 12.3.7 SOAR (Security Orchestration, Automation, Response)
- Playbook konsepti: trigger → action → decision → response
- SOAR platformları: Splunk SOAR, Palo Alto XSOAR, TheHive + Cortex
- Use cases: automated IOC enrichment, user isolation, ticket creation
- API entegrasyonları
- Human-in-the-loop kararlar

---

## MODULE 12.4 — Threat Hunting

### Why It Matters
Proaktif threat hunting, henüz tespit edilmemiş tehditleri avlamak için insan analistlerin hipotez-odaklı araştırması yapmasıdır.

### Topics & Subtopics

#### 12.4.1 Threat Hunting Temelleri
- Reactive (alert-driven) vs Proactive (hypothesis-driven) farkı
- Hunting maturity modeli (HMM): Level 0 (no hunting) → Level 4 (fully automated)
- Intel-driven hunting: IOC ve TTP bazlı
- Situational awareness: kendi ağını anlama

#### 12.4.2 Hunting Metodolojisi
1. **Hypothesis oluşturma:**
   - CTI'dan TTP seçimi
   - "Saldırgan X tekniğini kullandıysa ne görürüm?"
   - MITRE ATT&CK teknik seçimi
2. **Data collection:** hangi loglar, ne kadar geçmiş
3. **Investigation:** anomali arama, pattern matching
4. **Response:** bulgu varsa IR başlat
5. **Documentation:** hunting raporu, yeni detection üretme

#### 12.4.3 Hunting Teknikleri
- **Stack counting:** en sık/en nadir olanı bul (least frequency of occurrence)
- **Baseline comparison:** normal davranıştan sapma
- **Long tail analysis:** rare events
- **Clustering:** benzer davranış grupları
- **Sequence analysis:** olay zincirleri
- **Network traffic analysis:** beacon detection, DNS anomalies
- **User behavior analysis:** logon time, location anomalies

#### 12.4.4 Hunting Konuları
- Beaconing detection (C2 trafik pattern'i)
- DNS tunneling (yüksek FQDN entropy, yüksek sorgu hacmi)
- Living-off-the-Land Binary kullanımı (certutil, bitsadmin, mshta)
- PowerShell encoded command kullanımı
- Process parent-child anomalileri (winword.exe → cmd.exe → powershell.exe)
- Service account anomalies (beklenmedik konumdan logon)
- Kerberoasting pattern (çok sayıda RC4 TGS)
- Lateral movement indicator (birden fazla host'ta aynı user)
- Exfiltration pattern (yüksek outbound DNS/HTTP)

#### 12.4.5 Hunting Araçları
- Velociraptor: agentless hunting, VQL (Velociraptor Query Language)
- OSQuery: SQL tabanlı endpoint query
- KAPE (Kroll Artifact Parser and Extractor): hızlı artifact toplama
- Zeek (Bro): ağ trafik analizi, log üretimi
- Arkime (Moloch): full packet capture ve indeksleme
- GrayLog
- Elastic hunting stack

---

# DOMAIN 13: DİJİTAL ADLİ BİLİŞİM (FORENSICS)

## MODULE 13.1 — Forensics Temelleri

### Why It Matters
Forensics, bir olayın sonrasında neyin olduğunu anlamak için delil toplama, koruma ve analiz sürecidir. IR, malware analizi ve yasal süreçler için zorunludur.

### Prerequisites
- OS temelleri (Windows + Linux), Filesystem bilgisi, Networking

### Topics & Subtopics

#### 13.1.1 Forensics İlkeleri
- Locard's Exchange Principle: her temas iz bırakır
- Chain of custody (delil zinciri)
- Order of volatility: en uçucu → en az uçucu
  1. CPU registers, cache
  2. RAM
  3. Network state, ARP cache
  4. Running processes
  5. Disk
  6. Backup, optical media
- Forensically sound acquisition: write blocker kullanımı
- Hash validation: MD5 / SHA256 imaj doğrulama
- Evidence preservation vs. investigation ortam ayrımı

#### 13.1.2 Disk Forensics
- **Disk imaj alma:**
  - dd, dcfldd, ewfacquire (E01 format)
  - FTK Imager (Windows)
  - Guymager
  - Autopsy, Sleuth Kit
- **Filesystem analizi:**
  - NTFS: MFT, $LogFile, $UsnJrnl, $Bitmap, $INDEX_ALLOCATION
  - Alternate Data Streams (ADS): `dir /r`, `Get-Item -Stream`
  - Deleted file recovery: inode re-allocation
  - Slack space analysis
  - Timeline creation: mactime, log2timeline
- **Windows artifact'ları:**
  - Registry hives: SYSTEM, SOFTWARE, SAM, SECURITY, NTUSER.DAT, UsrClass.dat
  - Shellbags: klasör erişim geçmişi
  - LNK files: son erişilen dosyalar
  - JumpLists: uygulama başlatma geçmişi
  - Prefetch files: .pf dosyaları, program çalıştırma geçmişi
  - Amcache.hve: kurulu uygulamalar ve executables
  - SRUM (System Resource Usage Monitor): ağ ve uygulama kullanımı
  - Browser artifacts: history, cookies, downloads, cache
  - Windows Event Logs (evtx)
  - Recycle Bin: $I ve $R dosyaları
  - USN Journal: dosya aktivite logu
  - Thumbcache
  - Volume Shadow Copies (VSS)

#### 13.1.3 Memory Forensics
- **Memory dump alma:**
  - WinPmem (Windows)
  - LiME - Linux Memory Extractor
  - FTK Imager (live RAM)
  - DumpIt
  - VMware vmem dosyası
- **Volatility 3:**
  - `windows.pslist`: çalışan process'ler
  - `windows.pstree`: parent-child ağacı
  - `windows.cmdline`: process command line
  - `windows.netscan`: ağ bağlantıları
  - `windows.malfind`: inject edilmiş kod arama (PAGE_EXECUTE_READWRITE)
  - `windows.dlllist`: yüklü DLL'ler
  - `windows.handles`: açık handle'lar
  - `windows.registry.hivelist`: yüklü hive'lar
  - `windows.registry.printkey`: registry okuma
  - `windows.dumpfiles`: process memory dump
  - `windows.strings`: belirli process'teki stringler
  - `linux.bash`: bash geçmişi
  - `linux.proc.Maps`: memory mapped dosyalar
- **Analiz teknikleri:**
  - Orphan process tespiti (PPID anomalisi)
  - Hollow process tespiti (disk vs memory farklılığı)
  - Inject edilmiş shellcode tespiti
  - Network bağlantı-process eşleşmesi
  - Açık handle analizi

#### 13.1.4 Network Forensics
- PCAP analizi: Wireshark, tshark, NetworkMiner
- NetFlow analizi: nfdump, nfsen, flow-tools
- DNS log analizi
- Web proxy log analizi
- Email header analizi
- Network timeline oluşturma
- Zeek log analizi: conn.log, http.log, dns.log, files.log
- Signature-based detection: Suricata rule match'leri

#### 13.1.5 Timeline Analizi
- Super timeline oluşturma:
  - Plaso (log2timeline): tüm artifact'lardan timeline
  - Timesketch: zaman bazlı görselleştirme
- Timestamp türleri: Created ($STDINFO), Modified, Accessed, $MFT Entry Modified
- Timestomping tespiti: $STDINFO vs $FILENAME farklılıkları
- Event log timeline ile disk timeline birleştirme

### Recommended Tools
- Autopsy + Sleuth Kit
- Volatility 3
- Plaso / log2timeline + Timesketch
- KAPE (Kroll Artifact Parser and Extractor)
- Eric Zimmerman Tools: LECmd, JLECmd, PECmd, RECmd, AmcacheParser, AppCompatCacheParser, WxTCmd
- Velociraptor
- Wireshark, NetworkMiner
- FTK Imager
- RegRipper

### Recommended Books
- *The Art of Memory Forensics* — Ligh, Case, Levy, Walters
- *Digital Forensics with Open Source Tools* — Altheide, Carvey
- *File System Forensic Analysis* — Brian Carrier

---

# DOMAIN 14: INCIDENT RESPONSE

## MODULE 14.1 — IR Temelleri ve Lifecycle

### Why It Matters
Incident Response, bir güvenlik olayının zararını minimize etmek ve normal operasyona dönmek için sistematik süreçtir.

### Topics & Subtopics

#### 14.1.1 IR Yaşam Döngüsü (NIST SP 800-61)
1. **Preparation:** IR planı, playbook, araçlar, eğitim, iletişim planı
2. **Detection & Analysis:** alert triage, log analizi, scope belirleme
3. **Containment:** kısa vadeli (sistemleri izole et), uzun vadeli (credential reset)
4. **Eradication:** malware temizleme, backdoor kaldırma, vulnerability kapatma
5. **Recovery:** sistem restore, monitoring artırma, validation
6. **Post-Incident Activity:** lessons learned, report, process iyileştirme

#### 14.1.2 IR Türleri
- Malware Incident
- Data Breach
- Ransomware Attack
- Business Email Compromise (BEC)
- Insider Threat
- DDoS
- APT (Advanced Persistent Threat)
- Supply Chain Compromise

#### 14.1.3 Containment Stratejileri
- Network isolation: VLAN, firewall rule
- Host isolation: EDR ile host isolate etme
- Account disable/password reset
- Evidence preservation ÖNCE containment
- Active exploitation sırasında disconnection kararı
- Sinkholing: C2 domain'i sinkhole'a yönlendir

#### 14.1.4 Ransomware IR
- İzole et: ağdan çıkar, share'leri kes
- Scope belirle: hangi sistemler etkilendi
- Ransom note analizi: ransomware ailesi tanımla
- ID Ransomware, No More Ransom!
- Şifreleme mekanizması analizi
- Backup'tan restore değerlendirme
- Decryptor araştırma
- Law enforcement bildirimi
- Forensic investigation: initial access nasıl?

#### 14.1.5 IR Playbook Geliştirme
- Tetikleyici koşul
- Triage adımları
- Containment prosedürü
- Investigation adımları
- Eradication ve recovery adımları
- Communication: internal, management, legal, regulators, customers
- Notification timeline (GDPR: 72 saat)
- Decision trees

#### 14.1.6 IR Araçları
- EDR platformları: CrowdStrike Falcon, SentinelOne, Carbon Black, Microsoft Defender for Endpoint
- DFIR: Velociraptor, GRR Rapid Response
- TheHive: case management
- MISP: IOC paylaşımı
- Cortex: automated enrichment
- Cutter / SIG: automation

#### 14.1.7 IR Raporlama
- Executive summary
- Timeline of events
- Root cause analysis
- Impact assessment
- Indicators of Compromise (IOC) listesi
- Lessons learned
- Remediation recommendations
- Regulatory notification taslağı

### Recommended Tools
- Velociraptor, KAPE
- Volatility 3, Rekall
- TheHive + MISP + Cortex
- CrowdStrike Falcon, Carbon Black
- Redline (FireEye/Mandiant)
- GRR Rapid Response

### Recommended Books
- *The Practice of Network Security Monitoring* — Richard Bejtlich
- *Incident Response & Computer Forensics* — Luttgens, Pepe, Mandia
- *Applied Incident Response* — Steve Anson

### Recommended Courses
- SANS FOR508: Advanced Incident Response, Threat Hunting
- SANS FOR610: Reverse-Engineering Malware
- HTB Academy: SOC Analyst Path
- TryHackMe: SOC Level 1 Path

### Practical Projects
1. Velociraptor kur ve endpoint artifact toplama hunt yaz
2. Plaso + Timesketch ile disk timeline analizi yap
3. Volatility ile bir malware memory dump analiz et
4. TheHive + MISP + Cortex entegrasyonu kur
5. KAPE ile Windows artifact toplama ve analiz et
6. Benimle Sigma kuralı yaz ve Splunk'ta test et
7. Simüle edilmiş ransomware olay yerine IR yap (Boss of the SOC, CyberDefenders)

---

*→ Devam: [06_INTELLIGENCE.md](./06_INTELLIGENCE.md)*
