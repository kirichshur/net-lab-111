# ROADMAP — программа обучения кибербезопасности

Версия: 1.2  
Основа: исходная программа пользователя.  
Правило: структура и темы сохраняются. Детализация Middle и Senior предварительная и уточняется до начала соответствующего уровня, без самовольного удаления уже согласованных направлений.

Подробная поуровневая декомпозиция тем Junior находится в [docs/TOPIC_CATALOG.md](TOPIC_CATALOG.md). ROADMAP сохраняет общую последовательность и состав программы; TOPIC_CATALOG раскрывает темы внутри подмодулей, а COURSE_STATE хранит их статусы.\n\n## Общая структура

- **Foundation** — фундаментальные основы.
- **Junior** — сети, Linux, веб-безопасность, инструменты, криптография, уязвимости и OSINT.
- **Middle** — Active Directory, методологии пентеста, SOC, форензика, анализ вредоносного ПО, AppSec и Threat Modeling.
- **Senior** — Red/Blue/Purple Team, бинарный анализ, DFIR, архитектура безопасности, GRC и профессиональное развитие.

Основные сквозные направления:
- Cybersecurity Enterprise Lab — развитие вымышленной корпоративной инфраструктуры.
- Recon Toolkit — модульный Python-проект, развиваемый после соответствующих учебных подмодулей.

---

# Foundation — фундамент

## 0.1. Как работает интернет
Базовое понимание устройства интернета, взаимодействия устройств и передачи данных.

## 0.2. Linux для практиков
Начальное знакомство с Linux и базовой работой в командной строке.

## 0.3. Windows изнутри
Начальное понимание Windows, операционной системы и её основных компонентов.

## 0.4. Основы веба
- Request / Response.
- HTTP-методы.
- HTTP-коды состояния.
- Cookies.
- Headers.

## 0.5. Ландшафт кибербезопасности
- Основные направления и роли в кибербезопасности.
- Анализ вакансий.
- Разбор инцидента.

Статус этого блока ведётся в `COURSE_STATE.md`; незавершённые задания не теряются.

## 0.6. Основы Python
Базовые знания Python и практические упражнения. Конкретные оставшиеся задания фиксируются в состоянии курса.

---

# Junior — уровень 1

## 1.1. Сети глубже

### 1.1.1. IP-адресация и маски
- Двоичное представление IPv4.
- Перевод между двоичной и десятичной системами.
- Сетевые маски.
- CIDR.
- Расчёт диапазонов адресов вручную.
- Network Address.
- Broadcast Address.
- Host Range.
- Приватные диапазоны.
- Классификация адресов.
- Побитовые операции.
- Принадлежность адреса подсети.

### 1.1.2. NAT и маршрутизация
- Таблица маршрутизации.
- Default Gateway.
- Hop.
- ARP.
- ICMP.
- ping.
- tracert / traceroute.
- route print.
- Статическая и динамическая маршрутизация.
- NAT.
- PAT.
- SNAT и DNAT.
- Принцип выбора маршрута.
- Longest Prefix Match.

### 1.1.3. Модели OSI и TCP/IP, основы Wireshark

**Модели сетевого взаимодействия**
- Назначение сетевых моделей и принципы многоуровневой архитектуры.
- OSI (Open Systems Interconnection): все 7 уровней, их функции, взаимодействие и примеры протоколов/технологий.
- TCP/IP: уровни модели, назначение и соответствующие протоколы.
- Сравнение OSI и TCP/IP: различия, сходства и сопоставление уровней.
- Инкапсуляция и декапсуляция данных.
- PDU (Protocol Data Unit): данные, сегмент/датаграмма, пакет, кадр и биты; где и в каком контексте используются эти названия.
- Адресация и идентификаторы на разных уровнях: MAC-адрес, IP-адрес, TCP/UDP-порт.
- Практические примеры прохождения данных через уровни при сетевом обмене.
- Диагностика сетевых проблем с использованием уровневого подхода.

