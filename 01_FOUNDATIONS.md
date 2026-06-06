# BÖLÜM 1: FOUNDATIONS
## Computer Fundamentals · Networking · Linux · Windows

---

# DOMAIN 1: COMPUTER FUNDAMENTALS

## MODULE 1.1 — Computer Architecture

### Why It Matters
Güvenlik uzmanları; bellek bozulması, exploit geliştirme, kötü amaçlı yazılım analizi ve sistem sertleştirme için CPU ve bellek mimarisini anlamak zorundadır. Assembly kodu okuyabilmek, bellek saldırılarını anlamak ve sistem davranışını yorumlamak için temel şarttır.

### Prerequisites
- Yok (sıfır bilgi başlangıç noktası)

### Learning Objectives
- Von Neumann mimarisini açıkla
- CPU bileşenlerini (ALU, CU, registers, cache) tanımla
- Bellek hiyerarşisini (registers → L1/L2/L3 cache → RAM → disk) kavra
- Endianness (little-endian / big-endian) farkını anla
- Harvard ve Von Neumann mimarilerini karşılaştır

### Topics & Subtopics

#### 1.1.1 CPU Mimarisi
- ALU (Arithmetic Logic Unit)
- Control Unit
- Registers: General Purpose (RAX, RBX, RCX, RDX, RSI, RDI, RSP, RBP), Segment, Flag, Instruction Pointer
- Program Counter / Instruction Pointer
- Pipeline: Fetch → Decode → Execute → Memory → Writeback
- Superscalar execution, Out-of-Order execution
- Branch prediction (güvenlik açısı: Spectre/Meltdown)
- Hyperthreading / SMT
- x86 vs x64 vs ARM mimarileri
- RISC vs CISC farkları

#### 1.1.2 Bellek (Memory)
- RAM türleri: DRAM, SRAM, SDRAM, DDR4/DDR5
- Bellek adresleme: fiziksel vs sanal adresler
- Memory segments: Text, Data, BSS, Heap, Stack
- Stack frame yapısı (return address, saved EBP, local variables)
- Heap yönetimi: malloc, free, fragmentation
- Virtual Memory: sayfalama (paging), sayfa tabloları, TLB
- Memory Protection: DEP/NX bit, ASLR, Stack Canaries, SMEP/SMAP
- Cache coherence
- NUMA (Non-Uniform Memory Access)

#### 1.1.3 Depolama (Storage)
- HDD mekanizması: platter, head, sector, track, cylinder
- SSD yapısı: NAND flash, wear leveling, TRIM
- NVMe vs SATA vs SAS
- RAID seviyeleri: 0, 1, 5, 6, 10 — güvenlik açısından redundancy
- Storage controller
- Disk şifreleme (BitLocker, LUKS, FileVault)

#### 1.1.4 Dosya Sistemleri (Filesystems)
- FAT12/16/32 yapısı
- NTFS: MFT (Master File Table), journaling, alternate data streams (ADS), permissions, VSS
- ext2/ext3/ext4: inode yapısı, superblock, block groups
- exFAT, APFS, HFS+, Btrfs
- Forensik açıdan kritik kavramlar: slack space, unallocated clusters, MFT entries
- Journaling vs non-journaling
- Mounting: /etc/fstab, mount points
- Symbolic links vs hard links

#### 1.1.5 Boot Süreci (Boot Process)
- POST (Power-On Self Test)
- BIOS vs UEFI farkları
- Secure Boot mekanizması ve bypass teknikleri
- MBR (Master Boot Record): yapısı, bootsector malware
- GPT (GUID Partition Table)
- Bootloader: GRUB2, Windows Boot Manager
- Boot sequence: BIOS/UEFI → Bootloader → Kernel → Init System
- Initramfs / Initrd
- Windows boot: WinLoad.exe, NTLDR, BCD Store
- Boot malware: bootkit analizi

#### 1.1.6 Virtualization & Containers
- Type 1 Hypervisors: VMware ESXi, Microsoft Hyper-V, KVM
- Type 2 Hypervisors: VMware Workstation, VirtualBox
- VM mimarisi: vCPU, vRAM, vNIC, vDisk
- VM escape saldırıları ve kavramlar
- Snapshots ve forensik değeri
- Container vs VM farkları
- Docker mimarisi: image, container, layer, registry
- Container namespaces: PID, NET, MNT, UTS, IPC, USER
- cgroups (control groups)
- Container güvenlik sorunları: privileged containers, host mount, capability abuse
- Kubernetes: pod, node, cluster, kubelet, kube-proxy (CLOUD bölümünde detaylandırılacak)

### Recommended Tools
- CPU-Z (Windows CPU bilgisi)
- Sysinternals Suite (Process Monitor, Process Explorer)
- Volatility (memory forensics için ön bilgi)
- `vmstat`, `free`, `top`, `htop` (Linux)
- Wireshark (ileride kullanacaksın ama temel anlayış için iyi)

