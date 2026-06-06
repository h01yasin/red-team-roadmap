# BÖLÜM 8: CLOUD GÜVENLİĞİ & GÜVENLİK MİMARİSİ
## AWS · Azure · GCP · IAM · Containers · Kubernetes · Zero Trust · Enterprise Architecture

---

# DOMAIN 18: CLOUD GÜVENLİĞİ

## MODULE 18.1 — Cloud Güvenlik Temelleri

### Why It Matters
Kurumların büyük çoğunluğu buluta geçmiştir. Cloud misconfiguration, günümüzün en yaygın breach nedenlerinden biridir. Cloud security; offensive ve defensive perspektiften zorunludur.

### Prerequisites
- Networking, Linux, Web teknolojileri, IAM kavramları, Sanallaştırma

### Topics & Subtopics

#### 18.1.1 Cloud Servis Modelleri
- **IaaS (Infrastructure as a Service):** AWS EC2, Azure VM, GCP Compute Engine
- **PaaS (Platform as a Service):** AWS Elastic Beanstalk, Azure App Service, GCP App Engine
- **SaaS (Software as a Service):** Microsoft 365, Salesforce, GitHub
- **FaaS / Serverless:** AWS Lambda, Azure Functions, GCP Cloud Functions
- **CaaS (Container as a Service):** ECS, AKS, GKE
- **Shared Responsibility Model:**
  - IaaS: provider → facility, network, hypervisor; customer → OS, data, config
  - PaaS: provider → runtime, middleware, OS; customer → applications, data
  - SaaS: provider → everything except data and user management

#### 18.1.2 Cloud Deployment Modelleri
- Public Cloud, Private Cloud, Hybrid Cloud, Multi-Cloud
- Multi-cloud güvenlik zorlukları
- On-premises to cloud migration güvenlik hususları

#### 18.1.3 Cloud Güvenlik Tehditleri
- Cloud Top Threats (CSA):
  1. Insufficient Identity, Credential, Access, and Key Management
  2. Insecure Interfaces and APIs
  3. Misconfiguration and Inadequate Change Control
  4. Lack of Cloud Security Architecture
  5. Insecure Software Development
  6. Unsecured Third-Party Resources
  7. System Vulnerabilities
  8. Accidental Cloud Data Disclosure
  9. Misconfiguration and Exploitation of Serverless/Container Workloads
  10. Organized Crime / Hackers / APT
- S3 bucket misconfigurations (public erişim)
- IAM privilege escalation
- Metadata service abuse (SSRF → IMDS)
- Exposed secrets in code repositories
- Lateral movement: role chaining, cross-account access

---

## MODULE 18.2 — AWS Güvenliği

### Topics & Subtopics

#### 18.2.1 AWS IAM (Identity and Access Management)
- IAM Users, Groups, Roles, Policies
- Policy türleri: Identity-based, Resource-based, Permission boundaries, SCP (Service Control Policies)
- Policy yapısı: Effect, Action, Resource, Condition
- Least Privilege prensibi
- IAM Access Analyzer
- IAM credential report
- MFA for IAM users
- IAM güvenlik açıkları:
  - Overprivileged users/roles
  - PassRole privilege escalation: iam:PassRole + sts:AssumeRole
  - IAM privilege escalation paths (Rhino Security Labs research)
  - Confused deputy problem

#### 18.2.2 AWS Temel Servisler (Güvenlik Perspektifi)
- **EC2:** Instance metadata service (IMDS v1 SSRF açığı vs IMDSv2)
  - Instance profiles ve attached roles
  - Security Groups (stateful firewall) vs Network ACLs (stateless)
  - Key pairs, SSH güvenliği
  - EBS encryption
  - AMI security scanning
- **S3:** bucket policy, ACL, Block Public Access
  - Server-side encryption: SSE-S3, SSE-KMS, SSE-C
  - Bucket logging, versioning
  - S3 pre-signed URLs
  - Data exfil via S3
- **VPC:** subnets (public/private), route tables, IGW, NAT Gateway
  - VPC Flow Logs
  - Security Groups, NACL
  - VPC peering, Transit Gateway
  - PrivateLink
- **RDS:** encryption at rest, encryption in transit, IAM authentication
- **Lambda:** execution role, environment variable secrets, VPC integration
- **EKS/ECS:** cluster security, pod security

