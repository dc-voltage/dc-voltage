> [!CAUTION]
> **IMPORTANT DISCLAIMER**
> 
> This repository and its linked content are strictly for educational and research purposes. We do not support, promote, or encourage any illegal activities or Terms of Service violations. Modifying your ODU/IDU devices or firmware carries inherent risks, including voiding your warranty or permanently bricking your device. Proceed entirely at your own risk. The devices used for this research were obtained from the second-hand/scrap market and are not associated with any active official ISP subscription. We strongly discourage anyone from retaining or modifying equipment that is still under an active service agreement.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,4,6&height=200&section=header&text=⚡%20DC%20VOLTAGE%20⚡&fontSize=50&fontAlignY=36&desc=Telecom%20Security%20%7C%205G%20Modem%20R%26D%20%7C%20Android%20TV%20STB%20%7C%20Kernel%20Dev&descAlignY=58&descSize=17&fontColor=ffffff" width="100%" alt="DC VOLTAGE Banner" />

[![GitHub Views](https://komarev.com/ghpvc/?username=dc-voltage&color=00f2fe&style=for-the-badge&label=PROFILE+VIEWS)](https://github.com/dc-voltage)
[![Followers](https://img.shields.io/github/followers/dc-voltage?style=for-the-badge&color=4facfe&logo=github)](https://github.com/dc-voltage)
[![Research Status](https://img.shields.io/badge/SECURITY%20LAB-ACTIVE%20RESEARCH-00F2FE?style=for-the-badge&logo=target&logoColor=black)](https://github.com/dc-voltage)

<br/>

<a href="https://github.com/dc-voltage">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=20&duration=3000&pause=1000&color=00F2FE&center=true&vCenter=true&width=620&lines=⚡+DC+VOLTAGE+|+Hardware+%26+Telecom+Reverse+Engineer;🔓+TR-069+CWMP+Remote+ACS+Provisioning+Specialist;📺+Amlogic+ARMv8+%26+Android+TV+%2F+STB+Security;🛰️+5G+FWA+CPE+%26+Qualcomm+Baseband+Research;⚡+Custom+Linux+%26+Android+Kernel+Developer" alt="Typing SVG" />
</a>

```text
======================================================
  ___   ___    __   __ ___  _   _____  _    ____ _____ 
 |   \ / __|   \ \ / // _ \| | |_   _/ _\  / ___| ____|
 | |) | (__     \ V /| (_) | |___| |/ _ \ | | _ | _|   
 |___/ \___|     \_/  \___/|_____|_/_/ \_\ \____|_____|
======================================================
 🔓 CPE Unlocking • 5G R&D • STB Security • Kernels ⚡
```

</div>

---

### 🔥 **Highlighted Research Repositories**

| Repository | Focus & Technical Highlights | Category | Status |
| :--- | :--- | :--- | :--- |
| 🛰️ **[airtel-nokia-311nk](https://github.com/dc-voltage/airtel-nokia-311nk)** | **Nokia FastMile 5G Outdoor CPE (AOD311NK / Airtel AirFiber) Master Toolkit**: Zero-config auto-serial login exploit, **5G SA Band n78 (3.5GHz) lock**, multi-carrier APN switcher (Jio/BSNL/Vi), live RF telemetry, and standalone tamper-proof binary. | `5G CPE & Baseband R&D` | `🔥 NEW FLAGSHIP TOOLKIT` |
| 📺 **[JMSD200A-hide-powerfull-fichers](https://github.com/dc-voltage/JMSD200A-hide-powerfull-fichers)** | **Jio STB (JMSD200A) TeleOS Full Unlocking & Hidden Features Bible**: TR-069 watchdog neutralization, unhiding Stock Android TV settings, **Marantz SR7009 Audiophile Dolby Atmos & DTS Master Bitstream**, 10-bit HDR/ALLM, Ivideon CCTV forensics, and **21GB Debian 13 Linux Subsystem**. | `Android TV & STB Security` | `🔥 FLAGSHIP RELEASE` |
| 📺 **[JMSC200A-BOOM-SUCCESS-ADB-100-UNLOCK](https://github.com/dc-voltage/JMSC200A-BOOM-SUCCESS-ADB-100-UNLOCK)** | **Amlogic ARMv8 Android 11 TR-069 CWMP bypass**, non-invasive forced ADB injection, 40+ Jio telemetry/SSO debloat toolkit, **Widevine L1 4K HDR & Dolby Audio preserved**. | `Android TV & STB Security` | `🔥 LATEST BREAKTHROUGH` |
| 🛰️ **[Audit-Nokia-AOD311NK-5G-FWA-CPE](https://github.com/dc-voltage/Audit-Nokia-AOD311NK-5G-FWA-CPE)** | Deep architectural audit, firmware security teardown, and hardware analysis for Nokia 5G FWA outdoor units. | `5G CPE Security` | `VERIFIED REPORT` |
| 🔓 **[Quectel RG520F SSL Research](https://github.com/dc-voltage/Engine-SSL-Bypass-Quectel-RG520F-JO-5G-Module-AirFiber)** | Cellular modem SSL certificate bypass, AT command forensics, and firmware inspection for 5G AirFiber modules. | `Modem Unlocking` | `RESEARCH RELEASE` |
| 🌐 **[ODU52240 TR-069 & IMS Unlock](https://github.com/dc-voltage/ODU52240_unlocked-TR-069-disable-Voice-IMS-APN)** | Carrier remote management disablement and unlocking restricted Voice/IMS APN interfaces for unrestricted data. | `Carrier Bypass` | `VERIFIED REPORT` |
| 🖥️ **[OpenWrt LuCI Web GUI Integration](https://github.com/dc-voltage/Standard-OpenWrt-LuCI-Web-GUI-Activate-IDU-6111)** | Activation, tailoring, and deployment of native LuCI Web GUIs on carrier-locked telecom IDUs. | `OpenWrt Modding` | `VERIFIED TOOLKIT` |
| ⚡ **[DC-VOLTAGE Kernel](https://github.com/dc-voltage)** | Supercharged Linux 4.14.357-openela custom kernel for Xiaomi SM7125 (`miatoll`) with KernelSU, EAS, and BBR. | `Android Kernel` | `ACTIVE PROJECT` |

---

### 🔬 **Core Research & Engineering Domains**

#### 📺 **1. Android TV & Set-Top Box Security**
- **CWMP / TR-069 In-Band Provisioning Injections:** Reverse engineering OEM ACS protocols (`acs.oss.jio.com:9443`) to force-enable ADB debugging on locked TeleOS / Android 11 firmware without developer options.
- **Hardware DRM & Secure Boot Safeguards:** Preventing Amlogic eFuse bricking and preserving factory-provisioned Widevine L1 (4K HDR) Keybox and HDCP 2.2 cryptography.
- **OEM Telemetry & Ad Eradication:** Identifying and permanently decommissioning OEM tracking services, background SSO interceptors, and forced OTA update engines.

#### 🔓 **2. Router Unlocking & ISP Policy Bypass**
- **TR-069 ACS Auto-Management Neutralization:** Suppressing carrier backdoors and remote configuration overwrites.
- **Custom APN Routing:** Bypassing operator policy to re-route IMS/Voice APNs for generic high-speed data transmission across all carriers.
- **Native OpenWrt Porting:** Flashing and configuring modern LuCI management suites on OEM indoor and outdoor telecom CPEs.

#### 🛰️ **3. 5G CPE & Cellular Modem R&D**
- **Nokia FastMile AOD311NK Master Exploitation:** Reverse engineering the unauthenticated prelogin CGI endpoint for automated serial password harvesting, 5G SA Band n78 isolation, and multi-carrier APN enforcement.
- **Nokia & Luxshare 5G FWA Hardware Forensics:** Dissecting Qualcomm Snapdragon SDX65 / SDX62 baseband architectures.
- **Cellular Baseband SSL Interception:** Bypassing encrypted verification channels on Quectel 5G AirFiber radio modules.
- **Diagnostic Engineering:** AT-command manipulation, cellular band locking, and network protocol teardowns.

#### ⚡ **4. Custom Android Kernel Engineering**
- **Qualcomm Snapdragon SM7125 (`miatoll`):** Designing hardened, low-latency Linux kernels based on 4.14.357-openela.
- **Stealth KernelSU & Subsystem Optimization:** Full non-GKI KernelSU integration, Energy-Aware Scheduling (EAS) tuning, and Google BBR TCP congestion control algorithms.

---

### 💻 **Tech Stack & Hardware Toolchain**

<div align="center">

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Telecom & Networking** | `TR-069 / CWMP` • `OpenWrt & LuCI` • `IMS / APN Routing` • `5G FWA CPE` • `Wireshark` • `dnsmasq` |
| **Architectures & Silicon** | `Qualcomm SDX65 / SM7125` • `Amlogic ARMv8` • `ARM Cortex-A55 / A7` • `Quectel RG520F` • `Mali-G31` |
| **Operating Systems & Kernels**| `Embedded Linux` • `Android TV / AOSP 11-15` • `Linux Kernel 4.14 - 6.x` • `KernelSU` • `eBPF` |
| **Languages & Reverse Tools** | `C` • `C++` • `Python 3` • `ARM64 Assembly` • `POSIX Bash` • `GDB` • `DTC / Device Tree` |

<br/>

![TR069](https://img.shields.io/badge/TR--069-CWMP-red?style=for-the-badge&logo=statuspage&logoColor=white)
![OpenWrt](https://img.shields.io/badge/OpenWrt-008080?style=for-the-badge&logo=openwrt&logoColor=white)
![Amlogic](https://img.shields.io/badge/Amlogic-ARMv8-blue?style=for-the-badge&logo=arm&logoColor=white)
![Qualcomm](https://img.shields.io/badge/Qualcomm-Snapdragon-3253DC?style=for-the-badge&logo=qualcomm&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Kernel-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Android](https://img.shields.io/badge/Android%20TV-TeleOS-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Git](https://img.shields.io/badge/Git-VCS-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

### 📊 **Live Engineering Activity & Streak**

<div align="center">

<a href="https://github.com/dc-voltage">
  <img src="https://streak-stats.demolab.com/?user=dc-voltage&theme=tokyonight&hide_border=true&date_format=j%20M%5B%20Y%5D" width="85%" alt="DC VOLTAGE Streak Stats" />
</a>

</div>

---

### ⚖️ **Responsible Disclosure & Research Ethics**

All teardowns, security audits, and reverse engineering toolkits published in this profile are strictly intended for educational, recovery, and security research purposes. Proprietary cryptographic keys, root certificates, and exploit payloads capable of mass abuse are systematically redacted in compliance with responsible disclosure principles.

---

<div align="center">
  <sub>⚡ Engineered, Researched & Maintained by <b><a href="https://github.com/dc-voltage">DC VOLTAGE</a></b> ⚡</sub><br/>
  <sub>📬 Direct Contact: <code>dcvoltagepta@gmail.com</code></sub>
</div>