### Recommended Labs
- VirtualBox veya VMware üzerinde bir VM kur, içine Linux yükle
- `/proc` filesystem'i incele: `/proc/cpuinfo`, `/proc/meminfo`, `/proc/mounts`
- Windows'da `msinfo32`, `winver`, `wmic` komutlarını keşfet
- Farklı dosya sistemleri oluştur (ext4, NTFS) ve yapılarını incele
- GRUB2 konfigürasyonunu düzenle, boot parametrelerini anla

### Recommended Books
- *Computer Organization and Architecture* — William Stallings
- *Modern Operating Systems* — Andrew Tanenbaum
- *The Art of Memory Forensics* — Ligh, Case, Levy, Walters
- *Operating Systems: Three Easy Pieces* — Arpaci-Dusseau (ücretsiz online)

### Recommended Courses
- CS50: Introduction to Computer Science (Harvard, ücretsiz)
- Nand to Tetris (Coursera, ücretsiz)
- Computer Architecture — Princeton (Coursera)

### Free Resources
- https://ostep.org (Operating Systems: Three Easy Pieces)
- https://www.cs.cmu.edu/~./213/ (CMU 15-213: Intro to Computer Systems)
- Linux From Scratch: https://www.linuxfromscratch.org

### Practical Projects
1. VirtualBox'ta bir lab ortamı kur (Windows + Linux VM)
2. Linux kernel module yaz (basit Hello World)
3. `/proc/self/maps` çıktısını parse eden Python scripti yaz
4. Windows'da Process Explorer ile çalışan process'lerin memory map'ini incele
5. Disk imaj al (dd komutu) ve file carving dene

---

## MODULE 1.2 — Operating System Fundamentals

### Why It Matters
OS kavramları, privilege escalation, process injection, malware persistence ve forensics için kritik temel sağlar.

### Topics & Subtopics

#### 1.2.1 OS Mimarisi
- Kernel space vs User space
- Monolithic kernel vs Microkernel vs Hybrid kernel
- System calls (syscalls): Linux syscall table, Windows Native API
- Interrupt handling: hardware interrupts, software interrupts, exceptions
- Context switching
- Scheduling: Round Robin, Priority, CFS (Linux)
- Kernel modules (Linux) ve Drivers (Windows)

#### 1.2.2 Process Yönetimi
- Process vs Thread farkı
- Process Control Block (PCB)
- Process states: New, Ready, Running, Waiting, Terminated
- Fork/exec modeli (Linux)
- CreateProcess API (Windows)
- IPC: pipes, sockets, shared memory, message queues, semaphores
- Signals (UNIX): SIGKILL, SIGTERM, SIGINT, SIGSEGV
- Zombie ve Orphan processes

#### 1.2.3 Bellek Yönetimi (OS Seviyesi)
- Paging ve page table walk
- Segmentation
- TLB miss handling
- Page fault handling
- Demand paging, copy-on-write
- Memory-mapped files (mmap)
- Kernel heap vs user heap

#### 1.2.4 Dosya Sistemi Yönetimi
- VFS (Virtual File System) — Linux soyutlama katmanı
- Inode, dentry, superblock
- File descriptors
- File permissions: read/write/execute, setuid/setgid/sticky bit
- ACL (Access Control Lists)

#### 1.2.5 Privilege ve Güvenlik
- Privilege levels: Ring 0 (kernel) to Ring 3 (user)
- Capabilities (Linux): CAP_NET_ADMIN, CAP_SYS_PTRACE vs.
- Mandatory Access Control: SELinux, AppArmor
- DAC vs MAC vs RBAC

---

# DOMAIN 2: NETWORKING

## MODULE 2.1 — OSI ve TCP/IP Modeli

### Why It Matters
Ağ protokollerini anlamadan paket analizi, network attack detection, firewall configuration veya network forensics yapılamaz. Tüm güvenlik operasyonlarının temeli ağ bilgisidir.

### Prerequisites
- Computer Fundamentals (Module 1.1)

### Topics & Subtopics

#### 2.1.1 OSI Modeli (7 Katman)
- **Layer 1 — Physical**: Kablo türleri (Cat5e, Cat6, Fiber), connector types, signals, encoding, hubs
- **Layer 2 — Data Link**: MAC adresleri, Ethernet frame yapısı, ARP, STP (Spanning Tree Protocol), VLAN tagging (802.1Q), switches
- **Layer 3 — Network**: IP adresleme (IPv4/IPv6), routing, ICMP, IP fragmentation, TTL
- **Layer 4 — Transport**: TCP (three-way handshake, flow control, congestion control), UDP, ports, sockets
- **Layer 5 — Session**: Session kurulumu ve yönetimi, NetBIOS, RPC
- **Layer 6 — Presentation**: Encoding (ASCII, UTF-8), şifreleme (SSL/TLS bu katmanda), compression
- **Layer 7 — Application**: HTTP, HTTPS, DNS, DHCP, FTP, SSH, SMTP, SNMP