#### 18.2.3 AWS Güvenlik Servisleri
- **CloudTrail:** API call logging — ZORUNLU
- **CloudWatch:** metrics, logs, alarms
- **GuardDuty:** threat detection (ML-based)
- **Security Hub:** aggregated findings, compliance
- **AWS Config:** configuration compliance, drift detection
- **IAM Access Analyzer:** external access findings
- **AWS Macie:** S3'te sensitive data tespiti
- **AWS WAF:** web application firewall
- **AWS Shield:** DDoS protection (Standard/Advanced)
- **Inspector:** vulnerability scanning (EC2, Lambda, ECR)
- **KMS (Key Management Service):** CMK yönetimi
- **Secrets Manager vs Parameter Store:** credential yönetimi
- **AWS SSO / IAM Identity Center:** federated access

#### 18.2.4 AWS Saldırı Perspektifi (Pentest)
- SSRF → IMDS → EC2 instance role credentials
- S3 public bucket discovery: awsbucketdump, bucket finder
- IAM enumeration: pacu, enumerate-iam
- Privilege escalation paths: Rhino Security Labs 21 IAM PE methods
- Data exfiltration: S3, RDS snapshot copy, Lambda env vars
- Persistence: backdoor Lambda, new IAM user, role modification
- CloudTrail evasion: log disabling, specific region only

#### 18.2.5 AWS Pentest Araçları
- **Pacu:** AWS exploitation framework
- **ScoutSuite:** cloud config auditing
- **Prowler:** CIS benchmark, compliance
- **CloudSploit:** misconfiguration scanner
- **AWSGoat, CloudGoat:** vulnerable AWS lab
- **enumerate-iam:** IAM permission enum without API errors
- **WeirdAAL:** offensive AWS automation

---

## MODULE 18.3 — Azure Güvenliği

### Topics & Subtopics

#### 18.3.1 Azure Identity (Entra ID / Azure AD)
- Azure AD tenants, subscriptions, management groups
- Users, Groups, Service Principals, Managed Identities
- RBAC (Role-Based Access Control): Owner, Contributor, Reader + custom roles
- Azure AD roles vs Azure RBAC farkı
- Conditional Access Policies
- PIM (Privileged Identity Management): just-in-time access
- Azure AD Connect: hybrid identity, hash sync, pass-through auth
- Azure AD güvenlik açıkları:
  - Consent grant phishing: OAuth app izni
  - Service Principal misconfiguration
  - Managed Identity abuse

#### 18.3.2 Azure Güvenlik Servisleri
- **Microsoft Defender for Cloud (MDfC):** cloud security posture, workload protection
- **Microsoft Sentinel:** SIEM + SOAR (detay SIEM bölümünde)
- **Azure Policy:** compliance enforcement
- **Azure Key Vault:** secret, key, certificate management
- **Network Security Groups (NSG):** stateful layer 4 filtering
- **Azure Firewall:** L7 FQDN filtering
- **Azure DDoS Protection**
- **Microsoft Defender for Endpoint (MDE):** EDR
- **Microsoft Defender for Identity (MDI):** AD threat detection
- **Azure Monitor / Log Analytics Workspace**

#### 18.3.3 Azure Saldırı Perspektifi
- AADInternals: Azure AD offensive toolkit
- PowerZure: Azure offensive automation
- MicroBurst: Azure enumeration ve exploitation
- StormSpotter: BloodHound for Azure
- ROADtools: Azure AD graph enum
- Azure Abuse: token replay, device code phishing, app consent abuse
- Primary Refresh Token (PRT) theft
- Pass-the-PRT attack

---

## MODULE 18.4 — GCP Güvenliği

### Topics & Subtopics
- GCP IAM: Service Accounts, roles (primitive, predefined, custom)
- Workload Identity Federation
- GCP güvenlik servisleri: Security Command Center, Cloud Armor, Cloud KMS, VPC Service Controls
- GKE security: node hardening, binary authorization, workload identity
- GCS bucket misconfig
- GCP saldırı araçları: GCP Bucket Brute, GCP IAM Privilege Escalation

---

## MODULE 18.5 — Container ve Kubernetes Güvenliği

