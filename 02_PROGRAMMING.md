# BÖLÜM 2: PROGRAMMING
## Python · Bash · PowerShell · C · JavaScript · Algorithms · APIs

---

# DOMAIN 5: PROGRAMMING

## MODULE 5.1 — Python for Cybersecurity

### Why It Matters
Python, siber güvenliğin lingua franca'sıdır. Araç geliştirme, exploit scripting, malware analizi, otomatik tehdit tespiti, CTI scriptleri ve veri analizi için zorunludur.

### Prerequisites
- Temel bilgisayar kavramları, Linux temelleri

### Topics & Subtopics

#### 5.1.1 Python Temelleri
- Python kurulumu, virtual environments (venv, conda)
- Değişkenler, tipler: int, float, str, bool, None
- Type casting ve type checking: `type()`, `isinstance()`
- String methods: split, join, strip, replace, format, f-strings
- Operators: arithmetic, comparison, logical, bitwise
- Input/output: `input()`, `print()`, formatting
- Conditional: if/elif/else
- Loops: for, while, break, continue, else clause
- List, Tuple, Set, Dictionary: CRUD operations
- List comprehensions, dict comprehensions
- Functions: parameters, default args, *args, **kwargs, return
- Lambda functions
- Scope: LEGB rule
- Exception handling: try/except/else/finally, raise
- Modules ve packages: import, from import, `__init__.py`

#### 5.1.2 Python OOP
- Class tanımı, `__init__`, self
- Instance vs class vs static methods
- Inheritance, multiple inheritance, MRO
- `__str__`, `__repr__`, `__len__`, dunder methods
- `@property`, getters/setters
- Abstract classes (ABC)
- Dataclasses
- Encapsulation, polymorphism

#### 5.1.3 Python İleri Konular
- Generators ve `yield`
- Decorators: functools.wraps, class-based decorators
- Context managers: `with`, `__enter__`, `__exit__`
- Itertools, functools
- Regular Expressions: `re` modülü — match, search, findall, sub, groups
- File I/O: read, write, binary, CSV, JSON, XML, YAML
- Logging modülü
- Threading vs multiprocessing vs asyncio
- Async/await
- Type hints ve mypy
- Unit testing: unittest, pytest

#### 5.1.4 Python Ağ Kütüphaneleri
- `socket`: raw TCP/UDP socket, server/client
- `requests`: HTTP GET/POST, headers, cookies, sessions, auth, proxies
- `urllib`, `urllib3`
- `scapy`: packet crafting, sniffing, custom protocols
- `paramiko`: SSH client/server
- `impacket`: Windows network protocols (SMB, Kerberos, NTLM, DCE/RPC)
- `httpx`, `aiohttp`: async HTTP
- `websockets`
- `dnspython`
- `ldap3`

#### 5.1.5 Python Güvenlik Kütüphaneleri
- `cryptography`: symmetric encryption, hashing, RSA, ECDSA
- `pycryptodome`: legacy crypto ops
- `hashlib`: MD5, SHA1, SHA256
- `secrets`, `os.urandom`: secure random
- `subprocess`: sistem komutları çalıştırma
- `ctypes`: C kütüphanelerine erişim, memory manipulation
- `struct`: binary data parsing
- `pefile`: PE dosya analizi
- `yara-python`: YARA kural motoru
- `volatility3`: memory forensics

#### 5.1.6 Güvenlik Araçları Python ile Geliştirme
- Port scanner (socket + threading)
- Banner grabber
- Directory brute-forcer
- Password cracker (hash based)
- Packet sniffer (scapy)
- Custom exploit PoC scripti
- Log parser ve anomali detector
- IOC extractor (regex ile)
- Automated OSINT scripti
- C2 prototype (educational)

---

## MODULE 5.2 — C Programlama (Güvenlik Perspektifi)

### Why It Matters
Buffer overflow, heap exploitation, shellcode yazımı, kernel exploit geliştirme ve malware analizi için C'yi anlamak zorunludur. Çoğu güvenlik açığı C/C++ kodunda bulunur.

### Prerequisites
- Temel programlama mantığı, memory architecture

### Topics & Subtopics

#### 5.2.1 C Temelleri
- Derleme süreci: preprocessing → compilation → assembly → linking
- gcc/clang kullanımı, Makefile
- Değişkenler ve tipler: char, int, long, float, double
- Pointers: tanımlama, dereference, pointer arithmetic
- Arrays ve pointer ilişkisi
- Strings: null terminator, strcpy, strcat, strlen güvenlik açıkları
- Structs ve unions
- Dynamic memory: malloc, calloc, realloc, free
- Function pointers
- Preprocessor directives: #define, #include, #ifdef
- Variadic functions: printf, scanf ailesinin tehlikeleri

#### 5.2.2 Bellek Yönetimi (Güvenlik Perspektifi)
- Stack büyüme yönü (downward)
- Stack frame: local variables, saved registers, return address, function parameters
- Buffer overflow prensipleri: stack overflow, heap overflow
- Off-by-one errors
- Format string güvenlik açıkları: `%n`, `%x`, `%s`
- Use-after-free (UAF)
- Double-free
- Integer overflow/underflow/signedness issues
- Dangling pointers
- Memory leak
- Valgrind ile memory hata tespiti
- AddressSanitizer (ASan)