#### 2.1.2 TCP/IP Modeli
- Network Access Layer (OSI L1+L2)
- Internet Layer (OSI L3): IP, ICMP, ARP, RARP
- Transport Layer (OSI L4): TCP, UDP
- Application Layer (OSI L5-7): DNS, HTTP, SMTP, vb.
- TCP vs UDP karşılaştırması detaylı
- TCP Three-Way Handshake: SYN → SYN-ACK → ACK
- TCP Four-Way Teardown: FIN → FIN-ACK → FIN → FIN-ACK
- TCP Flags: SYN, ACK, FIN, RST, PSH, URG, ECE, CWR
- TCP State Machine: LISTEN, SYN_SENT, ESTABLISHED, CLOSE_WAIT, TIME_WAIT

#### 2.1.3 IP Adresleme
- IPv4: dotted decimal, binary conversion
- Sınıflar: A (0-127), B (128-191), C (192-223), D (multicast), E (reserved)
- Private adresleri: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
- Özel adresler: 127.0.0.1 (loopback), 169.254.x.x (APIPA)
- CIDR notasyonu: /24, /16, /8 ve subnet mask hesabı
- Subnetting: ağ adresi, broadcast adresi, host aralığı hesabı
- VLSM (Variable Length Subnet Masking)
- IPv6: 128-bit, hex notation, prefix types (unicast, multicast, anycast, link-local, global)
- IPv6 geçiş mekanizmaları: Dual-Stack, Tunneling, NAT64

#### 2.1.4 ICMP
- Types ve Codes: Echo Request/Reply (ping), Destination Unreachable, Time Exceeded, Redirect
- TTL ve traceroute çalışma prensibi
- ICMP tünelleme (covert channel)
- Ping sweep, ICMP flood

---

## MODULE 2.2 — Temel Protokoller

### Topics & Subtopics

#### 2.2.1 DNS (Domain Name System)
- DNS hiyerarşisi: Root → TLD → Authoritative → Recursive Resolver
- Record tipleri: A, AAAA, CNAME, MX, NS, PTR, TXT, SOA, SRV, CAA
- DNS çözümleme süreci (iterative vs recursive)
- DNS caching ve TTL
- Zone transfer (AXFR) — saldırı açısı
- DNS poisoning / Cache poisoning
- DNS tunneling (data exfil)
- DNSSEC mekanizması
- DoH (DNS over HTTPS), DoT (DNS over TLS)
- Split-brain DNS (internal vs external)
- Wildcard DNS
- Subdomain enumeration (güvenlik perspektifi)

#### 2.2.2 DHCP (Dynamic Host Configuration Protocol)
- DORA süreci: Discover → Offer → Request → Acknowledge
- DHCP lease, renewal, rebinding
- DHCP options: gateway, DNS, NTP, domain name
- DHCP starvation saldırısı
- Rogue DHCP server
- DHCP snooping (defensive)
- Static vs dynamic IP assignment

#### 2.2.3 HTTP/HTTPS
- HTTP/1.1 vs HTTP/2 vs HTTP/3
- Request methods: GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD
- Status codes: 1xx, 2xx, 3xx, 4xx, 5xx (kritik olanlar detaylı)
- Headers: Host, User-Agent, Cookie, Authorization, Content-Type, X-Forwarded-For, CORS headers
- HTTP'nin stateless yapısı ve session yönetimi
- HTTPS: TLS el sıkışması (TLS Handshake), certificate validation
- HTTP güvenlik açıkları: HTTP request smuggling, host header injection

#### 2.2.4 FTP, SSH, SMTP, POP3, IMAP, SNMP
- FTP: aktif vs pasif mod, güvenlik açıkları, FTPS vs SFTP
- SSH: port 22, anahtar tabanlı kimlik doğrulama, config dosyası, ssh tunneling/port forwarding, SCP, SFTP
- SMTP: MTA, MDA, MUA, STARTTLS, SPF/DKIM/DMARC
- Email güvenliği: phishing indikatörleri, email header analizi
- SNMP: community strings, SNMPv1/v2/v3, MIB, güvenlik açıkları

---

## MODULE 2.3 — Routing & Switching

### Topics & Subtopics

#### 2.3.1 Switching
- Switch çalışma prensibi: MAC address table, flooding, forwarding, filtering
- STP (Spanning Tree Protocol): root bridge seçimi, port states, BPDU
- RSTP, MSTP
- VLAN (Virtual LAN): port-based, IEEE 802.1Q tagging, native VLAN
- VLAN hopping saldırısı: switch spoofing, double tagging
- Inter-VLAN routing: router-on-a-stick, L3 switch
- Port security
- BPDU guard, root guard, loop guard
- EtherChannel (LACP)

