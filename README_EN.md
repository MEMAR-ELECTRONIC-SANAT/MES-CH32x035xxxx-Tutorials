<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="360" alt="MES Animated Logo">
</p>

# CH32X035C8T6 Hardware Design Guide

[🇮🇷 فارسی](./README.md) | [🇬🇧 English](./README_EN.md)

This repository contains Persian and English documentation and resources related to hardware design and using the **CH32X035C8T6** microcontroller. It is intended as a practical reference for reviewing the MCU architecture and pin functions, designing circuits, and implementing hardware in electronic and industrial projects.

## 📘 Main Documentation

### Persian Edition

**MES-CH32X035C8T6 Hardware Design Guide – Persian**

- Version: **v1.6**
- Language: Persian
- Format: PDF

[Download Persian PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf)

### English Edition

**MES-CH32X035C8T6 Hardware Design Guide – English**

- Version: **v1.6**
- Language: English
- Format: PDF

[Download English PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf)

## 🎯 Guide Topics

The guide covers topics related to microcontroller hardware design, including:

- Introduction to the **CH32X035C8T6** microcontroller architecture
- Pinout and alternate-function overview
- Power, clock, reset, programming, and debugging pins
- Minimum circuit design and hardware connections
- Peripheral component selection and circuit implementation considerations
- Practical PCB design notes and industrial application considerations
- Initial examples and code based on the **WCH Standard Peripheral Library**

## 🧰 Development Tools

- **MounRiver Studio** – Development and programming environment
- **WCH-Link** – Programming and debugging tool
- **WCH Standard Peripheral Library** – Standard library for peripheral initialization and control
- Schematic and PCB design software, as required by the project

## 🔗 Resources, Tools, and Quick Troubleshooting

### Table 9-1 — Official WCH Resources

| Resource | Description | Link |
|---|---|---|
| CH32X035DS0 Datasheet (V2.3) | Electrical specifications and device characteristics | [Datasheet page](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| CH32X035RM Reference Manual | MCU registers and peripheral operation details | [Reference Manual page](https://www.wch.cn/downloads/CH32X035RM_PDF.html) |
| EVT package (examples + library) | Software examples and peripheral library | [Download CH32X035EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| MounRiver Studio | GCC-based development environment | [MounRiver website](https://www.mounriver.com/) |
| WCH-Link and WCH-LinkUtility | Programming and debugging through SDI; related tools are included in official WCH packages | [WCH tools](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| openwch/ch32x035 on GitHub | Examples, PIOC, and project news/updates | [GitHub repository](https://github.com/openwch/ch32x035) |
| WCHISPTool | Official USB or UART MCU programming tool, including the CH32X03x family | [Download WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| wchisp | Open-source Rust-based ISP tool for USB/UART ISP; separate from WCH-Link | [ch32-rs/wchisp repository](https://github.com/ch32-rs/wchisp) |

## 📂 Repository Structure

```
MES-CH32x035xxxx-Tutorials/
├── README.md
├── README_EN.md
├── MES-CH32X035C8T6_Hardware_Design_Guide-FA v1_6 .pdf
├── MES-CH32X035C8T6_Hardware_Design_Guide-EN v1_6 .pdf
└── Images/
    ├── sshot-0.jpg
    ├── sshot-1.jpg
    └── ...
```

## ⚠️ Important Notes

- Before designing a circuit, verify electrical values and pin limitations against the device datasheet and official documentation.
- Pin numbers and alternate functions may vary depending on the package and exact microcontroller model.
- Images in this repository supplement the PDF documentation. Refer to the Persian or English guide for complete details.

---

## 🖼️ Reference Images and Diagrams

The following images are selected from the repository's [Images](./Images/) folder and displayed in this README.

| Image | Image |
|---|---|
| ![CH32X035 guide image 0](./Images/sshot-0.jpg) | ![CH32X035 guide image 1](./Images/sshot-1.jpg) |
| ![CH32X035 guide image 2](./Images/sshot-2.jpg) | ![CH32X035 guide image 3](./Images/sshot-3.jpg) |
| ![CH32X035 guide image 4](./Images/sshot-4.jpg) | ![CH32X035 guide image 5](./Images/sshot-5.jpg) |
| ![CH32X035 guide image 6](./Images/sshot-6.jpg) | ![CH32X035 guide image 7](./Images/sshot-7.jpg) |
| ![CH32X035 guide image 8](./Images/sshot-8.jpg) | ![CH32X035 guide image 9](./Images/sshot-9.jpg) |
| ![CH32X035 guide image 10](./Images/sshot-10.jpg) | ![CH32X035 guide image 11](./Images/sshot-11.jpg) |

[View all images in the Images folder](./Images/)

## تهیه و تدوین

**معمار الکترونیک صنعت**\
 **MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

طراحی و توسعه مدارهای الکترونیکی، PCB، سیستم‌های embedded و ابزارهای پیکربندی میکروکنترلر.

- کانال تلگرام: [https://t.me/Memar_Electronic](https://t.me/Memar_Electronic)
- پیج اینستاگرام: [https://www.instagram.com/Memar.Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
