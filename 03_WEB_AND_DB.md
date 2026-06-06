# BÖLÜM 3: WEB TEKNOLOJİLERİ & GÜVENLİK TEMELLERİ
## Web · HTTP · Auth · Cryptography · Risk · Governance

---

# DOMAIN 6: WEB TEKNOLOJİLERİ

## MODULE 6.1 — Web Mimarisi ve HTTP

### Why It Matters
Web uygulaması güvenliği, modern kurumların en büyük saldırı yüzeyidir. HTTP'yi derinlemesine anlamak tüm web güvenlik testlerinin önkoşuludur.

### Prerequisites
- Networking (OSI, TCP/IP, DNS), Linux temelleri

### Topics & Subtopics

#### 6.1.1 Web Mimarisi
- Client-Server modeli
- Frontend: HTML, CSS, JavaScript (render tarafı)
- Backend: sunucu tarafı dil/framework (Python/Django, Node.js/Express, PHP, Java/Spring, Go)
- Database tier
- Three-tier ve N-tier mimariler
- Microservices mimarisi
- CDN (Content Delivery Network)
- Reverse proxy (Nginx, Apache, Caddy)
- Load balancer (güvenlik açısı: bypassing)
- Web Application Firewall (WAF)

#### 6.1.2 HTTP Protokolü Detaylı
- HTTP/1.0 vs HTTP/1.1 (persistent connections, chunked transfer)
- HTTP/2: binary protocol, multiplexing, header compression (HPACK), server push
- HTTP/3: QUIC tabanlı, UDP üzerinde TLS 1.3
- Request yapısı: method, URI, HTTP version, headers, body
- Response yapısı: status line, headers, body
- URL anatomy: scheme, authority, path, query string, fragment
- URL encoding: percent-encoding, `+` for spaces
- HTTP Methods:
  - GET: body yok, idempotent, safe
  - POST: body var, non-idempotent
  - PUT: tam kaynak güncelleme
  - PATCH: kısmi güncelleme
  - DELETE: kaynak silme
  - HEAD: header only
  - OPTIONS: CORS preflight
  - TRACE: debugging (güvenlik açısı: XST)
  - CONNECT: proxy tunneling

#### 6.1.3 HTTP Headers (Detaylı)
- **Request Headers:**
  - `Host`: virtual hosting, host header injection
  - `User-Agent`: fingerprinting, spoofing
  - `Accept`, `Accept-Language`, `Accept-Encoding`
  - `Cookie`: session management
  - `Authorization`: Basic, Bearer, Digest, NTLM
  - `Referer`: information leakage
  - `Origin`: CORS
  - `Content-Type`, `Content-Length`
  - `X-Forwarded-For`, `X-Real-IP`: spoofing for IP bypass
  - `X-Requested-With`: CSRF protection bypass

- **Response Headers:**
  - `Set-Cookie`: HttpOnly, Secure, SameSite, Path, Domain, Expires
  - `Content-Security-Policy` (CSP): directive'ler ve bypass
  - `X-Frame-Options`: clickjacking protection
  - `X-Content-Type-Options: nosniff`
  - `Strict-Transport-Security` (HSTS): preload
  - `Access-Control-Allow-Origin`: CORS
  - `Server`, `X-Powered-By`: bilgi sızıntısı
  - `Cache-Control`, `Pragma`
  - `Location`: redirect hijacking

#### 6.1.4 HTTP Status Codes (Güvenlik Perspektifi)
- 200 OK, 201 Created, 204 No Content
- 301 Moved Permanently, 302 Found, 304 Not Modified
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed
- 429 Too Many Requests (rate limiting)
- 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable
- Güvenlik açısı: 403 vs 404 (path enumeration), 500 (info leakage)

#### 6.1.5 HTTPS ve TLS
- Symmetric vs Asymmetric encryption özeti
- TLS 1.2 Handshake: ClientHello → ServerHello → Certificate → ServerHelloDone → ClientKeyExchange → ChangeCipherSpec → Finished
- TLS 1.3 Handshake: daha hızlı, 0-RTT, Perfect Forward Secrecy zorunlu
- Cipher suites: key exchange + authentication + bulk encryption + MAC
- Certificate chain: Root CA → Intermediate CA → Leaf Certificate
- Certificate validation: domain validation, organization validation, extended validation
- SNI (Server Name Indication): multiple SSL certs on one IP
- OCSP ve CRL (certificate revocation)
- SSL/TLS güvenlik açıkları: SSLv2, SSLv3, POODLE, BEAST, CRIME, HEARTBLEED, DROWN
- TLS downgrade attacks
- Certificate pinning
- Let's Encrypt ve ACME protocol