#### 2.3.2 Routing
- Static routing vs dynamic routing
- Administrative distance
- Distance vector protokolleri: RIP (v1/v2), EIGRP
- Link state protokolleri: OSPF (areas, LSA types, DR/BDR seçimi), IS-IS
- Path vector: BGP (eBGP vs iBGP, AS, prefix hijacking — güvenlik açısı)
- NAT türleri: Static, Dynamic, PAT (Port Address Translation / Masquerade)
- Policy-based routing
- MPLS temelleri
- Route redistribution

#### 2.3.3 Enterprise Networking
- Three-tier architecture: Core, Distribution, Access
- Campus network tasarımı
- Data center networking
- WAN teknolojileri: MPLS, SD-WAN, leased line
- QoS (Quality of Service): DSCP, traffic shaping, policing
- Network segmentation güvenlik prensibi

---

## MODULE 2.4 — Ağ Güvenlik Cihazları

### Topics & Subtopics

#### 2.4.1 Firewall
- Stateless (packet filter) vs Stateful firewall
- NGFW (Next-Generation Firewall): application awareness, user identity, IPS entegrasyonu
- Firewall rule set analizi: ACL okuma, implicit deny
- Zone-based firewall
- DMZ mimarisi
- Firewall bypass teknikleri (güvenlik perspektifi)
- WAF (Web Application Firewall): mod_security, Cloudflare

#### 2.4.2 IDS/IPS
- IDS vs IPS farkı
- Signature-based detection
- Anomaly-based detection
- Network-based (NIDS) vs Host-based (HIDS)
- Snort/Suricata kural yazımı
- Evasion teknikleri: fragmentation, polymorphism, protocol anomalies
- False positive yönetimi

#### 2.4.3 VPN
- IPSec: AH, ESP, IKEv1/IKEv2, tunnel mode vs transport mode
- SSL/TLS VPN: OpenVPN, AnyConnect
- WireGuard
- Site-to-site vs Remote Access VPN
- Split tunneling
- VPN güvenlik açıkları

#### 2.4.4 Load Balancing & Proxy
- Layer 4 vs Layer 7 load balancing
- Round-robin, least connections, IP hash algoritmaları
- Reverse proxy: Nginx, HAProxy
- Forward proxy
- SOCKS proxy
- Transparent proxy
- SSL termination ve re-encryption

---

## MODULE 2.5 — Paket Analizi & Ağ Forensiği

### Why It Matters
Paket analizi; threat hunting, incident response, malware analizi ve ağ güvenliği mühendisliği için zorunludur.

### Topics & Subtopics

#### 2.5.1 Wireshark
- Capture filter vs display filter
- BPF (Berkeley Packet Filter) syntax
- Protokol dissector'ları
- Packet reassembly
- Follow TCP/UDP stream
- Export objects (HTTP, SMB)
- Capture dosyası formatları: pcap, pcapng
- Statistics menüsü: IO Graph, Protocol Hierarchy, Conversations, Endpoints

#### 2.5.2 tcpdump
- Temel kullanım ve filtreler
- Capture to file: `-w`, `-r`
- BPF filter syntax
- Interface seçimi: `-i`
- Verbose output: `-v`, `-vv`, `-vvv`

#### 2.5.3 Ağ Analiz Araçları
- nmap: host discovery, port scanning, service detection, OS detection, NSE scripts
- netstat / ss: listening ports, established connections
- netcat (nc): port scanning, banner grabbing, reverse shell, file transfer
- socat
- arp-scan, arping
- masscan (büyük ağlar için hızlı tarama)

#### 2.5.4 Protokol Analizi
- ARP analizi: ARP poisoning tespiti
- DNS analizi: tunneling tespiti, beaconing
- SMB analizi: Pass-the-Hash, relay saldırıları
- HTTP/HTTPS traffic analizi
- TLS el sıkışması incelemesi

### Recommended Tools
- Wireshark, tcpdump, tshark
- nmap, masscan
- GNS3, EVE-NG (network simulation)
- PacketTracer (Cisco, ücretsiz)
- NetworkMiner

### Recommended Books
- *Computer Networks* — Andrew Tanenbaum
- *TCP/IP Illustrated Vol. 1* — W. Richard Stevens
- *Practical Packet Analysis* — Chris Sanders
- *The Art of Network Penetration Testing* — Royce Davis

### Recommended Courses
- Professor Messer's CompTIA Network+ (ücretsiz YouTube)
- Cisco NetAcad (ücretsiz): CCNA materials
- TryHackMe: Pre-Security Path (ücretsiz)

