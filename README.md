# Привет, я Артём Куценко (`TemaKutsenko`) 👋

**Network & Infrastructure Engineer | Air-Gapped Systems, Linux Automation, Blue Team & Go**

Проектирую отказоустойчивую сетевую инфраструктуру, строю защищённые изолированные контуры (**Air-Gapped Enterprise**), автоматизирую администрирование Linux/Windows-парков и пишу прикладные инструменты для сетевых инженеров на **Go**.

[**База знаний и инженерные заметки (Digital Garden)**](https://temakutsenko.github.io/)

[**Интерактивная доска прогресса (2027 Roadmap)**](https://github.com/users/TemaKutsenko/projects/1)

---

### 🛠 Технологический стек и компетенции

![Linux](https://img.shields.io/badge/Linux-Astra%20%7C%20Debian%20%7C%20Ubuntu-FCC624?style=flat-square&logo=linux&logoColor=black)
![Go](https://img.shields.io/badge/Go-NetOps%20%26%20Syslog-00ADD8?style=flat-square&logo=go&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-VLAN%20%7C%20SPAN%20%7C%20Port%20Security%20%7C%20VPN-0052CC?style=flat-square)
![Security](https://img.shields.io/badge/Blue%20Team-Suricata%20%7C%20OpenCanary%20%7C%20Nmap-D92B2B?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-Ansible%20%7C%20Bash%20%7C%20Nginx-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Containers](https://img.shields.io/badge/Containers-Podman%20%7C%20Docker-892CA0?style=flat-square&logo=podman&logoColor=white)


* **Сетевая инженерия и периметр:** сегментация (VLAN, ACL), зеркалирование трафика (SPAN/Mirror), защита уровня L2/L3 (Port Security, DHCP Snooping, Static ARP), диагностика (`tcpdump`, `mtr`, `iperf3`, `ethtool`).
* **Инфраструктура и виртуализация:** построение отказоустойчивых сервисов без выхода в интернет (Air-Gapped), Hyper-V, Nginx (обратный прокси, шейпинг трафика), PostgreSQL, Samba AD DC, Podman/Docker.
* **Информационная безопасность (Blue Team):** сетевой аудит, обнаружение вторжений (Suricata), сетевые ловушки (OpenCanary), контроль целостности, DLP-механики и потоковый антивирусный контроль (ICAP).
* **Разработка и автоматизация:** утилиты на Go (сбор логов, резервное копирование конфигураций, встроенные TFTP/UART-модули), Ansible, Bash.

---

### 📂 Инженерное портфолио и дорожная карта (2027)

Мои проекты охватывают все уровни инфраструктуры — от физического уровня (L1/UART) и сетевой безопасности до корпоративных облачных платформ.

#### 1. Прикладные инструменты на Go (В работе и развитии)

| Проект | Описание | Статус |
| :--- | :--- | :--- |
| **[SyslogServer](https://github.com/TemaKutsenko/SyslogServer)** | Серверный коллектор системных журналов (Syslog) и маршрутизатор алертов с фильтрацией событий от сетевого оборудования и систем безопасности. | 🟢 Базовая версия готова |
| **[network-collector-desktop](https://github.com/TemaKutsenko/network-collector-desktop)** | Десктоп-инструмент на Go для централизованного сбора логов, опроса сетевых устройств и резервного копирования конфигураций. | 🟡 В активной разработке (релиз в 2027) |

#### 2. Архитектурные и инфраструктурные кейсы (План внедрения на 2027 год)

| Проект | Направление | Ключевая идея и стек | Статус |
| :--- | :--- | :--- | :--- |
| **[Enterprise-Network-Perimeter-Backup-Compliance-Control-System](https://github.com/TemaKutsenko/Enterprise-Network-Perimeter-Backup-Compliance-Control-System)** | **Network Security** | Единый «источник правды» (Source of Truth), система автоматического версионирования конфигураций (Git), многоуровневого Compliance-аудита (12 рубежей L2/L3 защиты) и контроля периметра ЛВС для парка из 500+ сетевых устройств (Eltex, D-Link) на базе стандартного стека Linux. | 🟡 Старт внедрения: Q3 2027 |
| **[airgap-enterprise-cloud](https://github.com/TemaKutsenko/airgap-enterprise-cloud)** | **Cloud / SaaS + PaaS** | Защищённое гибридное облако в изолированном контуре на 7 500–10 000 пользователей без коммерческих лицензий (Astra Linux SE, Nextcloud, Collabora, PostgreSQL, офлайн OCR/Whisper, ICAP). | 🟡 Старт внедрения: Q2 2027 |
| **[zero-cost-windows-nac-iam](https://github.com/TemaKutsenko/zero-cost-windows-nac-iam)** | **IAM & NAC** | Единая система аутентификации и контроля доступа для парка Windows Pro и Home без лицензий Windows Server (Ubuntu, Samba AD DC, Cockpit, pGina LDAP, Port Security + Static ARP). | 🔵 Проектирование |
| **[linux-fleet-airgap-migrator](https://github.com/TemaKutsenko/linux-fleet-airgap-migrator)** | **NetOps / Automation** | Отказоустойчивый конвейер миграции парка Linux-станций через узкие каналы связи (Ansible state-машина, шейпинг Nginx `limit_rate`, `fly-dialog`, `rtcwake`). | 🟡 Старт внедрения: Q2 2027 |

---

### 🎯 Текущий фокус (Q1 2027)

* **Network Security:** Подготовка к развёртыванию изолированного узла сетевого аудита (`Suricata` + `OpenCanary` + `Nmap`) в связке с [`SyslogServer`](https://github.com/TemaKutsenko/SyslogServer).
* **Go Tooling:** развитие [`network-collector-desktop`](https://github.com/TemaKutsenko/network-collector-desktop) для автоматизации сбора логов и бэкапов сетевого оборудования.
* **Knowledge Base:** публикация технических заметок и схем в [цифровом саду](https://temakutsenko.github.io/).