**Wireshark**
- Установка и интерфейс.
- Capture.
- Capture Filters.
- Display Filters.
- Ethernet Frame.
- IP Packet.
- TCP/UDP Segment.
- Разбор заголовков и соотнесение наблюдаемых полей с уровнями OSI и TCP/IP.
- Анализ сетевого трафика.

### 1.1.4. TCP изнутри
- TCP.
- Three-Way Handshake.
- SYN, ACK, FIN, RST, PSH, URG.
- Sequence Number.
- Acknowledgment Number.
- TCP Window.
- Flow Control.
- Congestion Control.
- Retransmission.
- Connection Termination.
- TCP в Wireshark.

### 1.1.5. DNS в трафике
- DNS Architecture.
- Recursive и Iterative Queries.
- DNS Resolver.
- Root Servers.
- TLD.
- Authoritative DNS.
- A, AAAA, CNAME, MX, NS, TXT, PTR, SOA.
- TTL.
- DNS Cache.
- DNS over HTTPS / TLS на концептуальном уровне.
- Анализ DNS в Wireshark.

### 1.1.6. DHCP
- DHCP Architecture.
- DHCP Client / Server.
- DORA: Discover, Offer, Request, Acknowledge.
- Lease.
- Renewal.
- DHCP Options.
- DHCP Relay.
- Анализ DHCP в Wireshark.

### 1.1.7. HTTP в трафике
- HTTP Architecture.
- HTTP/1.1.
- HTTP/2.
- Основы HTTP/3.
- Request и Response.
- Headers.
- Methods.
- Status Codes.
- Cookies.
- Sessions.
- TLS.
- TLS Handshake.
- SNI.
- ALPN.
- Анализ незашифрованного и зашифрованного трафика.

### 1.1.8. Итоговая лабораторная
Самостоятельный захват и анализ сценария открытия сайта:

DNS → ARP (если необходим) → маршрутизация → TCP → TLS → HTTP.

## 1.2. Linux углублённо

### 1.2.1. Права и владельцы
- rwx.
- chmod.
- chown.
- umask.
- SUID.
- SGID.
- Sticky Bit.
- ACL.

### 1.2.2. sudo и привилегии
- sudo.
- su.
- sudo -i.
- sudoers.
- visudo.
- Privilege Escalation.
- Least Privilege.
- Ошибки конфигурации.

### 1.2.3. Службы и процессы
- Process.
- PID / PPID.
- systemd.
- Unit Files.
- systemctl.
- nice / renice.
- Signals.
- Background / Foreground Jobs.
- Daemons.

### 1.2.4. Файловая система
- Linux Filesystem Hierarchy.
- Mounting.
- Partitions.
- Filesystems.
- Inode.
- Hard Links.
- Symbolic Links.
- EXT4.
- /proc.
- /sys.
- /dev.

### 1.2.5. Логи Linux
- /var/log.
- journald.
- rsyslog.
- syslog.
- Log Rotation.
- Анализ событий.
- Поиск признаков компрометации.

### 1.2.6. Пользователи и аутентификация
- /etc/passwd.
- /etc/shadow.
- /etc/group.
- SSH.
- SSH Keys.
- sshd_config.
- PAM.
- Authentication.
- Authorization.

### 1.2.7. Сеть в Linux
- ip.
- ss.
- netstat.
- Routing.
- Interfaces.
- ufw.
- iptables.
- nftables.
- Tunnels.

### 1.2.8. Bash
- Variables.
- Conditions.
- Loops.
- Functions.
- Exit Codes.
- Pipes.
- Redirection.
- Error Handling.
- Logging.

### 1.2.9. Признаки компрометации
- Cron.
- Suspicious Processes.
- Modified Binaries.
- Persistence.
- SSH Artifacts.
- Bash History.
- Необычные сетевые соединения.
- Анализ системных событий.