---

## MODULE 6.2 — Kimlik Doğrulama ve Oturum Yönetimi

### Why It Matters
Authentication ve session yönetimi hataları OWASP Top 10'un en kritik kategorilerinden biridir. Broken Auth, Account Takeover ve session attacks için temel anlayış gereklidir.

### Topics & Subtopics

#### 6.2.1 Kimlik Doğrulama Mekanizmaları
- **Password-based auth:**
  - Password hashing: bcrypt, Argon2, scrypt, PBKDF2 — neden MD5/SHA1 yetmez
  - Salt ve pepper
  - Credential stuffing
  - Password spraying
  - Brute force ve rate limiting

- **Multi-Factor Authentication (MFA):**
  - TOTP (Time-based One-Time Password): RFC 6238, Google Authenticator
  - HOTP
  - SMS OTP (güvenlik açıkları: SIM swapping)
  - Push notification (Duo, Authy)
  - Hardware tokens: FIDO2, YubiKey
  - Backup codes
  - MFA bypass teknikleri: MFA fatigue, evilginx2 (AiTM)

- **Certificate-based auth:**
  - mTLS (mutual TLS)
  - Client certificate validation
  - Smart cards ve PIV

- **SSO (Single Sign-On):**
  - SAML 2.0: IdP, SP, assertions, XML signature
  - SAML güvenlik açıkları: XML signature wrapping
  - OAuth 2.0: authorization grant types
  - OIDC (OpenID Connect)
  - Kerberos SSO (Windows domain)

#### 6.2.2 Oturum Yönetimi
- Session tokens: güvenli oluşturma (entropy, length)
- Session fixation saldırısı
- Session hijacking
- Cookie güvenlik özellikleri: Secure, HttpOnly, SameSite (Strict/Lax/None)
- JWT (JSON Web Token):
  - Header (alg, typ) + Payload (claims) + Signature
  - Signing algorithms: HS256 (shared secret), RS256 (RSA), ES256 (ECDSA)
  - JWT güvenlik açıkları: `alg: none`, algorithm confusion (RS256 → HS256), weak secret
  - JWT payload tampering
  - JWT claim abuse: sub, exp, aud

#### 6.2.3 OAuth 2.0 Detaylı
- Roles: Resource Owner, Client, Authorization Server, Resource Server
- Grant types:
  - Authorization Code (+ PKCE)
  - Client Credentials
  - Implicit (deprecated)
  - Device Authorization
- Tokens: Access Token, Refresh Token, ID Token (OIDC)
- OAuth güvenlik açıkları:
  - state parameter CSRF
  - redirect_uri validation bypass
  - token leakage via Referer
  - open redirect chained with OAuth

---

## MODULE 6.3 — Modern Web Mimarisi

### Topics & Subtopics

#### 6.3.1 Frontend Teknolojileri
- Single Page Applications (SPA): React, Vue, Angular
- Client-side routing
- JavaScript frameworks ve bundle (webpack, vite)
- Web Components
- Service Workers ve Progressive Web Apps (PWA)
- WebSockets: full-duplex, upgrade handshake
- Server-Sent Events (SSE)
- WebRTC: peer-to-peer, STUN/TURN/ICE

#### 6.3.2 Backend ve API Mimarisi
- RESTful API principles
- GraphQL: schema, queries, mutations, subscriptions
- gRPC: Protocol Buffers, HTTP/2
- API versioning
- Microservices: servis keşfi, API gateway
- Message queues: RabbitMQ, Apache Kafka (güvenlik perspektifi)
- Serverless: AWS Lambda, Azure Functions

#### 6.3.3 Web Sunucu Güvenliği
- Nginx güvenli konfigürasyonu
- Apache güvenli konfigürasyonu
- Server-side includes (SSI) — eski açık
- Directory listing devre dışı bırakma
- Error page information leakage
- HTTP method kısıtlama
- File upload güvenliği

