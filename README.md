<p align="center">
  <img src="assets/banner.svg" alt="Pitoresk Banner" width="100%" />
</p>

<p align="center">
  <a href="https://pitoresk.dev">
    <img src="https://img.shields.io/badge/Website-pitoresk.dev-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="pitoresk.dev" />
  </a>
  <a href="https://github.com/pitoreesk?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-Open%20Source-6366F1?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
  <img src="https://img.shields.io/github/followers/pitoreesk?style=for-the-badge&color=10B981&labelColor=0F172A" alt="Followers" />
</p>

---

### Hakkımda · About

Merhaba, ben **Pitoresk**. Düşük seviyeli oyun sunucusu mimarileri, ağ protokolü tersine mühendisliği, NAT/UDP relay çözümleri, Windows istemci araçları ve VDS/altyapı otomasyonu üzerine açık kaynak projeler geliştiriyorum.

> *Building open-source game server stacks, wire-level network protocol documentation, zero-dependency Windows launchers, and automated VDS/PostgreSQL deployments.*

- **Odak Alanları:** Go ile çok oyunculu oyun sunucuları · İkili ağ protokolleri & kriptografi · PostgreSQL 17 şema/migrasyon tasarımı · C# masaüstü araçları · Windows Server & IIS otomasyonu
- **Web Sitesi:** [pitoresk.dev](https://pitoresk.dev)

---

### Öne Çıkan Açık Kaynak Ekosistemi · WolfTeam Open-Source Suite

| Proje | Teknoloji | Açıklama |
|---|---|---|
| **[`WolfTeam2013-Server`](https://github.com/pitoreesk/WolfTeam2013-Server)** | `Go 1.25` · `PostgreSQL 17` · `Docker` | **2013 TR** ve **Eylül 2012 TR** istemcilerini tek çekirdekte destekleyen açık kaynak sunucu yığını, 48 SQL migrasyonu ve Türkçe kurulum rehberi. |
| **[`WolfTeam2016-Server`](https://github.com/pitoreesk/WolfTeam2016-Server)** | `Go 1.25` · `PostgreSQL 17` · `IIS` | **2016 TR** oyun sunucusu (`wtserver`), yönetim & canlı telemetri paneli (`wtpanel`), oyuncu web portalı (`wtsite`), 39 SQL migrasyonu ve tek komutluk VDS kurulumu. |
| **[`WolfTeam-Universal-Launcher`](https://github.com/pitoreesk/WolfTeam-Universal-Launcher)** | `C#` · `.NET 4.x` · `WinForms` | Visual Studio gerektirmeden derlenen; **2012 / 2013 / 2016 TR** tek arayüzlü başlatıcı (Avital HTTP `206`, Loopback Broker Relay, `/register` ve canlı oyuncu sayacı). |
| **[`WolfTeam-Protocol-Docs`](https://github.com/pitoreesk/WolfTeam-Protocol-Docs)** | `Markdown` · `Python` · `Mermaid` | Modifiye Blowfish, dinamik AES-128-ECB, Blowfish UDP, LithTech `0x0000FFCC` bit akışı, oda bazlı NAT Relay, opcode kataloğu ve `.dat` ikili format referansı. |

---

### Ekosistem Mimarisi

```mermaid
flowchart LR
    U["WolfTeam-Universal-Launcher (C# WinForms)"] -->|"2012 / 2013 TR"| S13["WolfTeam2013-Server (Go + PostgreSQL 17)"]
    U -->|"2016 TR (NyxLauncher / Telemetri)"| S16["WolfTeam2016-Server (Game + Panel + Web)"]
    Docs["WolfTeam-Protocol-Docs (Wire Spec & Crypto)"] -.->|"Protokol & .dat Referansı"| S13
    Docs -.->|"Protokol & .dat Referansı"| S16
    Docs -.->|"Avital / Loopback / fetch.dll"| U
```

---

### Teknoloji Yığını · Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/PostgreSQL%2017-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Windows%20Server-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
</p>

---

<p align="center">
  <sub>© 2026 <a href="https://pitoresk.dev">Pitoresk</a> · Tüm projeler açık kaynak ve MIT Lisansı ile paylaşılmaktadır.</sub>
</p>
