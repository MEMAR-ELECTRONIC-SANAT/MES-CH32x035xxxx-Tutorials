<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="معمار الکترونیک صنعت — MEMAR ELECTRONIC SANAT">
</p>

# راهنمای طراحی سخت‌افزار CH32X035C8T6 | CH32X035C8T6 Hardware Design Guide

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="72%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Project-Card.svg" width="100%" alt="MES CH32X035C8T6 Hardware Design Guide">
</p>

---

# 🇮🇷 بخش فارسی

<div dir="rtl">

این مخزن مجموعه‌ای از مستندات، راهنماها و تصاویر آموزشی برای طراحی سخت‌افزار مبتنی بر میکروکنترلر **WCH CH32X035C8T6** را ارائه می‌کند. هدف این مجموعه، کمک به طراحان سخت‌افزار و توسعه‌دهندگان سیستم‌های نهفته در شناخت تراشه، طراحی مدار حداقلی قابل‌اعتماد و پیاده‌سازی آن در تجهیزات الکترونیکی و صنعتی است.

## 📘 مستندات اصلی

راهنمای طراحی سخت‌افزار در دو نسخه فارسی و انگلیسی و با قالب PDF ارائه شده است.

| نسخه | ویرایش | زبان | قالب | دریافت |
|---|---:|---|---|---|
| راهنمای فارسی | **v1.6** | فارسی | PDF | [دانلود فایل فارسی](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf) |
| راهنمای انگلیسی | **v1.6** | English | PDF | [Download English Guide](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf) |

## 🎯 سرفصل‌های راهنما

- معرفی میکروکنترلر **CH32X035C8T6** و بررسی معماری و قابلیت‌های اصلی آن
- بررسی نقشه پایه‌ها (**Pinout**) و عملکردهای جایگزین (**Alternate Functions**)
- ملاحظات طراحی مدار تغذیه و اتصالات موردنیاز
- طراحی و بررسی مدار کلاک و ریست
- روش‌ها و نکات پروگرام و دیباگ میکروکنترلر
- طراحی مدار حداقلی (**Minimum System**) و اتصالات ضروری
- انتخاب قطعات جانبی و ملاحظات پیاده‌سازی شماتیک
- اصول طراحی و ملاحظات کاربردی PCB
- نکات سخت‌افزاری برای کاربردهای الکترونیکی و صنعتی
- مثال‌های مقدماتی مبتنی بر کتابخانه **WCH Standard Peripheral Library**

## 🧰 ابزارهای توسعه

| ابزار / منبع | کاربرد |
|---|---|
| **MounRiver Studio** | محیط توسعه، کامپایل و دیباگ Firmware |
| **WCH-Link** | پروگرام و دیباگ سخت‌افزاری |
| **WCH Standard Peripheral Library** | راه‌اندازی و کنترل واحدهای جانبی میکروکنترلر |
| نرم‌افزارهای طراحی شماتیک و PCB | طراحی، پیاده‌سازی و بررسی مدار |

## 🔗 منابع رسمی و ابزارهای تکمیلی