#### 5.2.3 Güvenli C Kodlama
- Tehlikeli fonksiyonlar: gets, strcpy, strcat, sprintf, scanf %s
- Güvenli alternatifler: strncpy, strlcpy, snprintf, fgets
- Bounds checking
- Secure coding standards: CERT C, MISRA C

#### 5.2.4 Sistem Programlama (Linux)
- POSIX API: open, read, write, close, mmap, mprotect
- Process creation: fork, exec family, wait
- Signals: signal(), sigaction()
- Shared memory, pipes, sockets
- ELF (Executable and Linkable Format) yapısı:
  - ELF header, Section header, Program header
  - Sections: .text, .data, .bss, .rodata, .got, .plt, .got.plt
  - PLT/GOT mekanizması (dynamic linking)
  - Symbol table, string table
- Linux dynamic linking: ld-linux.so, LD_PRELOAD hijacking

#### 5.2.5 Windows C/C++
- Win32 API: CreateFile, ReadFile, WriteFile, VirtualAlloc, VirtualProtect
- Windows calling conventions: stdcall, cdecl, fastcall
- Windows PE format (01_FOUNDATIONS.md'de belirtildi, burada programlama açısı)
- DLL yazma: DllMain, exported functions
- Windows handles ve objects
- COM (Component Object Model) temelleri

---

## MODULE 5.3 — JavaScript (Güvenlik Perspektifi)

### Why It Matters
Web güvenliği için JavaScript mantığını anlamak zorunludur. XSS, prototype pollution, CSRF ve modern web attack chains'i anlamak için gereklidir.

### Topics & Subtopics

#### 5.3.1 JavaScript Temelleri
- Değişkenler: var, let, const ve hoisting
- Tipler: number, string, boolean, null, undefined, symbol, bigint, object
- Functions: declaration, expression, arrow functions
- Closures ve scope chain
- Prototype chain ve inheritance
- `this` keyword
- Asynchronous JS: callbacks, Promises, async/await, event loop
- DOM manipulation: querySelector, addEventListener, innerHTML
- Fetch API ve XMLHttpRequest
- Error handling: try/catch, Error types

#### 5.3.2 JavaScript Güvenlik Perspektifi
- XSS: DOM-based, stored, reflected
- `eval()` tehlikesi
- Prototype pollution: `__proto__`, `constructor`
- CORS ve Same-Origin Policy
- Content Security Policy (CSP) bypass teknikleri
- localStorage vs sessionStorage vs cookies (güvenlik açısı)
- `postMessage` güvenlik açıkları
- Supply chain saldırıları: npm package hijacking
- Obfuscation teknikleri: JS deobfuscation
- WebAssembly güvenlik perspektifi

#### 5.3.3 Node.js Güvenlik
- Require() path traversal
- Command injection: child_process.exec
- npm audit
- SSRF via fetch
- JWT implementation hataları

---

## MODULE 5.4 — Veri Yapıları ve Algoritmalar (Güvenlik Açısı)

### Why It Matters
Ağ trafiği analizi, log işleme, exploit development ve güvenlik aracı geliştirme için temel algoritma bilgisi gereklidir. Ayrıca teknik mülakatlar için zorunludur.

### Topics & Subtopics

#### 5.4.1 Temel Veri Yapıları
- Array / List: indexing, slicing, append, sort
- Linked List: singly, doubly, circular
- Stack: LIFO, push/pop — call stack ile ilişkisi
- Queue: FIFO, enqueue/dequeue
- Hash Table / Dictionary: hashing, collision resolution
- Tree: binary tree, BST, traversal (inorder, preorder, postorder)
- Graph: adjacency matrix/list, directed/undirected, weighted
- Trie: string prefix searching (IOC matching için)
- Heap: min-heap, max-heap, priority queue

#### 5.4.2 Temel Algoritmalar
- Sorting: Bubble, Selection, Insertion, Merge, Quick, Heap sort
- Searching: Linear, Binary search
- Graph algorithms: BFS, DFS
- String matching: Knuth-Morris-Pratt, Boyer-Moore, Rabin-Karp (pattern matching/malware signatures için)
- Big-O complexity analizi

#### 5.4.3 Siber Güvenlik ile İlişkili Algoritmalar
- Hash functions (SHA family, MD5)
- Base64 encoding/decoding
- XOR cipher ve brute-force
- Bit manipulation
- Sliding window (ağ anomali tespiti)
- Bloom filters (IOC lookup)
- Trie tabanlı signature matching

---

## MODULE 5.5 — API ve Veri Formatları

### Why It Matters
Modern güvenlik araçları API tabanlıdır. SIEM entegrasyonları, threat intel platformları, EDR sistemleri ve bulut güvenliği API'lerle çalışır.

### Topics & Subtopics

#### 5.5.1 REST API
- HTTP methods: GET, POST, PUT, PATCH, DELETE
- HTTP status codes (güvenlik perspektifi)
- Headers: Authorization, Content-Type, Accept
- Authentication: API keys, Basic Auth, Bearer tokens
- Stateless prensibi
- CRUD işlemleri
- Pagination, filtering, sorting
- REST API güvenlik açıkları: IDOR, rate limiting bypass, mass assignment

#### 5.5.2 Veri Formatları
- JSON: parsing, serialization, nesting, arrays
- XML: elements, attributes, namespaces, XPath — XXE saldırı açısı
- YAML: format, multi-line strings, anchors — deserialization issues
- CSV: parsing, injection (CSV injection)
- Protocol Buffers (Protobuf): binary format, schema
- MessagePack

#### 5.5.3 API Güvenliği (Ön Bakış)
- OWASP API Security Top 10 (detay WEB bölümünde)
- JWT (JSON Web Token): header.payload.signature, signing algorithms (HS256, RS256)
- OAuth 2.0 flow'ları: Authorization Code, Client Credentials, Implicit
- OpenID Connect
- GraphQL güvenlik açıkları: introspection, batching attacks

#### 5.5.4 Güvenlik API'leri ile Çalışma
- VirusTotal API
- Shodan API
- MISP API (Malware Information Sharing Platform)
- OpenCTI API
- Elastic/Splunk API
- TheHive API
- MITRE ATT&CK TAXII/STIX

---

## MODULE 5.6 — Veri Tabanları

### Why It Matters
SQL injection'ı gerçekten anlamak için SQL'i bilmek gerekir. Log analizi, SIEM sorguları ve güvenlik veri tabanlarıyla çalışmak için veri tabanı bilgisi şarttır.

### Topics & Subtopics

#### 5.6.1 SQL Temelleri
- Relational model: tablolar, sütunlar, satırlar, primary key, foreign key
- DDL: CREATE TABLE, ALTER TABLE, DROP TABLE
- DML: SELECT, INSERT, UPDATE, DELETE
- WHERE clause ve operatörler
- JOIN türleri: INNER, LEFT, RIGHT, FULL OUTER, CROSS JOIN
- Subqueries: correlated, non-correlated
- Aggregate functions: COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING
- ORDER BY, LIMIT, OFFSET
- Indexes: clustered vs non-clustered, impact on performance
- Views
- Stored procedures ve functions
- Transactions: ACID properties, BEGIN, COMMIT, ROLLBACK
- Database normalization: 1NF, 2NF, 3NF
- MySQL, PostgreSQL, SQLite, MSSQL farkları

#### 5.6.2 SQL Injection (Güvenlik Perspektifi)
- Error-based SQLi
- Union-based SQLi
- Blind SQLi: Boolean-based, Time-based
- Out-of-band SQLi
- Second-order SQLi
- SQLi bypass teknikleri: WAF evasion, encoding
- Güvenli kodlama: Prepared statements, parameterized queries, ORM

#### 5.6.3 NoSQL Veri Tabanları
- MongoDB: document model, BSON, collections, queries
- Redis: key-value, pub/sub, güvenlik açıkları
- Elasticsearch: indexing, query DSL — SIEM backend olarak
- NoSQL injection
- Cassandra, CouchDB temelleri

#### 5.6.4 Güvenlik Veri Tabanları
- Splunk SPL (Search Processing Language)
- Elasticsearch DSL sorguları
- KQL (Kusto Query Language) — Microsoft Sentinel
- Chronicle YARA-L

### Recommended Tools
- Python: VS Code + Pylance + Black formatter
- C: gcc, gdb, Valgrind, radare2
- DB: DBeaver, pgAdmin, MySQL Workbench, sqlite3 CLI
- API testing: Postman, Insomnia, curl, httpie

### Recommended Books
- *Automate the Boring Stuff with Python* — Al Sweigart (ücretsiz online)
- *Black Hat Python* — Justin Seitz
- *Violent Python* — TJ O'Connor
- *The C Programming Language* — Kernighan & Ritchie
- *Hacking: The Art of Exploitation* — Jon Erickson
- *Learning SQL* — Alan Beaulieu

### Recommended Courses
- CS50P: Python (Harvard, ücretsiz)
- Python for Everybody (Coursera, ücretsiz audit)
- CS50x: Intro to Computer Science (Harvard, ücretsiz)
- HTB Academy: Python for Pentesters

### Practical Projects
1. Python ile port scanner yaz (threading + socket)
2. Python ile web scraper / OSINT aracı yaz (requests + BeautifulSoup)
3. Scapy ile custom ARP scanner yaz
4. C'de buffer overflow PoC (güvenli lab ortamında)
5. Python ile basit REST API yaz (Flask) ve güvenlik açıklarını kasıtlı ekle
6. SQL injection lab (DVWA veya SQLi-labs)
7. Impacket ile SMB enumerate scripti
8. YARA kural yaz ve Python ile çalıştır

---

*→ Devam: [03_WEB_AND_DB.md](./03_WEB_AND_DB.md)*