#### 6.3.4 Browser Security Model
- Same-Origin Policy (SOP): protocol + host + port
- CORS: preflight, simple requests, credentialed requests
- Content Security Policy (CSP): default-src, script-src, img-src, connect-src, nonce, hash
- Subresource Integrity (SRI)
- iframe sandbox
- Mixed content
- Clickjacking ve X-Frame-Options / CSP frame-ancestors
- HSTS ve HSTS preloading

---

# DOMAIN 7: SİBER GÜVENLİK TEMELLERİ

## MODULE 7.1 — Temel Güvenlik Kavramları

### Why It Matters
Güvenlik kararlarını yönlendiren kavramsal çerçeveyi anlamadan teknik beceriler anlamsız kalır. Her güvenlik profesyoneli bu temelleri bilmelidir.

### Prerequisites
- Networking, OS temelleri

### Topics & Subtopics

#### 7.1.1 CIA Triad ve Genişletilmiş Modeller
- **Confidentiality**: gizlilik, şifreleme, erişim kontrolü
- **Integrity**: bütünlük, hashing, dijital imza
- **Availability**: erişilebilirlik, redundancy, DDoS protection
- **Authenticity**: gerçeklik, kimlik doğrulama
- **Non-repudiation**: inkâr edilemezlik, audit log, dijital imza
- Parkerian Hexad: + Possession/Control, Utility

#### 7.1.2 Risk Yönetimi
- Risk = Threat × Vulnerability × Impact
- Asset identification ve classification
- Threat identification
- Vulnerability assessment
- Risk assessment metodolojileri: NIST RMF, OCTAVE, FAIR
- Risk treatment: Accept, Mitigate, Transfer, Avoid
- Residual risk
- Risk appetite vs risk tolerance
- Qualitative vs quantitative risk analysis
- ALE (Annualized Loss Expectancy) = SLE × ARO

#### 7.1.3 Güvenlik Kontrolleri
- **Preventive**: firewall, ACL, encryption, MFA
- **Detective**: IDS, SIEM, audit log, monitoring
- **Corrective**: patch management, incident response, backup restore
- **Deterrent**: warning banners, security cameras, policies
- **Compensating**: when primary control is not feasible
- **Administrative**: policies, procedures, training, background checks
- **Technical**: software/hardware controls
- **Physical**: locks, badges, security guards, surveillance
- Control frameworks: NIST SP 800-53, CIS Controls, ISO 27001 Annex A

#### 7.1.4 Güvenlik Politikaları ve Prosedürler
- Information Security Policy
- Acceptable Use Policy (AUP)
- Password Policy
- Change Management Policy
- Incident Response Policy
- Data Classification Policy: Public, Internal, Confidential, Restricted
- Data Retention ve Destruction Policy
- Vendor Management / Third-party Risk

---

## MODULE 7.2 — Threat Modeling

### Why It Matters
Güvenlik mühendisleri, risk yöneticileri ve penetration tester'ların sistematik yaklaşımla tehditleri belirlemesi için kritik metodoloji.

### Topics & Subtopics

#### 7.2.1 Threat Modeling Metodolojileri
- **STRIDE** (Microsoft):
  - Spoofing (Identity)
  - Tampering (Data)
  - Repudiation (Actions)
  - Information Disclosure (Data)
  - Denial of Service
  - Elevation of Privilege
- **DREAD** (risk rating):
  - Damage, Reproducibility, Exploitability, Affected users, Discoverability
- **PASTA** (Process for Attack Simulation and Threat Analysis): 7 aşamalı
- **VAST** (Visual Agile Simple Threat): ölçek için
- **LINDDUN**: privacy-focused threat modeling
- **Attack Trees**: root goal → sub-goals → leaf nodes

#### 7.2.2 Threat Modeling Süreci
- Scope tanımlama
- Sistem modelleme: DFD (Data Flow Diagram)
- Trust boundaries belirleme
- Asset ve entry point tanımlama
- Tehdit listeleme (STRIDE)
- Risk önceliklendirme
- Mitigasyonlar
- Doğrulama ve güncelleme

#### 7.2.3 Attack Surface Management
- External attack surface: internet-facing assets, domains, IP ranges, cloud resources
- Internal attack surface: network segments, endpoints, applications
- Attack surface reduction strategies
- Asset inventory management
- Continuous attack surface monitoring araçları: Shodan, Censys, SecurityTrails

---

