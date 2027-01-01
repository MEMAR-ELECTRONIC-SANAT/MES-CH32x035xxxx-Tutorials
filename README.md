<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="88%" alt="معمار الکترونیک صنعت — MEMAR ELECTRONIC SANAT">
</p>

# راهنمای طراحی سخت‌افزار CH32X035C8T6
# CH32X035C8T6 Hardware Design Guide

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="48%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Project-Card.svg" width="86%" alt="MES CH32X035C8T6 Hardware Design Guide">
</p>

---

# 🇮🇷 بخش فارسی

<div dir="rtl">

این مخزن منابع فنی و آموزشی مربوط به طراحی سخت‌افزار و توسعه سیستم‌های Embedded مبتنی بر میکروکنترلر **WCH CH32X035C8T6** را گردآوری می‌کند. محتوای مخزن شامل راهنمای طراحی سخت‌افزار، مرجع فنی Reference Manual، فایل‌های ترجمه‌شده فارسی و تصاویر منتخب از مستندات است.

## 📘 راهنمای طراحی سخت‌افزار

راهنمای طراحی سخت‌افزار در دو نسخه فارسی و انگلیسی، هر دو با ویرایش **v1.6**، ارائه شده است.

| مستند | زبان | ویرایش | قالب | دریافت |
|---|---|---:|---|---|
| راهنمای طراحی سخت‌افزار CH32X035C8T6 | فارسی | v1.6 | PDF | [دانلود نسخه فارسی](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf) |
| CH32X035C8T6 Hardware Design Guide | English | v1.6 | PDF | [Download English PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf) |

### سرفصل‌های راهنمای طراحی سخت‌افزار

- معرفی میکروکنترلر **CH32X035C8T6** و معماری آن
- بررسی پایه‌ها (**Pinout**) و عملکردهای جایگزین (**Alternate Functions**)
- طراحی مدار تغذیه و اتصالات موردنیاز
- طراحی مدار کلاک و ریست
- پروگرام و دیباگ میکروکنترلر
- طراحی مدار حداقلی (**Minimum System**)
- انتخاب قطعات جانبی و ملاحظات طراحی شماتیک
- اصول طراحی PCB و ملاحظات پیاده‌سازی
- نکات سخت‌افزاری مرتبط با کاربردهای صنعتی
- مثال‌های مقدماتی مبتنی بر **WCH Standard Peripheral Library**

## 📚 مرجع فنی CH32X035 — Reference Manual

پوشه [Reference Manual](./Reference%20Manual/) شامل بخش‌های ترجمه فارسی مرجع فنی CH32X035 است. نسخه انگلیسی کامل نیز در ریشه مخزن قرار دارد و از جدول زیر قابل دریافت است.

Reference Manual برای بررسی معماری داخلی، عملکرد واحدهای جانبی (Peripherals)، رجیسترها، بیت‌های کنترلی و توالی پیکربندی میکروکنترلر استفاده می‌شود.

### نسخه انگلیسی

| مستند | زبان | توضیح | دریافت |
|---|---|---|---|
| CH32X035 Reference Manual EN.PDF | انگلیسی | نسخه کامل مرجع فنی | [دانلود Reference Manual](./CH32X035%20Reference%20Manual%20EN.PDF) |

### نسخه فارسی — فایل‌های بخش‌بندی‌شده

| ردیف | فایل مرجع | زبان | دریافت |
|---:|---|---|---|
| 01 | CH32X035 Reference Manual FA-01-02.pdf | فارسی | [دریافت بخش 01–02](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-01-02.pdf) |
| 02 | CH32X035 Reference Manual FA-03-04-05.pdf | فارسی | [دریافت بخش 03–04–05](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-03-04-05.pdf) |
| 03 | CH32X035 Reference Manual FA-06-07.pdf | فارسی | [دریافت بخش 06–07](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-06-07.pdf) |
| 04 | CH32X035 Reference Manual FA-08-09.pdf | فارسی | [دریافت بخش 08–09](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-08-09.pdf) |
| 05 | CH32X035 Reference Manual FA-10-11.pdf | فارسی | [دریافت بخش 10–11](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-10-11.pdf) |
| 06 | CH32X035 Reference Manual FA-12-13.pdf | فارسی | [دریافت بخش 12–13](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-12-13.pdf) |
| 07 | CH32X035 Reference Manual FA-14-15.pdf | فارسی | [دریافت بخش 14–15](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-14-15.pdf) |
| 08 | CH32X035 Reference Manual FA-16-17.pdf | فارسی | [دریافت بخش 16–17](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-16-17.pdf) |
| 09 | CH32X035 Reference Manual FA-18-19.pdf | فارسی | [دریافت بخش 18–19](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-18-19.pdf) |
| 10 | CH32X035 Reference Manual FA-20-21.pdf | فارسی | [دریافت بخش 20–21](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-20-21.pdf) |
| 11 | CH32X035 Reference Manual FA-22-23.pdf | فارسی | [دریافت بخش 22–23](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-22-23.pdf) |