### 1.2.10. Итоговая лабораторная
«Найди следы взлома».

## 1.3. OWASP Top 10

Каждую уязвимость изучать отдельно: теория, причины, уязвимый пример, механизм эксплуатации в безопасной лаборатории, последствия, обнаружение, защита, практическая работа и контрольные вопросы.

### 1.3.1. SQL Injection
- Classic SQLi.
- UNION-based.
- Error-based.
- Blind SQLi.
- Boolean-based.
- Time-based.
- sqlmap.

### 1.3.2. Broken Access Control
- IDOR.
- BOLA.
- Authorization Bypass.
- Direct Object Reference.

### 1.3.3. XSS
- Reflected.
- Stored.
- DOM-based.
- CSP.
- HttpOnly.
- Session Security.

### 1.3.4. SSRF
- Server-side Requests.
- Internal Services.
- Cloud Metadata.
- Защита исходящих запросов.

### 1.3.5. File Upload и Path Traversal
- Upload Validation.
- MIME.
- Extensions.
- Path Traversal.
- Безопасная обработка файлов.

### 1.3.6. Authentication Failures
- Password Security.
- Brute Force.
- Rate Limiting.
- Session Management.
- MFA.

### 1.3.7. Insecure Deserialization и SSTI

### 1.3.8. Security Misconfiguration
- Default Credentials.
- Debug Mode.
- Verbose Errors.
- Exposed Admin Interfaces.

### 1.3.9. Vulnerable and Outdated Components
- Dependency Management.
- Version Detection.
- Public Exploits.
- Patch Management.

### 1.3.10. Итоговая лабораторная
Комплексное исследование учебного веб-приложения с оформлением отчёта.

## 1.4. Первые инструменты

### 1.4.1. nmap
- SYN Scan.
- Connect Scan.
- UDP Scan.
- NSE.
- Service Detection.
- OS Detection.

### 1.4.2. Burp Suite
- Proxy.
- Repeater.
- Intruder.
- HTTP History.
- Interception.

### 1.4.3. ffuf / gobuster
- Directory Enumeration.
- VHost Enumeration.
- Parameter Discovery.

### 1.4.4. sqlmap
- Detection.
- Testing.
- Database Enumeration.
- Только учебные цели.

### 1.4.5. Metasploit
- Architecture.
- Modules.
- Exploits.
- Payloads.
- msfvenom.
- Sessions.

### 1.4.6. Итоговая лабораторная
Разведка → обнаружение → проверка → эксплуатация → анализ результата на CTF-машине.

## 1.5. Криптография

### 1.5.1. Симметричное шифрование
- AES.
- CBC.
- GCM.
- ECB.
- IV.
- Nonce.
- Padding.

### 1.5.2. Асимметричное шифрование
- RSA.
- Key Exchange.
- Hybrid Encryption.
- Diffie-Hellman.
- Elliptic Curve Cryptography на необходимом уровне.

### 1.5.3. Хеширование
- MD5.
- SHA.
- Salt.
- bcrypt.
- scrypt.
- Argon2.
- Password Hashing.

### 1.5.4. HMAC и цифровые подписи
- Integrity.
- Authentication.
- Digital Signatures.
- Length Extension.

### 1.5.5. TLS
- Handshake.
- Versions.
- Certificates.
- Trust Chains.
- Cipher Suites.

### 1.5.6. PKI
- CA.
- Certificate Lifecycle.
- Revocation.
- CRL.
- OCSP.
- Let's Encrypt.
- Self-Signed Certificates.

### 1.5.7. Типичные ошибки криптографии
- Weak Keys.
- Deprecated Algorithms.
- Downgrade Attacks.
- Bad Randomness.
- Configuration Errors.

### 1.5.8. Практика
Wireshark, OpenSSL, анализ TLS-сессий и конфигураций.

## 1.6. Уязвимости как система

### 1.6.1. CVE
- Идентификаторы.
- CNA.
- Описание.
- References.

