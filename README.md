<div align="center">

# Hi, I'm Jeremy 👋

**Hardware-Enthusiast · ML Developer · Open-Source Tinkerer**

<p>
  <img src="https://github.com/jeremistderechte/jeremistderechte/assets/116145963/0d11381b-6f48-4e37-bf80-eaef8e8fc83e" alt="Banner" width="100%" />
</p>

*Daily-driving Linux since early 2023 — exploring open-source software, custom firmware, and enterprise hardware.*

</div>

---

## 🚀 Featured Projects

| Project | What I Built | Focus |
| :--- | :--- | :--- |
| [**PyTorch-Kepler-Wheels**](https://github.com/jeremistderechte/PyTorch-Kepler-Wheels) | Custom-compiled **PyTorch `.whl` builds** targeting legacy Nvidia Kepler GPUs (Compute Capability 3.5, e.g., Tesla K20c / K40c), keeping older datacenter hardware usable for ML workloads after official upstream support was dropped.<br />📖 **Article:** [How to get PyTorch working on Kepler 3.5 GPUs (Medium)](https://medium.com/@jeremistderechte/how-to-get-pytorch-working-on-kepler-3-5-gpus-e-g-tesla-k40-f7275a23b186) | `PyTorch` `CUDA` `Kepler` |
| [**tesla_k20c_bios_mod**](https://github.com/jeremistderechte/tesla_k20c_bios_mod) | Custom **vBIOS modification** for the headless Nvidia Tesla K20c (GK110) to unlock graphics APIs (enabling 3D rendering & remote gaming) alongside custom clock tuning up to 970 MHz. | `vBIOS Mod` `GK110` `Hardware` |

---

## 🛠️ Tech Stack

**Languages & Frameworks**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
</p>

**Machine Learning & Data**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="MariaDB" />
</p>

**Systems & Infrastructure**
<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white" alt="Arch Linux" />
  <img src="https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox" />
  <img src="https://img.shields.io/badge/OpenWrt-00B5E2?style=for-the-badge&logo=openwrt&logoColor=white" alt="OpenWrt" />
  <img src="https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge&logo=opnsense&logoColor=white" alt="OPNsense" />
  <img src="https://img.shields.io/badge/TrueNAS-0095D5?style=for-the-badge&logo=truenas&logoColor=white" alt="TrueNAS" />
</p>

## 🖥️ Home Lab & Compute Infrastructure

| Role | System / CPU | Memory | GPU / Storage | OS |
| :--- | :--- | :--- | :--- | :--- |
| **Main Compute Rig** | AMD Ryzen 7 5700X (8C @ 3.4 GHz) | 32 GB DDR4 | RTX 3090 24 GB FE *(Gelid Pads, 36 TFLOPS)* | Ubuntu Server LTS |
| **ML & Remote Gaming Server** | Intel Xeon E5-2696 v2 (12C @ 2.5 GHz) | 128 GB DDR3 ECC | RTX 3060 12 GB + Tesla K40c *(1034 MHz)* / K20c *([BIOS Mod](https://github.com/jeremistderechte/tesla_k20c_bios_mod), 970 MHz)* | Proxmox VE |
| **24/7 Thin Client** | HP T740 · Ryzen Embedded V1756B | 32 GB DDR4 | — | Proxmox VE |
| **NAS & Media (Jellyfin)** | Intel Core i5-7500 (4C @ 3.4 GHz) | 16 GB DDR4 | 2× 16 TB RAID 1 | TrueNAS Scale |

---

## 🌐 Networking Stack

| Role | Device | Hardware / Notes | Firmware / OS |
| :--- | :--- | :--- | :--- |
| **5G Modem** | TP-Link Deco X50-5G | Primary cellular uplink | Stock |
| **Main Router** | GL.iNet Flint 2 (GL-MT6000) | Behind Deco X50-5G | OpenWrt |
| **Firewall / Lab Router** | Fujitsu Futro S920 | AMD GX-415GA · 4 GB DDR3 | OPNsense (FreeBSD) |
| **Access Point** | Xiaomi Redmi AC2100 | MediaTek MT7621 · 128 MB RAM | OpenWrt |
| **Backup / Modded LTE Router** | TP-Link Archer MR600 | Custom **UART Mod** | OpenWrt |

---

## 💻 Daily Drivers & Mobile

### Laptops
| Role | Model | CPU & GPU | RAM & Wi-Fi | OS |
| :--- | :--- | :--- | :--- | :--- |
| **Daily Driver** | ThinkPad T480s | i5-8350U (4C) | 40 GB DDR4 · Intel AX210 (Wi-Fi 6E) | Arch Linux (KDE Plasma) |
| **Mobile Workstation** | ThinkPad P53 | i7-9850H (6C) · Quadro RTX 3000 6 GB | 64 GB DDR4 · Intel AX200 (Wi-Fi 6) | Arch Linux (KDE Plasma) |
| **Best Keyboard Experience** | ThinkPad T520 | i7-2760QM (4C) · Quadro NVS 4200M | 16 GB DDR3 · AX210 Mini PCIe *(BIOS Whitelist Mod)* | Arch Linux (i3) |

### Smartphones
* **Poco X8 Pro Max** — Primary daily driver
* **Poco F6** — Secondary device
* **CMF Phone 1** — Running `/e/OS`
* **Xiaomi Mi 9T Pro (Redmi K20 Pro)** — Dev device *(TWRP · Evolution X · 90 Hz OC)*

---

## 🗄️ Hardware Vault & Enthusiast Corner

<details>
<summary><strong>🎮 GPU Collection (AMD GCN & Nvidia Compute/Gaming)</strong></summary>
<br />

| Model | Architecture | Memory Type | Memory Bandwidth |
| :--- | :--- | :--- | :--- |
| **AMD Radeon PRO VII 16 GB** | GCN 5.1 | HBM2 | 1024 GB/s |
| **Nvidia RTX 3090 24 GB** | Ampere | GDDR6X | 936.2 GB/s |
| **Nvidia Tesla P100 16 GB** | Pascal | HBM2 | 732.2 GB/s |
| **2× AMD R9 Fury 4 GB** | GCN 3.0 | HBM | 512 GB/s |
| **Nvidia RTX 3060 12 GB** | Ampere | GDDR6 | 360 GB/s |
| **Nvidia Tesla K40c 12 GB** | Kepler | GDDR5 | 288.4 GB/s |
| **AMD RX 590 8 GB** | GCN 4.0 | GDDR5 | 256 GB/s |
| **AMD FirePro S10000 6 GB** | GCN 1.0 | GDDR5 | 240 GB/s |
| **Nvidia Tesla K20c 5 GB** | Kepler | GDDR5 | 208 GB/s |

</details>

<details>
<summary><strong>🔧 Extra Systems & Tools (Gaming PC, Diagnostics & 3D Printing)</strong></summary>
<br />

* **"Gaming" PC:** Ryzen 5 3600 · 16 GB DDR4 · AMD Radeon PRO VII 16 GB *(13.1 TFLOPS)* · Arch Linux *(yes, Proton is great)*
* **Diagnostics Laptop:** ThinkPad T450s · 12 GB DDR3 · Windows 10 *(EEPROM Flashing & Car Diagnostics — the only Windows exception)*
* **3D Printer:** Creality Ender 3 V2 *(PLA & TPU)*

</details>

<details>
<summary><strong>🏆 Socket History & Personal Hardware Hall of Fame</strong></summary>
<br />

**Sockets Owned / Experienced**
* **Intel:** `LGA 775 (771 Mod ⭐)` · `1366` · `1156` · `1155` · `1150` · `1151 (v1 & v2)` · `2011`
* **AMD:** `AM2 (+)` · `AM3 (+)` · `AM4 ⭐`

**Best Hardware Ever Built *(Personal Picks)***
* AMD Radeon HD 7970
* AMD Radeon R9 290(X)
* AMD Radeon VII
* Intel Core 2 Quad Q6600

</details>

<details>
<summary><strong>📸 Kepler Modding Showcase (Custom BIOS, PyTorch & Remote Gaming)</strong></summary>
<br />

Flashing a [custom vBIOS onto the Tesla K20c](https://github.com/jeremistderechte/tesla_k20c_bios_mod) to unlock graphics APIs ([YouTube Demo](https://youtu.be/Yx7tkJtUpDI?si=lIR_cu1gvEyhPBm8)) and keeping Kepler GPUs alive for ML via [custom-built PyTorch wheels](https://github.com/jeremistderechte/PyTorch-Kepler-Wheels).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/jeremistderechte/jeremistderechte/assets/116145963/5d90b45c-c17a-461b-afc7-98b51127d581" alt="Kepler Collection" width="320" /><br />
      <sub><b>Old Kepler Collection</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/jeremistderechte/jeremistderechte/assets/116145963/9e357ee3-e068-413c-aa78-d205ea54963f" alt="Remote Gaming on Tesla K20c" width="320" /><br />
      <sub><b>Remote Gaming on Tesla K20c (Unlocked Graphics APIs)</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/jeremistderechte/jeremistderechte/assets/116145963/23388cea-c7fb-423a-9d46-ca398dd76fb0" alt="GK110 Tesla K20c" width="320" /><br />
      <sub><b>GK110 — Tesla K20c</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/jeremistderechte/jeremistderechte/assets/116145963/bef128a0-0434-4ceb-a4b6-921107abc26c" alt="GK110/GK180 Tesla K40c" width="320" /><br />
      <sub><b>GK110 (GK180) — Tesla K40c</b></sub>
    </td>
  </tr>
</table>

</details>

---

<p align="center">
  <sub>AMD GCN was a legendary architecture &lt;3 · 3dfx &lt;3</sub>
</p>