### راهنمای استفاده از Reference Manual

1. برای مطالعه کامل، نسخه انگلیسی مرجع فنی یا بخش فارسی موردنیاز را باز کنید.
2. هنگام توسعه Firmware، فصل و واحد جانبی موردنظر را در مرجع پیدا کنید.
3. توضیحات رجیسترها، بیت‌های کنترلی، نیازمندی کلاک و ترتیب راه‌اندازی را با کد پروژه تطبیق دهید.
4. برای مشخصات الکتریکی، ولتاژها، محدودیت پایه‌ها و اطلاعات پکیج، دیتاشیت مدل دقیق تراشه را نیز بررسی کنید.
5. در کنار این مرجع از مستندات SDK، کتابخانه‌های WCH و مثال‌های رسمی استفاده کنید.

**توجه:** Reference Manual و Datasheet مکمل یکدیگرند. Reference Manual برای عملکرد داخلی و رجیسترها و Datasheet برای مشخصات الکتریکی، پکیج و محدودیت‌های پایه‌ها استفاده می‌شود. در صورت مشاهده اختلاف یا ابهام در ترجمه، نسخه رسمی انگلیسی و مستندات WCH را مبنا قرار دهید.

## 🧰 ابزارهای توسعه و منابع رسمی

| ابزار / منبع | کاربرد | پیوند |
|---|---|---|
| MounRiver Studio | توسعه، کامپایل و دیباگ Firmware | [وب‌سایت رسمی](https://www.mounriver.com/) |
| WCH-Link | پروگرام و دیباگ سخت‌افزاری | [ابزارهای WCH](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| WCH Standard Peripheral Library و CH32X035EVT | کتابخانه و مثال‌های نرم‌افزاری | [دانلود CH32X035EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| دیتاشیت CH32X035DS0 – V2.3 | مشخصات الکتریکی و ویژگی‌های قطعه | [دریافت دیتاشیت](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| WCHISPTool | پروگرام ISP از طریق USB یا UART | [دانلود WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| openwch/ch32x035 | کدها و مثال‌های مرتبط با خانواده CH32X035 | [مخزن GitHub](https://github.com/openwch/ch32x035) |
| ch32-rs/wchisp | ابزار متن‌باز ISP مبتنی بر Rust برای USB/UART | [مخزن GitHub](https://github.com/ch32-rs/wchisp) |

## 🖼️ تصاویر راهنما و پیش‌نمایش صفحات

تصاویر زیر از پوشه [Images](./Images/) انتخاب شده‌اند. برای کاهش شلوغی صفحه، اندازه تصاویر نسبت به نسخه قبلی کوچک‌تر شده است.

### جلد راهنما و فهرست مطالب

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="42%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

<p align="center">
  <img src="Images/Table%20of%20Contents%20FA.jpg" width="48%" alt="فهرست مطالب نسخه فارسی راهنما">
</p>

### تصاویر مرجع سخت‌افزاری

<p align="center">
  <img src="Images/CH32X035C8T6-01.jpg" width="62%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۱">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-02.jpg" width="62%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۲">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-03.jpg" width="62%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۳">
</p>

### پیش‌نمایش صفحات راهنما

| صفحه | صفحه |
|---|---|
| <img src="Images/sshot-0.jpg" width="82%" alt="پیش‌نمایش صفحه ۰"> | <img src="Images/sshot-1.jpg" width="82%" alt="پیش‌نمایش صفحه ۱"> |
| <img src="Images/sshot-2.jpg" width="82%" alt="پیش‌نمایش صفحه ۲"> | <img src="Images/sshot-3.jpg" width="82%" alt="پیش‌نمایش صفحه ۳"> |
| <img src="Images/sshot-4.jpg" width="82%" alt="پیش‌نمایش صفحه ۴"> | <img src="Images/sshot-5.jpg" width="82%" alt="پیش‌نمایش صفحه ۵"> |
| <img src="Images/sshot-6.jpg" width="82%" alt="پیش‌نمایش صفحه ۶"> | <img src="Images/sshot-7.jpg" width="82%" alt="پیش‌نمایش صفحه ۷"> |
| <img src="Images/sshot-8.jpg" width="82%" alt="پیش‌نمایش صفحه ۸"> | <img src="Images/sshot-9.jpg" width="82%" alt="پیش‌نمایش صفحه ۹"> |
| <img src="Images/sshot-10.jpg" width="82%" alt="پیش‌نمایش صفحه ۱۰"> | <img src="Images/sshot-11.jpg" width="82%" alt="پیش‌نمایش صفحه ۱۱"> |
| <img src="Images/sshot-12.jpg" width="82%" alt="پیش‌نمایش صفحه ۱۲ — JPG"> | <img src="Images/sshot-12.png" width="82%" alt="پیش‌نمایش صفحه ۱۲ — PNG"> |

</div>

---

# 🇬🇧 English Section

This repository collects technical and educational resources for hardware design and embedded development based on the **WCH CH32X035C8T6** microcontroller. It includes the hardware design guide, the CH32X035 Reference Manual, Persian translated sections, and selected documentation images.

## 📘 Hardware Design Guide

The hardware design guide is available in Persian and English. Both editions are version **v1.6**.

| Document | Language | Version | Format | Download |
|---|---|---:|---|---|
| CH32X035C8T6 Hardware Design Guide | Persian | v1.6 | PDF | [Persian PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf) |
| CH32X035C8T6 Hardware Design Guide | English | v1.6 | PDF | [English PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf) |

### Guide Contents

- CH32X035C8T6 overview, architecture, and key features
- Pinout and Alternate Function assignment
- Power-supply design and required connections
- Clock and reset circuit design
- MCU programming and debugging
- Reliable Minimum System implementation
- Supporting-component selection and schematic design
- PCB design and implementation considerations
- Hardware considerations for industrial applications
- Introductory examples based on the WCH Standard Peripheral Library

## 📚 CH32X035 Reference Manual

The [Reference Manual](./Reference%20Manual/) directory contains the Persian translated sections of the CH32X035 technical reference. The complete English PDF is stored in the repository root and is linked in the table below.

The Reference Manual describes the MCU's internal architecture, peripheral operation, registers, control bits, and configuration procedures.

### English Edition

| Document | Language | Description | Download |
|---|---|---|---|
| CH32X035 Reference Manual EN.PDF | English | Complete technical reference | [Download Reference Manual](./CH32X035%20Reference%20Manual%20EN.PDF) |

### Persian Edition — Split PDF Sections

| No. | Document | Language | Download |
|---:|---|---|---|
| 01 | CH32X035 Reference Manual FA-01-02.pdf | Persian | [Part 01–02](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-01-02.pdf) |
| 02 | CH32X035 Reference Manual FA-03-04-05.pdf | Persian | [Part 03–04–05](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-03-04-05.pdf) |
| 03 | CH32X035 Reference Manual FA-06-07.pdf | Persian | [Part 06–07](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-06-07.pdf) |
| 04 | CH32X035 Reference Manual FA-08-09.pdf | Persian | [Part 08–09](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-08-09.pdf) |
| 05 | CH32X035 Reference Manual FA-10-11.pdf | Persian | [Part 10–11](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-10-11.pdf) |
| 06 | CH32X035 Reference Manual FA-12-13.pdf | Persian | [Part 12–13](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-12-13.pdf) |
| 07 | CH32X035 Reference Manual FA-14-15.pdf | Persian | [Part 14–15](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-14-15.pdf) |
| 08 | CH32X035 Reference Manual FA-16-17.pdf | Persian | [Part 16–17](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-16-17.pdf) |
| 09 | CH32X035 Reference Manual FA-18-19.pdf | Persian | [Part 18–19](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-18-19.pdf) |
| 10 | CH32X035 Reference Manual FA-20-21.pdf | Persian | [Part 20–21](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-20-21.pdf) |
| 11 | CH32X035 Reference Manual FA-22-23.pdf | Persian | [Part 22–23](./Reference%20Manual/CH32X035%20Reference%20Manual%20FA-22-23.pdf) |

### Using the Reference Manual

1. Open the complete English manual or the relevant Persian section.
2. Find the chapter and peripheral required for your firmware task.
3. Check register descriptions, control bits, clock requirements, and initialization sequences against your implementation.
4. Consult the datasheet for the exact MCU model for electrical specifications, voltage limits, pin functions, and package information.
5. Use the Reference Manual together with WCH SDK documentation, libraries, and official examples.

**Note:** The Reference Manual and Datasheet are complementary documents. Use the Reference Manual for internal operation and register-level information, and the Datasheet for electrical characteristics, package details, and pin limitations. If a translation discrepancy or ambiguity is found, refer to the official English documentation.

## 🧰 Development Tools and Official Resources

| Tool / Resource | Purpose | Link |
|---|---|---|
| MounRiver Studio | Firmware development, compilation, and debugging | [Official Website](https://www.mounriver.com/) |
| WCH-Link | Hardware programming and debugging | [WCH Tools](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| WCH Standard Peripheral Library and CH32X035EVT | Software library and examples | [Download CH32X035EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| CH32X035DS0 Datasheet – V2.3 | Electrical specifications and device characteristics | [WCH Datasheet](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| WCHISPTool | USB/UART ISP programming utility | [Download WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| openwch/ch32x035 | Code and examples for the CH32X035 family | [GitHub Repository](https://github.com/openwch/ch32x035) |
| ch32-rs/wchisp | Open-source Rust-based USB/UART ISP utility | [GitHub Repository](https://github.com/ch32-rs/wchisp) |

## 🖼️ Guide Images and Page Previews

The images below are embedded from the repository's [Images](./Images/) directory. Their display sizes have been reduced for a more compact README layout.

### Guide Cover and Table of Contents

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="42%" alt="CH32X035C8T6 Hardware Design Guide cover">
</p>

<p align="center">
  <img src="Images/Table%20of%20Contents%20FA.jpg" width="48%" alt="Persian table of contents">
</p>

### Hardware Reference Images

<p align="center">
  <img src="Images/CH32X035C8T6-01.jpg" width="62%" alt="CH32X035C8T6 hardware reference image 1">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-02.jpg" width="62%" alt="CH32X035C8T6 hardware reference image 2">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-03.jpg" width="62%" alt="CH32X035C8T6 hardware reference image 3">
</p>

### Selected Guide Pages

| Page Preview | Page Preview |
|---|---|
| <img src="Images/sshot-0.jpg" width="82%" alt="Guide preview 0"> | <img src="Images/sshot-1.jpg" width="82%" alt="Guide preview 1"> |
| <img src="Images/sshot-2.jpg" width="82%" alt="Guide preview 2"> | <img src="Images/sshot-3.jpg" width="82%" alt="Guide preview 3"> |
| <img src="Images/sshot-4.jpg" width="82%" alt="Guide preview 4"> | <img src="Images/sshot-5.jpg" width="82%" alt="Guide preview 5"> |
| <img src="Images/sshot-6.jpg" width="82%" alt="Guide preview 6"> | <img src="Images/sshot-7.jpg" width="82%" alt="Guide preview 7"> |
| <img src="Images/sshot-8.jpg" width="82%" alt="Guide preview 8"> | <img src="Images/sshot-9.jpg" width="82%" alt="Guide preview 9"> |
| <img src="Images/sshot-10.jpg" width="82%" alt="Guide preview 10"> | <img src="Images/sshot-11.jpg" width="82%" alt="Guide preview 11"> |
| <img src="Images/sshot-12.jpg" width="82%" alt="Guide preview 12 — JPG"> | <img src="Images/sshot-12.png" width="82%" alt="Guide preview 12 — PNG"> |

---

## تهیه و تدوین | Prepared and Maintained by

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="86%" alt="MES Divider">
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
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="86%" alt="با سپاس — Thank you — MEMAR ELECTRONIC SANAT">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="140" alt="لوگوی متحرک MES — MES Animated Logo">
</p>