### 1.6.2. CVSS
- Base Metrics.
- Temporal Metrics.
- Environmental Metrics.
- CVSS Vector.
- Интерпретация оценок.

### 1.6.3. Происхождение уязвимостей
- Memory Bugs.
- Logic Bugs.
- Input Validation.
- Authentication Errors.
- Race Conditions.

### 1.6.4. Публичные эксплойты
- Exploit-DB.
- GitHub PoC.
- Чтение кода.
- Проверка применимости.
- Анализ риска запуска.

### 1.6.5. Patch Management
- Vulnerability Lifecycle.
- Prioritization.
- Patch Verification.
- Release Management.

### 1.6.6. Практика
Анализ трёх реальных CVE: сетевой, веб- и операционной системы. Реальные CVE изучаются как опубликованные сведения; тестирование проводится только в безопасной учебной среде.

## 1.7. OSINT

### 1.7.1. Методология
- OSINT.
- Scope.
- Ethics.
- Legality.
- Documentation.

### 1.7.2. Поиск по человеку
- Открытые источники.
- Поисковые операторы.
- Социальные сети.
- Защита персональных данных.

### 1.7.3. Поиск по компании
- Domains.
- Employees.
- Public Documents.
- Code Repositories.
- Exposure.

### 1.7.4. Инструменты
- theHarvester.
- Amass.
- Shodan.
- Google Dorks.

### 1.7.5. Геолокация и изображения
- Metadata.
- EXIF.
- Geolocation.
- Open Maps.

### 1.7.6. Итоговая лабораторная
OSINT-профиль вымышленной учебной компании.

---

# Middle — уровень 2

Детализация подмодулей уточняется до начала уровня. Направления и перечисленные темы сохраняются.

## 2.1. Active Directory
Около 8 подмодулей:
- Domain Architecture.
- Users and Groups.
- Kerberos.
- LDAP.
- Group Policy.
- Attack Paths.
- BloodHound.
- Detection and Defense.

## 2.2. Методологии пентеста
Около 5–6 подмодулей:
- PTES.
- MITRE ATT&CK.
- Scope.
- Rules of Engagement.
- Reconnaissance.
- Exploitation.
- Reporting.

## 2.3. SOC
Около 6–7 подмодулей:
- SIEM.
- Splunk.
- ELK.
- Log Collection.
- Alert Triage.
- Incident Response.
- Playbooks.
- Case Management.

## 2.4. Форензика
Около 6 подмодулей:
- Disk Imaging.
- Windows Artifacts.
- Linux Artifacts.
- Timeline Analysis.
- Memory Forensics.
- Evidence Handling.

## 2.5. Malware Analysis
Около 6 подмодулей:
- Static Analysis.
- Dynamic Analysis.
- Sandboxes.
- Debugging.
- Obfuscation.
- Malware Behavior.

## 2.6. AppSec
Около 6 подмодулей:
- Secure SDLC.
- SAST.
- DAST.
- SCA.
- Containers.
- Cloud Security.

## 2.7. Threat Modeling
Около 4 подмодулей:
- STRIDE.
- Attack Trees.
- Cyber Kill Chain.
- Threat Analysis.

---

# Senior — уровень 3

Предварительная программа; детализировать до начала уровня.

## 3.1. Red Team / Blue Team / Purple Team
5 подмодулей.

## 3.2. Бинарный анализ
8 подмодулей. Темы:
- x64 Assembly.
- Memory.
- Debugging.
- Reverse Engineering.
- Exploit Development.
- Binary Mitigations.

## 3.3. DFIR
6 подмодулей:
- Incident Handling.
- Evidence Collection.
- Investigation.
- Timeline.
- Root Cause.
- Reporting.

## 3.4. Архитектура безопасности
5 подмодулей:
- Zero Trust.
- Network Segmentation.
- IAM.
- Security Architecture.
- Defense in Depth.