### Practical Projects
1. GNS3'te küçük bir ağ topolojisi kur (router + switch + 3 PC)
2. Kendi ağındaki trafiği Wireshark ile yakala ve analiz et
3. nmap ile home lab ağını tara, servisleri belgele
4. DNS sorgularını analiz et, hangi domain'lere bağlanıyor?
5. Python ile basit port scanner yaz (socket library)
6. pfSense firewall kur ve rule set yapılandır

---

# DOMAIN 3: LINUX

## MODULE 3.1 — Linux Temelleri

### Why It Matters
Neredeyse tüm güvenlik araçları Linux'ta çalışır. Sunucuların büyük çoğunluğu Linux kullanır. Penetration testing, malware analysis, forensics ve CTI işleri büyük ölçüde Linux bilgisi gerektirir.

### Prerequisites
- Computer Fundamentals

### Topics & Subtopics

#### 3.1.1 Linux Tarihi ve Dağıtımlar
- Unix → GNU → Linux tarihi
- Kernel versiyonları
- Popüler distros: Ubuntu/Debian (apt), CentOS/RHEL/Fedora (dnf/yum), Arch (pacman), Kali, Parrot, Alpine
- Dağıtım seçimi kriterleri
- LTS vs rolling release

#### 3.1.2 Dosya Sistemi Hiyerarşisi (FHS)
- `/` (root), `/bin`, `/sbin`, `/usr`, `/etc`, `/var`, `/tmp`, `/home`, `/root`, `/proc`, `/sys`, `/dev`, `/mnt`, `/opt`, `/lib`
- Her dizinin amacı ve içeriği
- `/proc` sanal dosya sistemi: process bilgisi, sistem bilgisi
- `/sys` sysfs: kernel parametreleri
- `/dev` device files: block devices, character devices

#### 3.1.3 Temel Komutlar
- Navigasyon: `ls`, `cd`, `pwd`, `tree`
- Dosya işlemleri: `cp`, `mv`, `rm`, `mkdir`, `touch`, `ln`
- Görüntüleme: `cat`, `less`, `more`, `head`, `tail`, `file`
- Metin işleme: `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `wc`, `tr`
- Arşivleme: `tar`, `gzip`, `bzip2`, `zip`
- Arama: `find`, `locate`, `which`, `whereis`
- I/O yönlendirme: `>`, `>>`, `<`, `|`, `tee`
- Yardım: `man`, `info`, `--help`, `tldr`

#### 3.1.4 İzinler ve Sahiplik
- Read (r=4), Write (w=2), Execute (x=1)
- Owner, Group, Others
- chmod (octal ve symbolic), chown, chgrp
- Özel izinler: setuid (4xxx), setgid (2xxx), sticky bit (1xxx)
- Güvenlik açısı: SUID binaries, writable /tmp
- ACL: getfacl, setfacl
- umask

---

## MODULE 3.2 — Linux Yönetimi

### Topics & Subtopics

#### 3.2.1 Kullanıcı ve Grup Yönetimi
- `/etc/passwd`, `/etc/shadow`, `/etc/group` yapısı
- useradd, usermod, userdel
- passwd, chage (password aging)
- su vs sudo
- `/etc/sudoers` ve `visudo`
- PAM (Pluggable Authentication Modules)
- SSH key-based authentication

#### 3.2.2 Süreç Yönetimi
- `ps aux`, `ps -ef`
- `top`, `htop`, `atop`
- `kill`, `killall`, `pkill`
- Sinyaller: SIGTERM (15), SIGKILL (9), SIGHUP (1)
- Background/foreground: `&`, `fg`, `bg`, `jobs`
- `nohup`, `disown`
- `nice`, `renice`
- `strace` (sistem çağrılarını izle)
- `lsof` (açık dosyaları listele)
- `fuser`

#### 3.2.3 Servis Yönetimi
- systemd mimarisi: unit files, targets, dependencies
- `systemctl`: start, stop, restart, enable, disable, status, list-units
- `journalctl`: log okuma, filtering, follow mode
- Service unit file yazma
- SysV init vs systemd karşılaştırması
- cron ve crontab: syntax, cron.d, cron.daily/weekly/monthly
- anacron, at, systemd timers
- Cron job abuse (privilege escalation vektörü)

#### 3.2.4 Paket Yönetimi
- apt/apt-get (Debian/Ubuntu): update, upgrade, install, remove, purge, autoremove
- dpkg: deb paket yönetimi
- dnf/yum (RHEL/Fedora/CentOS)
- rpm
- Snap, Flatpak, AppImage
- Kaynak koddan derleme: configure, make, make install
- Paket güvenliği: GPG doğrulama, checksum

#### 3.2.5 Ağ Konfigürasyonu
- `ip` komutu: addr, route, link, neigh
- `ifconfig` (deprecated ama hâlâ yaygın)
- `/etc/network/interfaces` (Debian)
- NetworkManager, nmcli, nmtui
- netplan (Ubuntu 18+)
- `/etc/resolv.conf`, `/etc/hosts`
- `ss`, `netstat`
- `iptables` temelleri: chains (INPUT, OUTPUT, FORWARD), tables (filter, nat, mangle), rules, targets
- `nftables`
- UFW (Uncomplicated Firewall)

---

## MODULE 3.3 — Bash Scripting

### Why It Matters
Otomasyon, log analizi, araç geliştirme ve CTF challenge çözümü için bash şarttır.

### Topics & Subtopics

#### 3.3.1 Bash Temelleri
- Shebang: `#!/bin/bash`
- Variables: `VAR=value`, `$VAR`, `${VAR}`
- Special variables: `$0`, `$1-9`, `$@`, `$#`, `$?`, `$$`
- String operations: length, substring, replacement
- Arrays: index, loops, associative arrays
- Arithmetic: `$(( ))`, `let`, `expr`
- Command substitution: `$(command)` ve backtick