## MODULE 7.3 — Yönetim, Risk ve Uyumluluk (GRC)

### Topics & Subtopics

#### 7.3.1 Güvenlik Çerçeveleri
- **NIST Cybersecurity Framework (CSF)**: Identify, Protect, Detect, Respond, Recover
- **NIST SP 800-53**: federal kontrol kataloğu
- **NIST SP 800-61**: incident response
- **NIST SP 800-37**: Risk Management Framework
- **ISO 27001/27002**: ISMS, kontrol hedefleri
- **CIS Controls v8**: 18 kritik kontrol, IG1/IG2/IG3
- **COBIT**: IT governance framework
- **ITIL**: IT service management
- **SOC 2 Type I/II**: service organization controls
- **MITRE ATT&CK** (detay CTI bölümünde)
- **OWASP**: web güvenliği

#### 7.3.2 Düzenlemeler ve Uyumluluk
- **GDPR**: veri gizliliği, AB uyumluluğu
- **HIPAA**: sağlık veri güvenliği, ABD
- **PCI-DSS**: ödeme kartı veri güvenliği
- **SOX (Sarbanes-Oxley)**: finansal kayıt güvenliği
- **FISMA**: federal bilgi güvenliği, ABD
- **DORA**: dijital operasyonel dayanıklılık (AB, fintech)
- **NIS2**: ağ ve bilgi sistemleri direktifi (AB)
- **CCPA**: California Consumer Privacy Act
- Uyumluluk vs güvenlik farkı

#### 7.3.3 Güvenlik Denetimi
- Internal vs external audit
- Penetration testing vs vulnerability assessment
- Security audit rapor yapısı
- Evidence collection
- Gap analysis

---

# DOMAIN 8: KRİPTOGRAFİ

## MODULE 8.1 — Kriptografi Temelleri

### Why It Matters
Şifreleme, neredeyse tüm güvenlik mekanizmasının temelidir. TLS, VPN, kimlik doğrulama, dijital imzalar, ransomware analizi ve güvenli iletişim için kriptografi şarttır.

### Prerequisites
- Temel matematik (modüler aritmetik yeterli), programming temelleri

### Topics & Subtopics

#### 8.1.1 Kriptografi Tarihi ve Temelleri
- Klasik şifreler: Caesar, Vigenère, Enigma — kriptanaliz
- Shannon's theory: confusion vs diffusion, Kerckhoffs's principle
- One-time pad (teorik mükemmellik ve pratik sorunlar)
- Information-theoretic security vs computational security
- Algoritmik güvenlik varsayımları

#### 8.1.2 Hash Fonksiyonları
- Özellikler: pre-image resistance, second pre-image resistance, collision resistance
- MD5: 128-bit, kırılmış (collision saldırıları mümkün)
- SHA-1: 160-bit, kırılmış (2017 SHAttered)
- SHA-2 family: SHA-256, SHA-384, SHA-512
- SHA-3 / Keccak: farklı iç yapı (sponge construction)
- BLAKE2, BLAKE3
- HMAC (Hash-based Message Authentication Code)
- Password hashing: bcrypt, scrypt, Argon2id — neden gerekli
- Kriptografik hash kullanım alanları: integrity check, digital signatures, password storage, blockchain, fingerprinting

#### 8.1.3 Simetrik Şifreleme
- **Stream ciphers**: RC4 (kırılmış), ChaCha20, XSalsa20
- **Block ciphers**:
  - DES: 56-bit, kırılmış
  - 3DES: 168-bit, zayıflayan
  - AES: 128/192/256-bit, Rijndael
  - AES iç yapısı: SubBytes, ShiftRows, MixColumns, AddRoundKey
- **Modes of operation**:
  - ECB: her blok bağımsız, tehlikeli (penguin problem)
  - CBC: chaining, IV gerekli, padding oracle saldırısı
  - CTR: stream cipher modunda, paralel şifreleme
  - GCM: authenticated encryption, en çok önerilen
  - CCM: IoT
- Padding: PKCS#7 — padding oracle attack (POODLE, Vaudenay)
- Key management ve rotation