## 3.5. GRC
3 подмодуля:
- Governance.
- Risk Management.
- Compliance.

## 3.6. Карьера
5 подмодулей:
- Portfolio.
- CTF.
- Certifications.
- Technical Interviews.
- Career Development.

---

# Recon Toolkit — инженерная дорожная карта

Проект развивается по правилу: сначала закрыть учебный подмодуль, затем реализовать соответствующий шаг.

- **1.1.1:** Git-репозиторий, структура проекта, модуль IP-адресов и подсетей, использование результата упражнения 6.
- **1.1.2–1.1.3:** сокеты, обнаружение активных хостов, сканирование портов, базовая сетевая диагностика.
- **1.2:** анализ Linux-логов, основы Git, структурирование проекта.
- **1.3:** анализ веб-приложений, HTTP-заголовки, формы, безопасные базовые проверки.
- **1.4:** Mini-nmap, Mini-dirbrute.
- **1.5:** модуль хеширования, проверка паролей по словарю в локальной учебной среде.
- **1.6:** получение версий сервисов, сверка с CVE, формирование отчёта.
- **1.7:** DNS-анализ, сбор информации о домене, поиск поддоменов в разрешённом scope.

Целевые свойства итоговой версии:
- единое CLI-меню;
- модульная архитектура;
- обработка ошибок;
- логирование;
- конфигурация;
- README и документация;
- тесты;
- GitHub-репозиторий.

---

## Сквозная методика и развитие проектов

Методика проведения занятий и диагностики описана в `TEACHING_METHODOLOGY.md`. Развитие общей инфраструктуры описано в `ENTERPRISE_LAB.md`. Эти механизмы накладываются на существующую программу и **не меняют порядок подмодулей**.

- Теория является основной частью занятия; практическое закрепление проводится в конце законченного тематического блока или занятия после объяснения необходимых механизмов. Общие проверки по нескольким ранее пройденным темам проводятся периодически, а не на каждом занятии.
- В начале подходящего занятия проводится короткое извлечение из памяти по ранее изученному материалу; после закрытия подмодуля сохраняется интервальное повторение.
- По мере готовности тем добавляются диагностические сценарии от задач с опорой до самостоятельного анализа новых ситуаций.
- Cybersecurity Enterprise Lab развивается поэтапно и только после изучения необходимых знаний.
- Подходящие результаты оформляются в технические артефакты для портфолио. Recon Toolkit остаётся отдельным инженерным проектом и развивается по своей дорожной карте.
- Теория, практика, диагностика, самостоятельность и закрепление отслеживаются раздельно. Это дополнительная аналитика, а не новые критерии или пороги закрытия.

### Связь развития лаборатории с программой

| Этап программы | Направление развития Enterprise Lab |
|---|---|
| Foundation | Границы, безопасная среда, базовые узлы и схема |
| Junior 1.1 | Сетевые сегменты, маршрутизация, Firewall и анализ трафика |
| Junior 1.2 | Linux-серверы, службы, права и журналы |
| Junior 1.3–1.4 | Изолированное веб-приложение и тестовая зона |
| Junior 1.5–1.7 | TLS, инвентарь уязвимостей, ограниченный OSINT-сценарий |
| Middle | Active Directory, SOC, форензика, AppSec и Threat Modeling |
| Senior | Red/Blue/Purple Team, DFIR, архитектура и GRC |

Это ориентиры развития проекта, а не дополнительные подмодули. Реализация зависит от содержания текущей темы и подтверждённых возможностей лабораторной среды.

---

# Сквозные правила программы

- Каждый подмодуль должен иметь теоретическую, практическую и аналитическую составляющие.
- Практика проводится в разрешённой среде.
- Учебные адреса, сети, домены, конфигурации и данные вымышленные.
- Критерии закрытия подмодуля определены в `MASTER_PROMPT.md`.
- Текущий статус не хранится в дорожной карте — он находится в `COURSE_STATE.md`.
