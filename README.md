<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="معمار الکترونیک صنعت — MEMAR ELECTRONIC SANAT">
</p>

# راهنمای طراحی سخت‌افزار CH32X035C8T6

<p align="center">
  <a href="./README.md">🇮🇷 فارسی</a> | <a href="./README_EN.md">🇬🇧 English</a>
</p>

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="72%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

<div dir="rtl">

این مخزن شامل مستندات و منابع فارسی و انگلیسی مرتبط با طراحی سخت‌افزار و استفاده از میکروکنترلر **CH32X035C8T6** است. هدف، ارائه مرجعی کاربردی برای شناخت معماری و پایه‌ها، طراحی مدارهای مطمئن و پیاده‌سازی سخت‌افزار در پروژه‌های الکترونیکی و صنعتی است.

</div>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Project-Card.svg" width="100%" alt="راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="جداکننده MES">
</p>

## 📘 مستندات اصلی

### نسخه فارسی (Persian)

**MES-CH32X035C8T6 Hardware Design Guide – Persian**

- نسخه: **v1.6**
- زبان: فارسی
- قالب: PDF

[دانلود راهنمای فارسی (PDF)](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf)

### نسخه انگلیسی (English)

**MES-CH32X035C8T6 Hardware Design Guide – English**

- نسخه: **v1.6**
- زبان: انگلیسی
- قالب: PDF

