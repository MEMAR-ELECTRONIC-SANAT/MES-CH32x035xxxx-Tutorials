<p align="center">

</p>

# راهنمای طراحی سخت‌افزار CH32X035C8T6

<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MEMAR ELECTRONIC SANAT — MES">
</p>

<div dir="rtl">

[🇮🇷 فارسی](./README.md) | [🇬🇧 English](./README_EN.md)

این مخزن شامل مستندات و منابع فارسی و انگلیسی مرتبط با طراحی سخت‌افزار و استفاده از میکروکنترلر **CH32X035C8T6** است. هدف، ارائه مرجعی کاربردی برای بررسی معماری و پایه‌ها، طراحی مدار و پیاده‌سازی سخت‌افزار در پروژه‌های الکترونیکی و صنعتی است.

</div>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Project-Card.svg" width="100%" alt="CH32X035C8T6 Hardware Design Guide">
</p>

## 📘 مستندات اصلی

### نسخه فارسی (Persian)

**MES-CH32X035C8T6 Hardware Design Guide – Persian**

- نسخه: **v1.6**
- زبان: فارسی
- قالب: PDF

[دانلود نسخه فارسی PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-FA%20v1_6%20.pdf)

### نسخه انگلیسی (English)

**MES-CH32X035C8T6 Hardware Design Guide – English**

- نسخه: **v1.6**
- زبان: انگلیسی
- قالب: PDF

[Download English PDF](./MES-CH32X035C8T6_Hardware_Design_Guide-EN%20v1_6%20.pdf)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="CH32X035C8T6 Hardware Design Topics">
</p>

## 🎯 موضوعات مستند

این راهنما موضوعات مرتبط با طراحی سخت‌افزار میکروکنترلر را پوشش می‌دهد، از جمله:

- معرفی و بررسی معماری میکروکنترلر **CH32X035C8T6**
- بررسی نقشه پایه‌ها (**Pinout**) و عملکردهای جایگزین
- معرفی پایه‌های تغذیه، کلاک، ریست و پروگرام/دیباگ
- نکات طراحی مدار حداقلی و اتصالات سخت‌افزاری
- ملاحظات انتخاب قطعات جانبی و پیاده‌سازی مدار
- نکات کاربردی برای طراحی PCB و استفاده در پروژه‌های صنعتی
- نمونه‌ها و کدهای اولیه مبتنی بر کتابخانه استاندارد **WCH**

## 🧰 ابزارهای توسعه

- **MounRiver Studio** – محیط توسعه و برنامه‌نویسی
- **WCH-Link** – ابزار پروگرام و دیباگ
- **WCH Standard Peripheral Library** – کتابخانه استاندارد راه‌اندازی و کنترل peripheralها
- نرم‌افزار طراحی شماتیک و PCB، متناسب با نیاز پروژه

## 🔗 منابع، ابزارها و عیب‌یابی سریع

### جدول ۹-۱ — منابع رسمی WCH

| منبع | توضیح | لینک |
|---|---|---|
| دیتاشیت CH32X035DS0 (V2.3) | مرجع مشخصات و مقادیر الکتریکی | [صفحه دیتاشیت](https://www.wch.cn/downloads/CH32X035DS0_PDF.html) |
| دفترچه مرجع CH32X035RM | جزئیات رجیسترها و عملکردهای MCU | [صفحه Reference Manual](https://www.wch.cn/downloads/CH32X035RM_PDF.html) |
| بسته EVT (مثال‌ها + کتابخانه) | مثال‌های نرم‌افزاری و کتابخانه پایه | [دانلود CH32X035EVT](https://www.wch.cn/downloads/CH32X035EVT_ZIP.html) |
| MounRiver Studio | محیط توسعه مبتنی بر GCC | [وب‌سایت MounRiver](https://www.mounriver.com/) |
| WCH-Link و WCH-LinkUtility | پروگرام و دیباگ از طریق SDI؛ ابزارهای مرتبط در بسته‌های رسمی WCH | [ابزارهای WCH](https://www.wch-ic.com/downloads/category/30.html?page=3) |
| گیت‌هاب openwch/ch32x035 | مثال‌ها، PIOC و اخبار/به‌روزرسانی‌های پروژه | [مخزن GitHub](https://github.com/openwch/ch32x035) |
| WCHISPTool | ابزار رسمی پروگرام MCU از طریق USB یا UART، شامل خانواده CH32X03x | [دانلود WCHISPTool](https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html) |
| wchisp | ابزار متن‌باز ISP مبتنی بر Rust؛ مناسب USB/UART ISP و جدا از WCH-Link | [مخزن ch32-rs/wchisp](https://github.com/ch32-rs/wchisp) |

## 📂 ساختار مخزن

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

## ⚠️ نکات استفاده

- پیش از طراحی مدار، مقادیر الکتریکی و محدودیت‌های پایه‌ها را با دیتاشیت و مستندات رسمی قطعه تطبیق دهید.
- شماره پایه‌ها و عملکردهای جایگزین ممکن است با توجه به پکیج و مدل دقیق میکروکنترلر متفاوت باشند.
- تصاویر این مخزن برای تکمیل توضیحات فایل‌های PDF ارائه شده‌اند؛ برای جزئیات کامل به نسخه فارسی یا انگلیسی مستند مراجعه کنید.

---

## 🖼️ تصاویر و دیاگرام‌های راهنما

تصاویر زیر از پوشه [Images](./Images/) مخزن انتخاب شده‌اند و در این README نمایش داده می‌شوند.

| تصویر | تصویر |
|---|---|
| ![CH32X035 guide image 0](./Images/sshot-0.jpg) | ![CH32X035 guide image 1](./Images/sshot-1.jpg) |
| ![CH32X035 guide image 2](./Images/sshot-2.jpg) | ![CH32X035 guide image 3](./Images/sshot-3.jpg) |
| ![CH32X035 guide image 4](./Images/sshot-4.jpg) | ![CH32X035 guide image 5](./Images/sshot-5.jpg) |
| ![CH32X035 guide image 6](./Images/sshot-6.jpg) | ![CH32X035 guide image 7](./Images/sshot-7.jpg) |
| ![CH32X035 guide image 8](./Images/sshot-8.jpg) | ![CH32X035 guide image 9](./Images/sshot-9.jpg) |
| ![CH32X035 guide image 10](./Images/sshot-10.jpg) | ![CH32X035 guide image 11](./Images/sshot-11.jpg) |

[مشاهده همه تصاویر در پوشه Images](./Images/)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Divider">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Embedded Engineering Resources">
</p>

## تهیه و تدوین

**معمار الکترونیک صنعت**\
 **MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

طراحی و توسعه مدارهای الکترونیکی، PCB، سیستم‌های embedded و ابزارهای پیکربندی میکروکنترلر.

- کانال تلگرام: [https://t.me/Memar_Electronic](https://t.me/Memar_Electronic)
- پیج اینستاگرام: [https://www.instagram.com/Memar.Electronic](https://www.instagram.com/Memar.Electronic)
- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="Thank you for visiting MES">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="140" alt="MES Animated Logo">
</p>
