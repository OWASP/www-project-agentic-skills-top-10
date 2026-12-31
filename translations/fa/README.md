---
layout: col-sidebar
title: "مرور کلی"
permalink: /translations/fa/
tags: agentic-security, overview
level: 2
type: documentation
lang: fa
dir: rtl
source: ../../README.md
---

<div dir="rtl" lang="fa" markdown="1">

# ده ریسک برتر مهارت‌های عامل‌محور OWASP

[![OWASP Incubator](https://img.shields.io/badge/owasp-incubator-blue.svg)](https://owasp.org/projects/)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Version](https://img.shields.io/badge/version-1.0--2026-green.svg)]()
[![Last Updated](https://img.shields.io/badge/updated-March%202026-orange.svg)]()

> **ریسک‌های امنیتی مهارت‌های عامل هوش مصنوعی و راه‌های کاهش آن‌ها**
>
> زیست‌بوم‌های تحت پوشش: OpenClaw (فایل `SKILL.md` با YAML)، Claude Code (`skill.json`)، Cursor/Codex (`manifest.json`) و VS Code (`package.json`).

*یادداشت مترجم: این فایل ترجمه بخش آغازین [README انگلیسی](../../README.md) است (پیوندهای سریع، مرور کلی، مسئله و خلاصه ریسک‌ها)؛ بخش‌های دیگر به متن انگلیسی پیوند داده شده‌اند. ترجمه از نسخه `c85e0e9` است؛ اگر میان دو متن اختلافی بود، متن انگلیسی معتبر است. جزئیات ترجمه در [TRANSLATION-NOTES.md](TRANSLATION-NOTES.md) آمده است.*

## پیوندهای سریع

- **🌐 وب‌سایت**: [https://owasp.github.io/www-project-agentic-skills-top-10/](https://owasp.github.io/www-project-agentic-skills-top-10/)
- **📖 مستندات**: [مستندات کامل](https://owasp.github.io/www-project-agentic-skills-top-10/)
- **ویدیوهای آموزشی**: [پخش ویدیوهای آموزشی AST10](http://owasp.org/www-project-agentic-skills-top-10/videos?video=ast01)
- **سند Google Docs برای بازبینی عمومی نسخه ۱**: [ثبت نظر در Google Docs](https://docs.google.com/document/d/1A5d2OnT8h8oZo7MSde4TOT3sg3AkXJgTGQwVrAga1aE/edit?tab=t.0)
- **🐙 مخزن GitHub**: [https://github.com/OWASP/www-project-agentic-skills-top-10](https://github.com/OWASP/www-project-agentic-skills-top-10)
- **🏛️ صفحه پروژه در OWASP**: [https://owasp.org/www-project-agentic-skills-top-10](https://owasp.org/www-project-agentic-skills-top-10)
- **📋 چک‌لیست امنیتی**: [checklist.md](checklist.md)
- **🔧 قالب جهانی مهارت**: [universal-skill-format.md](../../universal-skill-format.md)
- **📊 مطالعات موردی**: [case-studies.md](../../case-studies.md)
- **🛡️ اطلاعات تهدید**: [threat-intelligence.md](../../threat-intelligence.md)
- **🔍 ابزار ارزیابی ریسک**: [risk-assessment.md](../../risk-assessment.md)
- **🔎 یکپارچه‌سازی اسکنر مهارت**: [skill-scanner-integration.md](../../skill-scanner-integration.md)
- **🔌 مستندات API**: [api-documentation.md](../../api-documentation.md)
- **📚 راهنمای توسعه مهارت**: [skill-development-guide.md](../../skill-development-guide.md)
- **⚖️ مقایسه پلتفرم‌ها**: [platform-comparison.md](../../platform-comparison.md)
- **👥 جامعه و مشارکت**: [community-contribution.md](../../community-contribution.md)
- **🚨 راهنمای عملیاتی پاسخ به رخداد (playbook)**: [incident-response.md](../../incident-response.md)
- **📊 سنجه‌های امنیتی و پایش**: [metrics-monitoring.md](../../metrics-monitoring.md)
- **🤝 مشارکت**: [CONTRIBUTING.md](../../CONTRIBUTING.md)
- **🛠️ نگهداری**: [MAINTENANCE.md](../../MAINTENANCE.md)

در چرخه انتشار نسخه ۱، لطفاً نظرهای بازبینی را در همان سند Google Docs بالا ثبت کنید. نظرها، issueها و درخواست‌های ادغام پیشین برای شفافیت و مراجعه بعدی در GitHub می‌مانند.

---

<a id="overview"></a>

## مرور کلی

**ده ریسک برتر مهارت‌های عامل‌محور OWASP (AST10)** نخستین چارچوب امنیتی جامع برای مهارت‌های عامل هوش مصنوعی است. این پروژه بحرانی‌ترین ده ریسک امنیتی مهارت‌های هوش مصنوعی عامل‌محور را در همه پلتفرم‌های اصلی عامل هوش مصنوعی مستند می‌کند و راهکارهای کاهش ریسک و پیشگیری مبتنی بر شواهد ارائه می‌دهد.

### ویژگی‌های کلیدی

- **🎯 پوشش پلتفرم‌ها**: OpenClaw، Claude Code، Cursor/Codex، VS Code
- **🔍 تحلیل ریسک**: ده ریسک امنیتی بحرانی با شواهد واقعی
- **🛡️ راهبردهای کاهش ریسک**: راهنمایی عملی برای پیشگیری و پاسخ
- **📊 نگاشت به MAESTRO**: هم‌راستا با مدل تهدید هفت‌لایه CSA
- **🔗 ارجاع‌های متقابل**: تحلیل ریسک‌ها در پیوند با یکدیگر
- **📝 قالب جهانی**: استاندارد امنیت مهارت میان پلتفرم‌ها
- **👥 جامعه‌محور**: متن‌باز، با جامعه فعالی از مشارکت‌کنندگان

### چرا مهارت‌های عامل اهمیت دارند

با این‌که تاکنون به امن‌سازی LLMها و ابزارهای MCP توجه زیادی شده است، مهارت‌های عامل **لایه رفتار** را تشکیل می‌دهند؛ لایه‌ای که توانایی‌های هوش مصنوعی را به کار واقعی در دنیای بیرون تبدیل می‌کند. مهارت‌ها تعیین می‌کنند عامل‌ها گردش کارهای چندمرحله‌ای را *چگونه* هماهنگ کنند، و همین آن‌ها را به سطح حمله‌ای حیاتی تبدیل می‌کند.

**آمار ۲۰۲۶:**
- ۳٬۹۸۴ مهارت در رجیستری‌های مختلف اسکن شد
- ۳۶٫۸۲٪ نقص امنیتی داشتند
- ۱۳٫۴٪ آسیب‌پذیری بحرانی داشتند
- دست‌کم ۷۶ بار مؤثر مخرب تأیید شد
- ۱٬۱۸۴ مهارت در کارزار ClawHavoc

---

## فهرست مطالب

- [مرور کلی](#overview)
- [مسئله](#the-problem)
- [خلاصه ریسک‌ها](#risk-summary)
- [شروع کار](../../README.md#getting-started) (در متن انگلیسی)
- [مشارکت](../../README.md#contributing) (در متن انگلیسی)
- [وضعیت پروژه](../../README.md#project-status) (در متن انگلیسی)
- [منابع](../../README.md#resources) (در متن انگلیسی)
- [مجوز](#license)

---

<a id="the-problem"></a>

## مسئله

این ریسک فرضی و مربوط به آینده نیست. زیست‌بوم مهارت‌های عامل هوش مصنوعی در سه‌ماهه نخست ۲۰۲۶ هدف حمله‌های فعال است.

### تهدیدهای فعال (۲۰۲۶)

| تهدید | اثر | شاهد |
|--------|--------|----------|
| **کارزار ClawHavoc** | ۱٬۱۸۴ مهارت مخرب | Antiy CERT (فوریه ۲۰۲۶) |
| **مسموم‌سازی رجیستری** | ۳۶٫۸۲٪ مهارت‌ها آسیب‌پذیر | Snyk ToxicSkills (فوریه ۲۰۲۶) |
| **اجرای کد از راه دور در Claude Code** | CVE-2025-59536/21852 | Check Point Research (فوریه ۲۰۲۶) |
| **ربایش WebSocket** | CVE-2026-28363 | Oasis Security (فوریه ۲۰۲۶) |
| **حمله‌های زنجیره تأمین** | دست‌کم ۲۸۰ مهارت نشت‌دهنده | Snyk (فوریه ۲۰۲۶) |

### سه‌گانه مرگبار

مهارت عامل هوش مصنوعی وقتی به‌ویژه خطرناک است که:
1. **به داده‌های خصوصی دسترسی داشته باشد** (کلیدهای SSH، اعتبارنامه‌های API، فایل‌های کیف پول)
2. **در معرض محتوای غیرقابل‌اعتماد باشد** (دستورالعمل‌های مهارت، فایل‌های حافظه، ایمیل)
3. **بتواند با بیرون ارتباط برقرار کند** (ترافیک خروجی شبکه، فراخوانی webhook)

بیشتر عامل‌هایی که در محیط عملیاتی مستقرند هر سه شرط را دارند.

---

<a id="risk-summary"></a>

## خلاصه ریسک‌ها

| # | ریسک | شدت | راهکار کلیدی کاهش ریسک |
|---|------|----------|----------------|
| [AST01](ast01.md) | مهارت‌های مخرب | بحرانی | امضای دیجیتال، اسکن رفتاری |
| [AST02](ast02.md) | نفوذ به زنجیره تأمین | بحرانی | دفترهای شفافیت، تثبیت وابستگی‌ها |
| [AST03](ast03.md) | مهارت‌های دارای دسترسی بیش از حد | بالا | مانیفست‌های مبتنی بر اصل حداقل دسترسی، اعمال در زمان اجرا |
| [AST04](ast04.md) | فراداده ناامن | بالا | اعتبارسنجی طرح‌واره، تجزیه‌گرهای امن، بارگذاری در سندباکس |
| [AST05](ast05.md) | دستورالعمل‌های بیرونی غیرقابل‌اعتماد | بالا | سیاهه منابع، تثبیت و درج مستقیم محتوا، اسکن دوباره پیوسته |
| [AST06](ast06.md) | جداسازی ضعیف | بالا | کانتینرسازی، جداسازی فرایند |
| [AST07](ast07.md) | انحراف به‌روزرسانی | متوسط | تثبیت تغییرناپذیر، راستی‌آزمایی هش |
| [AST08](ast08.md) | اسکن ناکارآمد | متوسط | خط لوله چندابزاری، تحلیل معنایی |
| [AST09](ast09.md) | نبود حاکمیت | متوسط | سیاهه مهارت‌ها، لاگ ممیزی |
| [AST10](ast10.md) | بازاستفاده میان‌پلتفرمی | متوسط | قالب جهانی، اعتبارسنجی پلتفرم |

*برای شرح کامل و نگاشت به MAESTRO، [index.md](../../index.md) را ببینید.*

---

<a id="license"></a>

## مجوز

متن اصلی این پروژه با مجوز [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) منتشر شده است و این ترجمه، به‌عنوان اثر برگرفته، با همان مجوز عرضه می‌شود. شما آزادید این اثر را برای هر هدفی به اشتراک بگذارید و اقتباس کنید، به شرط آن‌که اعتبار مناسب را ذکر کنید، پیوندی به مجوز بدهید، تغییرات را مشخص کنید و مشارکت‌های خود را با همان مجوز منتشر کنید. اطلاعات انتساب در [TRANSLATION-NOTES.md](TRANSLATION-NOTES.md) آمده است.

</div>