#### 8.1.4 Asimetrik Şifreleme
- **RSA**:
  - Matematiksel temel: büyük asal sayıların çarpanlarına ayrılması
  - Key generation: p, q, n, e, d, φ(n)
  - Encryption: m^e mod n
  - Decryption: c^d mod n
  - RSA güvenlik açıkları: küçük exponent, padding hataları (PKCS#1 v1.5 vs OAEP)
  - Key size: 2048-bit minimum, 4096-bit tercih
- **Elliptic Curve Cryptography (ECC)**:
  - Eliptik eğri matematiği (kavramsal)
  - ECDH (Diffie-Hellman üzerinde elliptik eğri)
  - ECDSA (Elliptic Curve Digital Signature Algorithm)
  - Popüler curves: P-256, P-384, Curve25519, secp256k1 (Bitcoin)
  - ECC vs RSA: aynı güvenlik için daha kısa key
- **Diffie-Hellman**:
  - Key exchange protokolü
  - Discrete logarithm problemi
  - DHE (Ephemeral DH) — Perfect Forward Secrecy
  - ECDHE
  - DH güvenlik açıkları: logjam, small subgroup

#### 8.1.5 Dijital İmzalar
- Amaç: authentication + integrity + non-repudiation
- DSA (Digital Signature Algorithm)
- RSA-PSS
- ECDSA
- EdDSA (Ed25519)
- İmza süreci: hash → encrypt with private key
- Doğrulama: decrypt with public key → compare hash
- İmza güvenlik açıkları: nonce reuse (Sony PS3 ECDSA hack)

#### 8.1.6 PKI (Public Key Infrastructure)
- CA (Certificate Authority): Root CA, Intermediate CA
- Certificate türleri: DV, OV, EV
- X.509 sertifika yapısı: version, serial, algorithm, issuer, validity, subject, public key, extensions
- SAN (Subject Alternative Name)
- Certificate signing request (CSR)
- Certificate revocation: CRL, OCSP, OCSP Stapling
- Certificate transparency logs
- Self-signed certificates
- Enterprise PKI: AD CS (Active Directory Certificate Services)
- Trust stores: browser ve OS
- DANE (DNS-based Authentication of Named Entities)

#### 8.1.7 TLS Detaylı (Kriptografi Perspektifi)
- TLS 1.2 cipher suite: TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
- TLS 1.3 değişiklikler: eski cipher suite'lerin kaldırılması, 0-RTT, PSK
- Perfect Forward Secrecy (PFS): ephemeral key exchange
- Certificate pinning: static, dynamic
- TLS fingerprinting: JA3, JA3S — threat hunting için
- mTLS (Mutual TLS)

#### 8.1.8 Anahtar Yönetimi
- Key generation: entropy kaynakları
- Key distribution
- Key storage: HSM (Hardware Security Module), TPM, Key Management Service (KMS)
- Key rotation ve revocation
- Key escrow
- Crypto agility: algoritma değişikliği hazırlığı
- Post-Quantum Cryptography (PQC): CRYSTALS-Kyber, CRYSTALS-Dilithium, SPHINCS+

### Recommended Tools
- OpenSSL: sertifika işlemleri, şifreleme, testing
- GnuPG (GPG): PGP email şifrelemesi
- CyberChef: online crypto/encoding araçları
- HashCat / John the Ripper: hash cracking (lab ortamı)
- SSL Labs (ssllabs.com): TLS konfigürasyon analizi
- testssl.sh

### Recommended Books
- *Cryptography Engineering* — Ferguson, Schneier, Kohno
- *Applied Cryptography* — Bruce Schneier
- *Serious Cryptography* — Jean-Philippe Aumasson
- *The Code Book* — Simon Singh (tarihsel, giriş için)

### Recommended Courses
- Dan Boneh'in Cryptography I & II (Coursera, Stanford, ücretsiz audit)
- Cryptopals Challenges (cryptopals.com) — ZORUNLU pratik

### Practical Projects
1. OpenSSL ile self-signed CA kur, sertifika ver ve revoke et
2. Python cryptography kütüphanesiyle AES-GCM şifreleme/deşifreleme yaz
3. Cryptopals Set 1 ve 2 challenge'larını çöz
4. Hashcat ile çeşitli hash türlerini kır (lab ortamı)
5. TLS el sıkışmasını Wireshark'ta yakala ve her adımı analiz et
6. JWT'yi manipüle et: `alg: none` attack dene (LabEnv)

---

*→ Devam: [04_SECURITY_CORE.md](./04_SECURITY_CORE.md)*