### Topics & Subtopics

#### 18.5.1 Docker Güvenliği
- Container isolation mekanizması: namespaces, cgroups, seccomp, AppArmor
- Docker güvenlik açıkları:
  - Privileged container (--privileged): host'a tam erişim
  - Docker socket mount: host'a root erişim
  - Root çalışan container
  - Sensitive mount: `/etc`, `/root` mount
  - Image güvenliği: vulnerable base images, secrets in layers
- Docker best practices: non-root user, read-only filesystem, limited capabilities, resource limits
- Image scanning: Trivy, Snyk, Anchore, Docker Scout
- Docker Bench for Security: CIS benchmark

#### 18.5.2 Kubernetes Güvenliği
- K8s mimarisi: Master node (API Server, etcd, Scheduler, Controller Manager) + Worker nodes (kubelet, kube-proxy, container runtime)
- K8s RBAC: ClusterRole, Role, ClusterRoleBinding, RoleBinding, ServiceAccount
- Pod Security Standards (PSS): Privileged, Baseline, Restricted
- Network Policies: pod-to-pod communication restriction
- Secrets management: K8s Secrets (base64 ≠ encryption), Vault entegrasyonu, Sealed Secrets
- etcd encryption at rest
- API Server hardening: anonymous auth disable, RBAC enforce, audit logging
- Admission controllers: OPA/Gatekeeper, Kyverno
- Container runtime security: gVisor, Kata Containers (sandboxed runtime)
- K8s güvenlik açıkları:
  - Exposed API server (6443/8080)
  - Privileged pod → container escape → host
  - ServiceAccount token abuse
  - etcd unencrypted / exposed
  - SSRF via Kubernetes metadata
  - Kubelet unauth API (10250)
- K8s pentest araçları: kube-hunter, kube-bench, KubeAudit, Peirates, kubeletctl
- Falco: runtime security monitoring (eBPF)

---

# DOMAIN 19: GÜVENLİK MİMARİSİ

## MODULE 19.1 — Kurumsal Güvenlik Tasarımı

### Why It Matters
Güvenlik mimarisi, teknik kontrollerin iş hedefleri ve risk toleransıyla uyumlu tasarlanmasıdır. CISO'dan mühendise kadar herkesin anlaması gereken stratejik alan.

### Prerequisites
- Networking, OS, Web güvenliği, Cloud, GRC temelleri

### Topics & Subtopics

#### 19.1.1 Güvenlik Mimarisi Çerçeveleri
- SABSA (Sherwood Applied Business Security Architecture): business-driven, katmanlı
- TOGAF: enterprise architecture framework, güvenlik entegrasyonu
- NIST CSF: Identify, Protect, Detect, Respond, Recover
- OSA (Open Security Architecture): pattern library
- DoDAF: defense architecture framework

#### 19.1.2 Defense in Depth
- Perimeter security: firewall, IPS, WAF
- Network segmentation: VLAN, micro-segmentation
- Endpoint protection: EDR, AV, host firewall
- Application security: code review, SAST/DAST, WAF
- Data security: encryption, DLP, rights management
- Identity security: MFA, PAM, IAM
- Monitoring: SIEM, SOC, threat hunting
- Backup ve recovery
- Security awareness training
- Hiçbir tek kontrol yeterli değildir

#### 19.1.3 Network Security Architecture
- Network segmentation: zonelara ayırma
  - Internet zone (DMZ)
  - Corporate network
  - Data center zone
  - Management zone
  - IoT zone
- East-West trafik kontrolü (lateral movement engelleme)
- North-South trafik kontrolü (perimeter)
- Micro-segmentation: yazılım tanımlı, uygulama bazlı
- SD-WAN security
- Out-of-band management network

#### 19.1.4 Zero Trust Architecture
- "Never trust, always verify" prensibi
- ZT ilkeleri:
  1. Tüm kaynakların güvenliğini doğrula
  2. Least privilege erişim
  3. İhlal varsay
- ZT bileşenleri:
  - Identity verification: MFA, device compliance, behavioral analytics
  - Device health: device management, EDR, compliance check
  - Network: micro-segmentation, encrypted traffic, no implicit trust
  - Application: per-session authorization
  - Data: classification, DLP