#### 3.3.2 Kontrol Yapıları
- if/elif/else: test operatörleri (`-eq`, `-ne`, `-lt`, `-gt`, `-f`, `-d`, `-z`, `-n`)
- case/esac
- for loop (C-style ve list iteration)
- while/until loop
- break, continue
- Functions: tanımlama, parametre, return değeri

#### 3.3.3 Metin İşleme (Güvenlik Perspektifi)
- grep: -r, -i, -v, -l, -n, -E (extended regex), -P (PCRE)
- sed: substitute, delete, print, in-place editing
- awk: field processing, pattern matching, built-in variables (NR, NF, FS, OFS)
- Regex: metacharacters, anchors, quantifiers, groups, lookahead/lookbehind
- cut, sort, uniq, paste, join
- xargs

#### 3.3.4 Güvenlik Scriptleri
- Log analiz scripti
- Port scanner (bash ile)
- File integrity checker (md5sum/sha256sum)
- Brute-force detection
- Automated reconnaissance scripti

---

## MODULE 3.4 — Linux Güvenliği ve Sertleştirme

### Topics & Subtopics

#### 3.4.1 Linux Güvenlik Modelleri
- DAC (Discretionary Access Control)
- MAC (Mandatory Access Control)
- SELinux: enforcing/permissive/disabled, contexts, policies, audit log
- AppArmor: profiles, complain/enforce mode
- Capabilities: `getcap`, `setcap`, capability bounding set

#### 3.4.2 Linux Sertleştirme
- CIS Benchmark for Linux uygulaması
- Gereksiz servisleri devre dışı bırakma
- SSH sertleştirme: `/etc/ssh/sshd_config`
  - PermitRootLogin no
  - PasswordAuthentication no
  - MaxAuthTries
  - AllowUsers/AllowGroups
  - Protocol 2
- Kernel parametreleri: `/etc/sysctl.conf`
  - net.ipv4.ip_forward
  - net.ipv4.conf.all.rp_filter
  - kernel.randomize_va_space (ASLR)
- PAM hardening
- Filesystem hardening: noexec, nosuid, nodev mount options
- File integrity monitoring: AIDE, Tripwire

#### 3.4.3 Linux Logging
- Syslog, rsyslog, syslog-ng
- Log dosyaları: `/var/log/auth.log`, `/var/log/syslog`, `/var/log/messages`, `/var/log/kern.log`, `/var/log/dmesg`, `/var/log/apache2/`, `/var/log/nginx/`
- journald: binary log format
- Log rotation: logrotate
- Auditd: audit rules, ausearch, aureport
- Log analizi için grep ve awk kullanımı
- Merkezi log yönetimi konsepti (ELK Stack ön bilgisi)

#### 3.4.4 Linux Penetration Testing Perspektifi
- Privilege escalation vektörleri:
  - SUID/SGID binaries: `find / -perm -4000`
  - Writable cron jobs
  - Weak sudo rules: `sudo -l`
  - Path hijacking
  - LD_PRELOAD abuse
  - Kernel exploits
  - NFS no_root_squash
  - Docker group membership
- LinPEAS, LinEnum araçları
- `/etc/passwd` writable
- Cron job injection

### Recommended Tools
- Kali Linux veya Parrot OS
- Vim/Nano (metin editörü)
- tmux (terminal multiplexer)
- LinPEAS, LinEnum
- auditd, AIDE
- Lynis (security auditing)

### Recommended Books
- *The Linux Command Line* — William Shotts (ücretsiz online)
- *Linux Administration Handbook* — Nemeth, Snyder, Whaley
- *How Linux Works* — Brian Ward
- *Linux Bible* — Christopher Negus