| منبع | توضیح | پیوند |
|---|---|---|
| دیتاشیت CH32X035DS0 – V2.3 | مشخصات الکتریکی و ویژگی‌های قطعه | [دریافت از WCH](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| CH32X035RM Reference Manual | جزئیات رجیسترها و عملکرد واحدهای جانبی | [دریافت از WCH](https://www.wch.cn/downloads/CH32X035RM_PDF.html) |
| CH32X035EVT | مثال‌های رسمی و بسته کتابخانه‌های نرم‌افزاری | [دانلود EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| MounRiver Studio | محیط توسعه میکروکنترلرهای WCH | [وب‌سایت رسمی](https://www.mounriver.com/) |
| WCH-Link Tools | ابزارهای پروگرام و دیباگ | [صفحه ابزارهای WCH](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| openwch/ch32x035 | کدها و مثال‌های مرتبط با خانواده CH32X035 | [مخزن GitHub](https://github.com/openwch/ch32x035) |
| WCHISPTool | ابزار پروگرام ISP از طریق USB یا UART | [دانلود WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| ch32-rs/wchisp | ابزار متن‌باز ISP مبتنی بر Rust برای USB/UART؛ مستقل از WCH-Link | [مخزن GitHub](https://github.com/ch32-rs/wchisp) |

## ⚠️ نکات مهم طراحی

- مقادیر الکتریکی، محدوده‌های مجاز مطلق (**Absolute Maximum Ratings**) و شرایط کاری توصیه‌شده را همواره با آخرین نسخه دیتاشیت رسمی تطبیق دهید.
- پیش از تخصیص پایه‌ها و عملکردهای جایگزین، مدل دقیق تراشه و نوع پکیج را بررسی کنید.
- تصاویر این مخزن صرفاً مکمل راهنمای PDF هستند؛ برای جزئیات کامل طراحی به مستندات PDF و منابع رسمی WCH مراجعه کنید.
- پیش از آغاز پروژه، نسخه ابزارهای توسعه و کتابخانه‌های مورد استفاده را بررسی و با نسخه سخت‌افزار هدف تطبیق دهید.

</div>

---

# 🇬🇧 English

This repository provides technical documentation, design guidance, and visual references for hardware development with the **WCH CH32X035C8T6** microcontroller. It is intended to help hardware designers and embedded developers understand the device, implement a reliable minimum system, and apply the MCU in practical electronic and industrial designs.

## 📘 Main Documentation

The hardware design guide is available as PDF documents in Persian and English.

| Edition | Version | Language | Format | Download |
|---|---:|---|---|---|
| Persian Guide | **v1.6** | Persian | PDF | [Download Persian Guide](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf) |
| English Guide | **v1.6** | English | PDF | [Download English Guide](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf) |

## 🎯 Guide Contents

- Overview of the **CH32X035C8T6** microcontroller architecture and key features
- Pinout analysis and **Alternate Function** assignment
- Power-supply connections and hardware design considerations
- Clock-source and reset-circuit design
- Programming and debugging interfaces and practical considerations
- Essential connections for a reliable **Minimum System**
- Supporting-component selection and schematic implementation
- PCB design and layout considerations
- Hardware considerations for industrial and embedded applications
- Introductory examples based on the **WCH Standard Peripheral Library**

## 🧰 Development Tools

| Tool / Resource | Purpose |
|---|---|
| **MounRiver Studio** | Firmware development, compilation, and debugging |
| **WCH-Link** | Hardware programming and debugging |
| **WCH Standard Peripheral Library** | Peripheral initialization and control |
| Schematic and PCB CAD software | Circuit capture, PCB implementation, and design verification |

## 🔗 Official Resources and Additional Tools

| Resource | Description | Link |
|---|---|---|
| CH32X035DS0 Datasheet – V2.3 | Electrical specifications and device characteristics | [WCH Datasheet](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| CH32X035RM Reference Manual | Register descriptions and peripheral operation | [WCH Reference Manual](https://www.wch.cn/downloads/CH32X035RM_PDF.html) |
| CH32X035EVT | Official examples and software library package | [Download EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| MounRiver Studio | Development environment for WCH microcontrollers | [Official Website](https://www.mounriver.com/) |
| WCH-Link Tools | Programming and debugging utilities | [WCH Tools](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| openwch/ch32x035 | Code and examples for the CH32X035 family | [GitHub Repository](https://github.com/openwch/ch32x035) |
| WCHISPTool | USB/UART ISP programming utility | [Download WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| ch32-rs/wchisp | Open-source Rust-based USB/UART ISP tool; independent of WCH-Link | [GitHub Repository](https://github.com/ch32-rs/wchisp) |

## ⚠️ Design Notes

- Always verify electrical limits, **Absolute Maximum Ratings**, and recommended operating conditions against the latest official datasheet.
- Confirm the exact device variant and package before assigning pins or alternate functions.
- Images in this repository are visual supplements to the PDF guides. Refer to the complete guides and official WCH documentation for detailed design information.
- Check toolchain and library versions before starting a project and ensure compatibility with the target hardware revision.

---

## 🖼️ تصاویر و پیش‌نمایش راهنما | Guide Images and Previews

تصاویر زیر مستقیماً از پوشه `Images` مخزن بارگذاری می‌شوند و شامل جلد، فهرست مطالب، مراجع سخت‌افزاری و نمونه صفحاتی از راهنما هستند.

The following images are embedded directly from the repository's `Images` directory. They include the guide cover, table of contents, hardware references, and selected page previews.

### جلد راهنما | Guide Cover

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="70%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6 — CH32X035C8T6 Hardware Design Guide cover">
</p>

### فهرست مطالب | Table of Contents

<p align="center">
  <img src="Images/Table%20of%20Contents%20FA.jpg" width="75%" alt="فهرست مطالب فارسی راهنما — Persian guide table of contents">
</p>

### مراجع سخت‌افزاری | Hardware References

<p align="center">
  <img src="Images/CH32X035C8T6-01.jpg" width="82%" alt="مرجع سخت‌افزاری CH32X035C8T6 — Hardware reference 1">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-02.jpg" width="82%" alt="مرجع سخت‌افزاری CH32X035C8T6 — Hardware reference 2">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-03.jpg" width="82%" alt="مرجع سخت‌افزاری CH32X035C8T6 — Hardware reference 3">
</p>

### پیش‌نمایش صفحات | Selected Page Previews

| پیش‌نمایش صفحه | Page Preview |
|---|---|
| <img src="Images/sshot-0.jpg" width="100%" alt="پیش‌نمایش ۰ — Preview 0"> | <img src="Images/sshot-1.jpg" width="100%" alt="پیش‌نمایش ۱ — Preview 1"> |
| <img src="Images/sshot-2.jpg" width="100%" alt="پیش‌نمایش ۲ — Preview 2"> | <img src="Images/sshot-3.jpg" width="100%" alt="پیش‌نمایش ۳ — Preview 3"> |
| <img src="Images/sshot-4.jpg" width="100%" alt="پیش‌نمایش ۴ — Preview 4"> | <img src="Images/sshot-5.jpg" width="100%" alt="پیش‌نمایش ۵ — Preview 5"> |
| <img src="Images/sshot-6.jpg" width="100%" alt="پیش‌نمایش ۶ — Preview 6"> | <img src="Images/sshot-7.jpg" width="100%" alt="پیش‌نمایش ۷ — Preview 7"> |
| <img src="Images/sshot-8.jpg" width="100%" alt="پیش‌نمایش ۸ — Preview 8"> | <img src="Images/sshot-9.jpg" width="100%" alt="پیش‌نمایش ۹ — Preview 9"> |
| <img src="Images/sshot-10.jpg" width="100%" alt="پیش‌نمایش ۱۰ — Preview 10"> | <img src="Images/sshot-11.jpg" width="100%" alt="پیش‌نمایش ۱۱ — Preview 11"> |
| <img src="Images/sshot-12.jpg" width="100%" alt="پیش‌نمایش ۱۲ — JPG"> | <img src="Images/sshot-12.png" width="100%" alt="پیش‌نمایش ۱۲ — PNG"> |

[مشاهده همه تصاویر پوشه Images | Browse all Images](./Images/)

---

## تهیه و تدوین | Prepared and Maintained by

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="جداکننده MES — MES Divider">
</p>

<div dir="rtl">

**معمار الکترونیک صنعت**  
**MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

طراحی و توسعه مدارهای الکترونیکی، PCB، سیستم‌های Embedded و ابزارهای پیکربندی میکروکنترلر.

</div>

**Your partner in the design and development of reliable circuits.**

- Telegram: [Memar Electronic](https://t.me/Memar_Electronic)
- Instagram: [Memar.Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- Email: [Memari.h@gmail.com](mailto:Memari.h@gmail.com)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="با سپاس — Thank you — MEMAR ELECTRONIC SANAT">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="190" alt="لوگوی متحرک MES — MES Animated Logo">
</p>