- ZT uygulama çerçeveleri: NIST SP 800-207, CISA ZT Maturity Model
- ZTNA (Zero Trust Network Access): VPN replacement
- SDP (Software Defined Perimeter)
- Microsoft ZT: Entra ID Conditional Access + MDE + MCAS
- Google BeyondCorp

#### 19.1.5 Security Architecture Patterns
- Hub-and-Spoke network
- DMZ mimarisi
- Jump server / Bastion host
- PAW (Privileged Access Workstation)
- Tiered administration modeli (Microsoft AD tiers)
- Data classification ve segmentation
- Secure software supply chain
- SASE (Secure Access Service Edge): ZTA + SD-WAN + SSE (Secure Service Edge)

#### 19.1.6 Güvenlik Değerlendirme
- Architecture review: threat modeling entegrasyonu
- Security design review checklist
- Security requirements definition
- Security by design vs bolt-on security
- Privacy by design (GDPR uyum)

---

## MODULE 19.2 — Güvenlik Araçları ve Platformlar

### Topics & Subtopics

#### 19.2.1 Endpoint Detection and Response (EDR)
- EDR bileşenleri: agent (kernel driver + user-mode), cloud backend, console
- EDR kapasiteleri: process telemetry, file events, registry events, network events
- EDR ile detection: behavioral detection, ML, IOC matching
- Response aksiyonları: host isolate, process kill, file quarantine
- Popüler EDRler: CrowdStrike Falcon, SentinelOne, Carbon Black, Microsoft Defender for Endpoint, Palo Alto Cortex XDR
- EDR bypass (kavramsal): kernel driver abuse, direct syscall, DLL unhooking

#### 19.2.2 DLP (Data Loss Prevention)
- Endpoint DLP: USB, print, clipboard, upload
- Network DLP: egress monitoring
- Cloud DLP (CASB)
- Data classification entegrasyonu
- DLP rule yapısı: content inspection, context, action
- Popüler DLP: Forcepoint, Symantec DLP, Microsoft Purview

#### 19.2.3 PAM (Privileged Access Management)
- What is privileged access: admin accounts, service accounts, shared accounts
- PAM capabilities: vault, rotation, session recording, JIT access
- Popüler PAM: CyberArk, BeyondTrust, Delinea
- PAM güvenlik açıkları: vault bypass, session hijacking

#### 19.2.4 Email Security
- SPF (Sender Policy Framework)
- DKIM (DomainKeys Identified Mail)
- DMARC (Domain-based Message Authentication, Reporting & Conformance)
- Email gateway: spam filter, malware scan, sandboxing
- Anti-phishing: banner, URL rewriting, safe attachments
- BIMI (Brand Indicators for Message Identification)
- Email header analizi: IR perspektifi

#### 19.2.5 Threat Intelligence Platform (TIP)
- MISP: open source
- OpenCTI: knowledge graph tabanlı
- ThreatConnect
- Anomali ThreatStream
- Recorded Future (commercial)
- TIP → SIEM → SOAR entegrasyon akışı

### Recommended Books
- *Cloud Security Alliance publications* (ücretsiz)
- *Security Engineering* — Ross Anderson
- *Designing Secure Software* — Loren Kohnfelder
- *Zero Trust Networks* — Gilman, Barth
- *Hacking the Cloud* (hackingthe.cloud)

### Recommended Courses
- AWS Security Specialty Certification
- Google Professional Cloud Security Engineer
- SANS SEC540: Cloud Security and DevSecOps
- Cloud Security Alliance: CCSK
- HTB Academy: Cloud Penetration Testing

### Practical Projects
1. AWS free tier'da vulnerable CloudGoat lab kur ve pentest et
2. Kubernetes cluster kur (minikube/kind) ve Falco + kube-bench uygula
3. AWS CloudTrail loglarını Splunk/Elastic'e gönder ve alert yaz
4. Terraform ile "secure by default" AWS altyapısı yaz (IaC)
5. ZTA prensiplerine göre küçük bir şirket için güvenlik mimarisi tasarla
6. ScoutSuite ile AWS/Azure/GCP config audit yap
7. Docker multi-stage build ile minimal, güvenli container image oluştur

---

*→ Devam: [09_RESEARCH_CAREER.md](./09_RESEARCH_CAREER.md)*