### Recommended Courses
- Linux Foundation: Introduction to Linux (edX, ücretsiz audit)
- TryHackMe: Linux Fundamentals (ücretsiz)
- OverTheWire: Bandit (ücretsiz wargame)

### Practical Projects
1. Headless Ubuntu server kur, SSH ile yönet
2. Bash ile otomatik log analiz scripti yaz
3. Lynis ile sistem güvenlik denetimi yap
4. OverTheWire Bandit challenge'larını çöz (1-34)
5. Kendi cron job tabanlı backup sistemi yaz
6. SELinux policy yaz (basit bir uygulama için)

---

# DOMAIN 4: WINDOWS

## MODULE 4.1 — Windows Mimarisi ve Temelleri

### Why It Matters
Kurumsal ortamların büyük çoğunluğu Windows kullanır. Red team, malware analizi, forensics ve Active Directory saldırıları için Windows iç mimarisini bilmek zorunludur.

### Prerequisites
- Computer Fundamentals, OS Fundamentals

### Topics & Subtopics

#### 4.1.1 Windows Mimarisi
- User mode vs Kernel mode
- Windows Executive: I/O Manager, Memory Manager, Process Manager, Security Reference Monitor (SRM), Object Manager
- Windows kernel (ntoskrnl.exe)
- HAL (Hardware Abstraction Layer)
- Win32 subsystem (csrss.exe)
- NT architecture vs. WoW64 (Windows 32-bit on 64-bit)
- DLL (Dynamic Link Library): loading, imports, exports, DLL search order (hijacking açısı)
- PE (Portable Executable) format: DOS header, PE header, section table, sections (.text, .data, .rdata, .rsrc, .reloc)

#### 4.1.2 Windows Süreç Modeli
- System process ağacı: System → smss.exe → wininit.exe/winlogon.exe → services.exe/lsass.exe/...
- Normal süreç ağacı: explorer.exe → uygulama
- PID, PPID ilişkisi
- Windows handle: dosyalar, registry keys, process/thread handles
- Process injection kavramı (detay MALWARE bölümünde)
- Suspended process
- Hollowing

#### 4.1.3 Windows Registry
- Hive'lar: HKLM, HKCU, HKCR, HKU, HKCC
- HKLM\SYSTEM, HKLM\SOFTWARE, HKLM\SECURITY, HKLM\SAM
- Registry key yapısı: keys, values, data types (REG_SZ, REG_DWORD, REG_BINARY, REG_MULTI_SZ, REG_EXPAND_SZ)
- Registry hive dosyaları: SAM, SECURITY, SOFTWARE, SYSTEM, NTUSER.DAT
- Run/RunOnce keys (persistence vektörü)
- Registry forensics: LastWrite timestamp
- regedit, reg.exe, PowerShell registry provider

#### 4.1.4 Windows Servis Modeli
- SCM (Service Control Manager): services.exe
- Service types: Win32OwnProcess, Win32ShareProcess, KernelDriver, FileSystemDriver
- Service states: Running, Stopped, Paused, Pending
- Service account types: LocalSystem, NetworkService, LocalService, custom accounts
- Service binary path manipulation (privilege escalation)
- `sc.exe`, `net start/stop`, `Get-Service` (PowerShell)
- Svchost.exe ve service hosting groups

---

## MODULE 4.2 — Windows Kimlik Doğrulama ve Güvenlik Modeli

### Topics & Subtopics

#### 4.2.1 Windows Kimlik Doğrulama
- SAM database (Security Account Manager)
- LSASS (Local Security Authority Subsystem Service)
- NTLM authentication: Net-NTLMv1, Net-NTLMv2, Pass-the-Hash
- Kerberos (detay Active Directory bölümünde)
- Windows Hello, PIN, Biometric
- Credential Guard
- Protected Users security group

#### 4.2.2 Windows Token ve Privilege
- Access Token yapısı: SID, privileges, integrity level
- Mandatory Integrity Control (MIC): Low, Medium, High, System
- UAC (User Account Control) mekanizması
- UAC bypass teknikleri (kavramsal)
- Token impersonation ve theft
- `whoami /all`, `whoami /priv`
- SeImpersonatePrivilege, SeDebugPrivilege, SeBackupPrivilege (abuse potansiyeli)

#### 4.2.3 Windows Event Log Sistemi
- Windows Event Log mimarisi
- Kritik log kanalları:
  - Security (4xxx event IDs)
  - System
  - Application
  - PowerShell (Microsoft-Windows-PowerShell/Operational)
  - Sysmon
  - WMI Activity
  - Task Scheduler
  - Windows Defender