[دانلود راهنمای انگلیسی (PDF)](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="موضوعات راهنمای طراحی سخت‌افزار">
</p>

## 🎯 موضوعات مستند

این راهنما موضوعات مهم طراحی سخت‌افزار میکروکنترلر را پوشش می‌دهد، از جمله:

- معرفی و بررسی معماری میکروکنترلر **CH32X035C8T6**
- بررسی نقشه پایه‌ها (**Pinout**) و عملکردهای جایگزین (Alternate Functions)
- معرفی و بررسی اتصالات تغذیه، کلاک و ریست
- ملاحظات پروگرام و دیباگ میکروکنترلر
- طراحی مدار حداقلی و اتصالات ضروری سخت‌افزاری
- انتخاب قطعات جانبی و نکات پیاده‌سازی مدار
- اصول و ملاحظات کاربردی طراحی PCB
- نکات سخت‌افزاری مرتبط با کاربردهای صنعتی
- مثال‌های اولیه و کدهای مبتنی بر کتابخانه استاندارد **WCH Standard Peripheral Library**

## 🧰 ابزارهای توسعه

| ابزار / منبع | کاربرد |
|---|---|
| **MounRiver Studio** | محیط توسعه، کامپایل و دیباگ برنامه |
| **WCH-Link** | ابزار پروگرام و دیباگ سخت‌افزاری |
| **WCH Standard Peripheral Library** | کتابخانه راه‌اندازی و کنترل واحدهای جانبی |
| نرم‌افزار طراحی شماتیک و PCB | طراحی، پیاده‌سازی و بررسی مدار |

## 🔗 منابع، ابزارها و عیب‌یابی سریع

### جدول ۹-۱ — منابع رسمی WCH

| منبع | توضیح | لینک |
|---|---|---|
| دیتاشیت CH32X035DS0 (V2.3) | مرجع مشخصات و مقادیر الکتریکی | [صفحه دیتاشیت](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| دفترچه مرجع CH32X035RM | جزئیات رجیسترها و عملکرد واحدهای جانبی | [صفحه Reference Manual](https://www.wch.cn/downloads/CH32X035RM_PDF.html) |
| بسته CH32X035EVT | مثال‌های نرم‌افزاری و کتابخانه‌های جانبی | [دانلود CH32X035EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| MounRiver Studio | محیط توسعه مبتنی بر GCC | [وب‌سایت MounRiver](https://www.mounriver.com/) |
| WCH-Link و WCH-LinkUtility | ابزارهای پروگرام و دیباگ از طریق SDI | [ابزارهای WCH](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| مخزن openwch/ch32x035 | مثال‌ها، PIOC و به‌روزرسانی‌های پروژه | [مخزن GitHub](https://github.com/openwch/ch32x035) |
| WCHISPTool | ابزار رسمی پروگرام MCU از طریق USB یا UART، شامل خانواده CH32X03x | [دانلود WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| wchisp | ابزار متن‌باز ISP مبتنی بر Rust برای USB/UART؛ مستقل از WCH-Link | [مخزن ch32-rs/wchisp](https://github.com/ch32-rs/wchisp) |

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="جداکننده MES">
</p>

## 🖼️ تصاویر و دیاگرام‌های راهنما

در این بخش، تصاویر جلد، فهرست مطالب و نمونه صفحاتی از راهنمای طراحی سخت‌افزار نمایش داده شده‌اند. همه تصاویر مستقیماً از پوشه [Images](./Images/) بارگذاری می‌شوند.

### جلد راهنمای طراحی سخت‌افزار

<p align="center">
  <img src="Images/CH32X035C8T6%20Hardware%20Design%20Guide.jpg" width="70%" alt="جلد راهنمای طراحی سخت‌افزار CH32X035C8T6">
</p>

### فهرست مطالب

<p align="center">
  <img src="Images/Table%20of%20Contents%20FA.jpg" width="70%" alt="فهرست مطالب نسخه فارسی راهنما">
</p>

### تصاویر و مراجع سخت‌افزاری

<p align="center">
  <img src="Images/CH32X035C8T6-01.jpg" width="80%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۱">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-02.jpg" width="80%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۲">
</p>

<p align="center">
  <img src="Images/CH32X035C8T6-03.jpg" width="80%" alt="مرجع سخت‌افزاری CH32X035C8T6 — تصویر ۳">
</p>

### پیش‌نمایش صفحات راهنما

| پیش‌نمایش | پیش‌نمایش |
|---|---|
| <img src="Images/sshot-0.jpg" width="100%" alt="پیش‌نمایش صفحه ۰"> | <img src="Images/sshot-1.jpg" width="100%" alt="پیش‌نمایش صفحه ۱"> |
| <img src="Images/sshot-2.jpg" width="100%" alt="پیش‌نمایش صفحه ۲"> | <img src="Images/sshot-3.jpg" width="100%" alt="پیش‌نمایش صفحه ۳"> |
| <img src="Images/sshot-4.jpg" width="100%" alt="پیش‌نمایش صفحه ۴"> | <img src="Images/sshot-5.jpg" width="100%" alt="پیش‌نمایش صفحه ۵"> |
| <img src="Images/sshot-6.jpg" width="100%" alt="پیش‌نمایش صفحه ۶"> | <img src="Images/sshot-7.jpg" width="100%" alt="پیش‌نمایش صفحه ۷"> |
| <img src="Images/sshot-8.jpg" width="100%" alt="پیش‌نمایش صفحه ۸"> | <img src="Images/sshot-9.jpg" width="100%" alt="پیش‌نمایش صفحه ۹"> |
| <img src="Images/sshot-10.jpg" width="100%" alt="پیش‌نمایش صفحه ۱۰"> | <img src="Images/sshot-11.jpg" width="100%" alt="پیش‌نمایش صفحه ۱۱"> |
| <img src="Images/sshot-12.jpg" width="100%" alt="پیش‌نمایش صفحه ۱۲ — JPG"> | <img src="Images/sshot-12.png" width="100%" alt="پیش‌نمایش صفحه ۱۲ — PNG"> |

[مشاهده همه تصاویر پوشه Images](./Images/)

## 📂 ساختار مخزن

```text
MES-CH32x035xxxx-Tutorials/
├── README.md
├── README_EN.md
├── MES-CH32X035C8T6_Hardware_Design_Guide-FA v1_6 .pdf
├── MES-CH32X035C8T6_Hardware_Design_Guide-EN v1_6 .pdf
└── Images/
    ├── CH32X035C8T6 Hardware Design Guide.jpg
    ├── CH32X035C8T6-01.jpg
    ├── CH32X035C8T6-02.jpg
    ├── CH32X035C8T6-03.jpg
    ├── Table of Contents FA.jpg
    ├── sshot-0.jpg ... sshot-12.jpg
    ├── sshot-12.png
    └── GitHub-Assets/
        ├── MES-Divider.svg
        ├── MES-Hero-Banner.svg
        ├── MES-Project-Card.svg
        ├── MES-Section-Header.svg
        ├── MES-Status-Strip.svg
        ├── MES-Thank-You-Footer.svg
        └── MES_Animated_Logo_640x480.svg
```

## ⚠️ نکات مهم طراحی

- پیش از طراحی مدار، مقادیر الکتریکی، محدودیت‌های مطلق و شرایط کاری توصیه‌شده را با آخرین نسخه دیتاشیت رسمی تطبیق دهید.
- پیش از تخصیص پایه‌ها و عملکردهای جایگزین، پکیج و مدل دقیق میکروکنترلر را بررسی کنید.
- تصاویر این مخزن مکمل مستندات PDF هستند؛ برای جزئیات کامل فنی به راهنمای فارسی یا انگلیسی و مستندات رسمی WCH مراجعه کنید.
- پیش از شروع پروژه جدید، نسخه ابزارهای توسعه و کتابخانه‌های WCH را بررسی کنید.

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="جداکننده MES">
</p>

## تهیه و تدوین

**معمار الکترونیک صنعت**  
**MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

طراحی و توسعه مدارهای الکترونیکی، PCB، سیستم‌های Embedded و ابزارهای پیکربندی میکروکنترلر.

- کانال تلگرام: [Memar Electronic](https://t.me/Memar_Electronic)
- پیج اینستاگرام: [Memar.Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- ایمیل: [Memari.h@gmail.com](mailto:Memari.h@gmail.com)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="با سپاس — معمار الکترونیک صنعت">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="180" alt="لوگوی متحرک MES">
</p>
