<p align="center">
  <img src="assets/banner.svg" alt="pitoresk" width="100%" />
</p>

<p align="center">
  <a href="https://pitoresk.dev">
    <img src="https://img.shields.io/badge/pitoresk.dev-1A0E33?style=flat-square&logo=googlechrome&logoColor=C084FC" alt="pitoresk.dev" />
  </a>
  <a href="https://github.com/pitoreesk?tab=repositories">
    <img src="https://img.shields.io/badge/open%20source-4C1D95?style=flat-square&logo=github&logoColor=F5F3FF" alt="Repositories" />
  </a>
  <img src="https://img.shields.io/github/followers/pitoreesk?style=flat-square&color=6D28D9&labelColor=1A0E33" alt="Followers" />
</p>

---

### Hakkımda

Merhaba, ben **Pitoresk**. Oyun sunucusu mimarileri, ikili ağ protokolü tersine mühendisliği, NAT/UDP relay çözümleri ve Windows VDS otomasyonu üzerine açık kaynak projeler geliştiriyorum.

---

### Açık Kaynak Projeler

| Proje | Yığın | Açıklama |
|---|---|---|
| **[`WolfTeam2013-Server`](https://github.com/pitoreesk/WolfTeam2013-Server)** | `Go` · `PostgreSQL 17` · `Docker` | **2013 TR** ve **Eylül 2012 TR** istemcilerini tek çekirdekte destekleyen özel sunucu yığını ve 48 SQL migrasyonu. |
| **[`WolfTeam2016-Server`](https://github.com/pitoreesk/WolfTeam2016-Server)** | `Go` · `PostgreSQL 17` · `IIS` | **2016 TR** oyun sunucusu (`wtserver`), yönetim paneli (`wtpanel`), oyuncu web portalı (`wtsite`) ve 39 SQL migrasyonu. |
| **[`WolfTeam-Universal-Launcher`](https://github.com/pitoreesk/WolfTeam-Universal-Launcher)** | `C#` · `.NET 4.x` · `WinForms` | **2012 / 2013 / 2016 TR** tek arayüzlü başlatıcı (Avital HTTP `206`, Loopback Broker Relay, `/register` ve canlı oyuncu sayacı). |
| **[`WolfTeam-Dat-Editor`](https://github.com/pitoreesk/WolfTeam-Dat-Editor)** | `C#` · `.NET 4.x` · `CLI` | `shopdata.dat` (`326`/`350` B) ve `setitemdata.dat` (`140` B) için kayıpsız görsel/CLI katalog düzenleyici ve CSV/JSON aktarıcı. |
| **[`WolfTeam-Protocol-Docs`](https://github.com/pitoreesk/WolfTeam-Protocol-Docs)** | `Markdown` · `Python` | Modifiye Blowfish, dinamik AES-128-ECB, Blowfish UDP, LithTech `0x0000FFCC`, oda bazlı NAT Relay ve `.dat` katalog spesifikasyonları. |

---

### Ekosistem

```mermaid
flowchart LR
    U["WolfTeam-Universal-Launcher"] -->|"2012 / 2013 TR"| S13["WolfTeam2013-Server"]
    U -->|"2016 TR"| S16["WolfTeam2016-Server"]
    Docs["WolfTeam-Protocol-Docs"] -.->|"Wire & .dat Spec"| S13
    Docs -.->|"Wire & .dat Spec"| S16
    Docs -.->|"Avital / Loopback / fetch.dll"| U
```

---

### Teknoloji Yığını

<p align="left">
  <img src="https://img.shields.io/badge/Go-1A0E33?style=flat-square&logo=go&logoColor=C084FC" alt="Go" />
  <img src="https://img.shields.io/badge/C%23-1A0E33?style=flat-square&logo=csharp&logoColor=C084FC" alt="C#" />
  <img src="https://img.shields.io/badge/PostgreSQL%2017-1A0E33?style=flat-square&logo=postgresql&logoColor=C084FC" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PowerShell-1A0E33?style=flat-square&logo=powershell&logoColor=C084FC" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Python-1A0E33?style=flat-square&logo=python&logoColor=C084FC" alt="Python" />
  <img src="https://img.shields.io/badge/Docker-1A0E33?style=flat-square&logo=docker&logoColor=C084FC" alt="Docker" />
  <img src="https://img.shields.io/badge/Windows%20Server-1A0E33?style=flat-square&logo=windows&logoColor=C084FC" alt="Windows Server" />
</p>

---

<p align="center">
  <sub><a href="https://pitoresk.dev">pitoresk.dev</a> · MIT License</sub>
</p>