- Kritik Security Event IDs:
  - 4624: Logon Success
  - 4625: Logon Failure
  - 4648: Explicit Credentials Logon
  - 4688: Process Creation
  - 4697: Service Installed
  - 4698/4702: Scheduled Task Created/Modified
  - 4720/4722/4728/4732: Account/Group changes
  - 4776: NTLM Authentication
  - 4768/4769/4771: Kerberos TGT/TGS/Pre-auth failure
  - 4771: Kerberos Pre-authentication failed
  - 7045: New Service Installed
- Event Viewer, wevtutil, Get-WinEvent
- Log forwarding: Windows Event Forwarding (WEF)

#### 4.2.4 Windows Güvenlik Mimarisi
- SID (Security Identifier) yapısı
- ACL (Access Control List): DACL ve SACL
- ACE (Access Control Entry)
- Object permissions: file, folder, registry, service, process
- AppLocker ve Software Restriction Policies
- Windows Defender: real-time protection, AMSI, ASR rules
- Windows Firewall: profiler (Domain, Private, Public), inbound/outbound rules
- BitLocker: full disk encryption, TPM entegrasyonu

---

## MODULE 4.3 — PowerShell

### Why It Matters
PowerShell; Windows yönetimi, güvenlik otomasyonu, red team operations ve malware delivery için kritik araçtır. Hem savunma hem saldırı perspektifi için zorunludur.

### Topics & Subtopics

#### 4.3.1 PowerShell Temelleri
- Cmdlet yapısı: Verb-Noun
- Pipeline: `|`
- Get-Help, Get-Command, Get-Member
- Değişkenler, tipler, casting
- String manipulation
- Arrays ve Hashtables
- Conditional ve loops
- Functions, modules, dot sourcing
- Error handling: try/catch/finally

#### 4.3.2 PowerShell Güvenlik Açısı
- Execution Policy (bypass teknikleri)
- AMSI (Antimalware Scan Interface) ve bypass kavramı
- Script Block Logging, Module Logging, Transcription
- Constrained Language Mode
- PowerShell remoting: WinRM, Invoke-Command, Enter-PSSession
- `Invoke-Expression` (IEX) — saldırı açısı
- Download cradles: `IEX (New-Object Net.WebClient).DownloadString()`

#### 4.3.3 Yönetim için PowerShell
- Dosya sistemi işlemleri
- Registry işlemleri
- Servis yönetimi
- Event log okuma: Get-WinEvent
- WMI: Get-WmiObject, Get-CimInstance
- Active Directory Module: Get-ADUser, Get-ADGroup, Get-ADComputer
- Network komutları: Test-NetConnection, Resolve-DnsName
- Scheduled tasks: Get-ScheduledTask

#### 4.3.4 PowerShell Güvenlik Araçları
- PowerSploit (kavramsal — offensive)
- PowerView (AD enumeration)
- Nishang (offensive PS framework)
- PSScriptAnalyzer (defensive — kod analizi)
- PowerShell Empire (kavramsal)

---

## MODULE 4.4 — Windows Sertleştirme

### Topics & Subtopics
- CIS Benchmark for Windows Server/10/11
- Security Baseline: Microsoft Security Compliance Toolkit
- Group Policy Objects (GPO) sertleştirme
- Disable unnecessary services
- LAPS (Local Administrator Password Solution)
- Credential Guard, Device Guard
- ASR (Attack Surface Reduction) Rules
- Windows Defender ATP/MDE konfigürasyonu
- Audit policy yapılandırması (auditpol)
- Sysmon deployment ve konfigürasyonu
- AppLocker/WDAC (Windows Defender Application Control)
- SMBv1 devre dışı bırakma
- LLMNR/NBT-NS devre dışı bırakma
- WDigest authentication devre dışı bırakma

### Recommended Tools
- Sysinternals Suite (Process Monitor, Process Explorer, Autoruns, TCPView, Sysmon)
- PowerShell ISE / VS Code
- Regshot (registry comparison)
- PE-bear, CFF Explorer (PE analysis)
- x64dbg, WinDbg

### Recommended Books
- *Windows Internals Part 1 & 2* — Russinovich, Solomon, Ionescu
- *The Art of Exploitation* — Erickson (genel exploit)
- *PowerShell for Sysadmins* — Adam Bertram
- *Windows Security Internals* — James Forshaw

### Recommended Courses
- Pluralsight: Windows Server Administration
- TryHackMe: Windows Fundamentals (ücretsiz)
- HTB Academy: Windows Fundamentals

### Practical Projects
1. Sysmon kur ve SwiftOnSecurity config'i uygula
2. PowerShell ile Windows sistem inventory scripti yaz
3. Event ID 4624/4625 izleyen alert scripti yaz
4. CIS Benchmark uygula ve öncesi/sonrası karşılaştır
5. Autoruns ile başlangıç noktalarını analiz et
6. Regshot ile bir uygulama kurulumu sırasındaki registry değişikliklerini yakala

---

*→ Devam: [02_PROGRAMMING.md](./02_PROGRAMMING.md)*
