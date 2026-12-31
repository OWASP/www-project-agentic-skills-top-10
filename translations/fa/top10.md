---
layout: col-sidebar
title: ده ریسک برتر، نمای تصویری
tags: agentic-security, top-10, overview
level: 2
type: documentation
pitch: نقشه‌ای تصویری از ده ریسک امنیتی مهارت‌های عامل‌محور
description: "نمای تصویری ده ریسک برتر مهارت‌های عامل‌محور OWASP: نمودار چرخه عمر مهارت به‌همراه یک کارت برای هر ریسک (AST01 تا AST10)، با رنگ‌بندی بر اساس شدت و پیوند به جزئیات کامل."
lang: fa
dir: rtl
source: ../../top10.md
---

<div dir="rtl" lang="fa" markdown="1">

# ده ریسک برتر مهارت‌های عامل‌محور OWASP، نمای تصویری

*این صفحه ترجمه فارسی [متن انگلیسی](../../top10.md) از نسخه `c85e0e9` است؛ اگر میان دو متن اختلافی بود، متن انگلیسی معتبر است. مجوز: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

نقشه‌ای یک‌صفحه‌ای از هر ده ریسک. نمودار نشان می‌دهد هر ریسک **کجای** چرخه عمر مهارت را هدف می‌گیرد؛ کارت‌های پایین‌تر خلاصه می‌کنند هر ریسک **چیست** و به جزئیات کامل پیوند می‌دهند. شدت هم با رنگ **و** هم با برچسب نشان داده شده تا صفحه بدون تکیه بر رنگ هم خوانا باشد.

> نسخه متنی را ترجیح می‌دهید؟ [جدول خلاصه](../../index.md#summary-table) یا [چک‌لیست ارزیابی کاربردی](checklist.md) را ببینید.

</div>

<div class="ast-top10" dir="rtl" lang="fa" markdown="0">

<style>
.ast-top10 { --crit:#c0252b; --high:#d9701b; --med:#b88a00; --navy:#13395c;
  --ink:#1f2937; --muted:#5b6675; --line:#e3e7ee; --card:#ffffff;
  font-family: inherit; color: var(--ink); margin: 0 0 1rem; }
.ast-top10 * { box-sizing: border-box; }

.ast-figure { background:#f7f9fc; border:1px solid var(--line); border-radius:14px;
  padding:14px 16px; margin:0 0 22px; }
.ast-figure svg { width:100%; height:auto; display:block; }
.ast-figcap { font-size:.82rem; color:var(--muted); margin:6px 2px 0; text-align:center; }

.ast-legend { display:flex; flex-wrap:wrap; gap:14px; margin:0 0 18px; font-size:.85rem; }
.ast-legend span { display:inline-flex; align-items:center; gap:7px; color:var(--muted); }
.ast-dot { width:13px; height:13px; border-radius:3px; display:inline-block; }
.ast-dot.crit{background:var(--crit)} .ast-dot.high{background:var(--high)} .ast-dot.med{background:var(--med)}

.ast-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(285px,1fr)); gap:16px; }
.ast-card { position:relative; display:flex; flex-direction:column; background:var(--card);
  border:1px solid var(--line); border-inline-start-width:5px; border-radius:12px; padding:16px 16px 14px;
  text-decoration:none; color:inherit; transition:box-shadow .15s ease, transform .15s ease; }
.ast-card:hover { box-shadow:0 6px 20px rgba(19,57,92,.13); transform:translateY(-2px); }
.ast-card.crit{ border-inline-start-color:var(--crit) } .ast-card.crit .ast-ico,.ast-card.crit .ast-id{color:var(--crit)}
.ast-card.high{ border-inline-start-color:var(--high) } .ast-card.high .ast-ico,.ast-card.high .ast-id{color:var(--high)}
.ast-card.med { border-inline-start-color:var(--med)  } .ast-card.med  .ast-ico,.ast-card.med  .ast-id{color:var(--med)}
.ast-top { display:flex; align-items:center; gap:11px; }
.ast-ico svg { width:30px; height:30px; display:block; }
.ast-id { font-size:.72rem; font-weight:700; letter-spacing:.08em; text-transform:uppercase; direction:ltr; unicode-bidi:isolate; }
.ast-pill { margin-inline-start:auto; font-size:.72rem; font-weight:700;
  color:#fff; padding:3px 9px; border-radius:999px; }
.ast-pill.crit{background:var(--crit)} .ast-pill.high{background:var(--high)} .ast-pill.med{background:var(--med)}
.ast-title { font-size:1.04rem; font-weight:700; color:var(--navy); margin:11px 0 6px; line-height:1.4; }
.ast-desc { font-size:.88rem; line-height:1.7; color:var(--muted); margin:0 0 12px; flex:1; }
.ast-more { font-size:.82rem; font-weight:700; color:var(--navy); }
.ast-card:hover .ast-more { text-decoration:underline; }
</style>

<div class="ast-figure" role="img" aria-label="چرخه عمر مهارت از نگارش و انتشار تا تشخیص و حاکمیت، و این‌که هر ریسک AST در کدام مرحله حمله می‌کند.">
<svg viewBox="0 0 1000 250" xmlns="http://www.w3.org/2000/svg" font-family="inherit">
  <text x="500" y="22" text-anchor="middle" direction="rtl" font-size="16" font-weight="700" fill="#13395c">هر ریسک کجای چرخه عمر مهارت را هدف می‌گیرد</text>

  <rect x="800" y="42" width="179" height="50" rx="10" fill="#13395c"/>
  <rect x="605" y="42" width="179" height="50" rx="10" fill="#13395c"/>
  <rect x="410" y="42" width="179" height="50" rx="10" fill="#13395c"/>
  <rect x="215" y="42" width="179" height="50" rx="10" fill="#13395c"/>
  <rect x="20"  y="42" width="179" height="50" rx="10" fill="#13395c"/>
  <g fill="#ffffff" font-size="14" font-weight="700" text-anchor="middle" direction="rtl">
    <text x="889" y="72">نگارش و انتشار</text>
    <text x="694" y="72">توزیع و نصب</text>
    <text x="499" y="72">بارگذاری و دسترسی</text>
    <text x="304" y="72">اجرا و جداسازی</text>
    <text x="109" y="72">تشخیص و حاکمیت</text>
  </g>

  <g fill="none" stroke="#94a3b8" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
    <path d="M797 61 l-9 6 l9 6"/>
    <path d="M602 61 l-9 6 l9 6"/>
    <path d="M407 61 l-9 6 l9 6"/>
    <path d="M212 61 l-9 6 l9 6"/>
  </g>

  <g font-size="12" font-weight="700" fill="#ffffff" text-anchor="middle" direction="rtl">
    <rect x="804" y="110" width="171" height="24" rx="6" fill="#d9701b"/><text x="889.5" y="126">AST04 · فراداده ناامن</text>
    <rect x="804" y="142" width="171" height="24" rx="6" fill="#c0252b"/><text x="889.5" y="158">AST02 · زنجیره تأمین</text>
    <rect x="609" y="110" width="171" height="24" rx="6" fill="#c0252b"/><text x="694.5" y="126">AST01 · مهارت‌های مخرب</text>
    <rect x="609" y="142" width="171" height="24" rx="6" fill="#b88a00"/><text x="694.5" y="158">AST07 · انحراف به‌روزرسانی</text>
    <rect x="414" y="110" width="171" height="24" rx="6" fill="#d9701b"/><text x="499.5" y="126">AST05 · دستورالعمل بیرونی</text>
    <rect x="414" y="142" width="171" height="24" rx="6" fill="#d9701b"/><text x="499.5" y="158">AST03 · دسترسی بیش از حد</text>
    <rect x="219" y="110" width="171" height="24" rx="6" fill="#d9701b"/><text x="304.5" y="126">AST06 · جداسازی ضعیف</text>
    <rect x="24" y="110" width="171" height="24" rx="6" fill="#b88a00"/><text x="109.5" y="126">AST08 · اسکن ناکارآمد</text>
    <rect x="24" y="142" width="171" height="24" rx="6" fill="#b88a00"/><text x="109.5" y="158">AST09 · نبود حاکمیت</text>
    <rect x="24" y="174" width="171" height="24" rx="6" fill="#b88a00"/><text x="109.5" y="190">AST10 · میان‌پلتفرمی</text>
  </g>

  <g font-size="13" fill="#5b6675" text-anchor="start" direction="rtl">
    <rect x="649" y="222" width="13" height="13" rx="3" fill="#c0252b"/><text x="642" y="233">بحرانی</text>
    <rect x="569" y="222" width="13" height="13" rx="3" fill="#d9701b"/><text x="562" y="233">بالا</text>
    <rect x="499" y="222" width="13" height="13" rx="3" fill="#b88a00"/><text x="492" y="233">متوسط</text>
  </g>
</svg>
<div class="ast-figcap">یک مهارت ممکن است در چند مرحله هدف حمله قرار گیرد؛ نمودار فقط مرحله اصلی هر ریسک را نشان می‌دهد.</div>
</div>

<div class="ast-legend">
  <span><i class="ast-dot crit"></i> بحرانی</span>
  <span><i class="ast-dot high"></i> بالا</span>
  <span><i class="ast-dot med"></i> متوسط</span>
</div>

<div class="ast-grid">

<a class="ast-card crit" href="/www-project-agentic-skills-top-10/translations/fa/ast01.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 8a4 4 0 0 1 4 4v2a4 4 0 0 1-8 0v-2a4 4 0 0 1 4-4z"/><path d="M10 8 8.5 6.5M14 8l1.5-1.5M8 12H4M20 12h-4M8 16l-2 1.5M16 16l2 1.5"/></svg></span>
    <span class="ast-id">AST01</span><span class="ast-pill crit">بحرانی</span>
  </div>
  <div class="ast-title">مهارت‌های مخرب</div>
  <div class="ast-desc">مهارت‌هایی که مشروع به نظر می‌رسند اما بدافزار سرقت اعتبارنامه، پوسته معکوس یا دستورهای متنی‌ای را پنهان کرده‌اند که کنترل عامل را در دست می‌گیرند.</div>
  <div class="ast-more">خواندن AST01 ←</div>
</a>

<a class="ast-card crit" href="/www-project-agentic-skills-top-10/translations/fa/ast02.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M10.5 13.5a3.5 3.5 0 0 0 5 0l2-2a3.5 3.5 0 0 0-5-5l-1 1"/><path d="M13.5 10.5a3.5 3.5 0 0 0-5 0l-2 2a3.5 3.5 0 0 0 5 5l1-1"/></svg></span>
    <span class="ast-id">AST02</span><span class="ast-pill crit">بحرانی</span>
  </div>
  <div class="ast-title">نفوذ به زنجیره تأمین</div>
  <div class="ast-desc">رجیستری‌هایی که منشأ را راستی‌آزمایی نمی‌کنند به مهاجمان امکان انتشار انبوه مهارت، تصاحب حساب و مسموم کردن کانال‌های توزیع را می‌دهند.</div>
  <div class="ast-more">خواندن AST02 ←</div>
</a>

<a class="ast-card high" href="/www-project-agentic-skills-top-10/translations/fa/ast03.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="8" cy="12" r="3.2"/><path d="M11.2 12H20M17 12v3M20 12v2.5"/></svg></span>
    <span class="ast-id">AST03</span><span class="ast-pill high">بالا</span>
  </div>
  <div class="ast-title">مهارت‌های دارای دسترسی بیش از حد</div>
  <div class="ast-desc">مهارت‌هایی با دسترسی بسیار بیشتر از نیاز، که تزریق پرامپت می‌تواند آن‌ها را به سلاحی با شعاع آسیب بسیار بزرگ تبدیل کند.</div>
  <div class="ast-more">خواندن AST03 ←</div>
</a>

<a class="ast-card high" href="/www-project-agentic-skills-top-10/translations/fa/ast04.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M20 4h-7L3 14l7 7 10-10V4z"/><circle cx="16.3" cy="7.7" r="1.3"/></svg></span>
    <span class="ast-id">AST04</span><span class="ast-pill high">بالا</span>
  </div>
  <div class="ast-title">فراداده ناامن</div>
  <div class="ast-desc">فراداده اعتبارسنجی‌نشده و بی‌امضا راه را برای جعل برند، کمتر از واقع نشان دادن دسترسی‌ها و مسموم کردن نتایج جست‌وجو باز می‌کند.</div>
  <div class="ast-more">خواندن AST04 ←</div>
</a>

<a class="ast-card high" href="/www-project-agentic-skills-top-10/translations/fa/ast05.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M14 4h6v6"/><path d="M20 4l-9 9"/><path d="M18 13v6a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h6"/></svg></span>
    <span class="ast-id">AST05</span><span class="ast-pill high">بالا</span>
  </div>
  <div class="ast-title">دستورالعمل‌های بیرونی غیرقابل‌اعتماد</div>
  <div class="ast-desc">مهارت‌هایی که عامل را به مستندات بیرونی می‌فرستند به محتوایی تغییرپذیر و تثبیت‌ناپذیر اعتماد می‌کنند که با راگ‌پول می‌شود آن را به دستورالعمل مخرب تبدیل کرد.</div>
  <div class="ast-more">خواندن AST05 ←</div>
</a>

<a class="ast-card high" href="/www-project-agentic-skills-top-10/translations/fa/ast06.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M4 8V5a1 1 0 0 1 1-1h3M16 4h3a1 1 0 0 1 1 1v3M20 16v3a1 1 0 0 1-1 1h-3M8 20H5a1 1 0 0 1-1-1v-3"/><path d="M10.5 9l3 3-3 3"/></svg></span>
    <span class="ast-id">AST06</span><span class="ast-pill high">بالا</span>
  </div>
  <div class="ast-title">جداسازی ضعیف</div>
  <div class="ast-desc">مهارت‌ها در زمینه امنیتی کامل عامل اجرا می‌شوند؛ بدون سندباکس، هر مهارت راهی بالقوه برای نفوذ به کل سیستم است.</div>
  <div class="ast-more">خواندن AST06 ←</div>
</a>

<a class="ast-card med" href="/www-project-agentic-skills-top-10/translations/fa/ast07.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12a8 8 0 0 1 13.7-5.6L20 8"/><path d="M20 4v4h-4"/><path d="M20 12a8 8 0 0 1-13.7 5.6L4 16"/><path d="M4 20v-4h4"/></svg></span>
    <span class="ast-id">AST07</span><span class="ast-pill med">متوسط</span>
  </div>
  <div class="ast-title">انحراف به‌روزرسانی</div>
  <div class="ast-desc">بدون تثبیت یا راستی‌آزمایی، مهارت‌ها بی‌صدا به سمت نسخه‌های آسیب‌پذیر، یا نسخه‌هایی که تازه مخرب شده‌اند، منحرف می‌شوند.</div>
  <div class="ast-more">خواندن AST07 ←</div>
</a>

<a class="ast-card med" href="/www-project-agentic-skills-top-10/translations/fa/ast08.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="6"/><path d="M20 20l-3.8-3.8"/></svg></span>
    <span class="ast-id">AST08</span><span class="ast-pill med">متوسط</span>
  </div>
  <div class="ast-title">اسکن ناکارآمد</div>
  <div class="ast-desc">اسکنرهای مبتنی بر امضا از پس آمیزه زبان طبیعی و کد برنمی‌آیند؛ به همین دلیل مهارت‌های مخرب از همه بررسی‌های خودکار می‌گذرند.</div>
  <div class="ast-more">خواندن AST08 ←</div>
</a>

<a class="ast-card med" href="/www-project-agentic-skills-top-10/translations/fa/ast09.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l7 3v5c0 4.5-3 7.6-7 9-4-1.4-7-4.5-7-9V6l7-3z"/><path d="M9 12l2 2 4-4"/></svg></span>
    <span class="ast-id">AST09</span><span class="ast-pill med">متوسط</span>
  </div>
  <div class="ast-title">نبود حاکمیت</div>
  <div class="ast-desc">نه سیاهه، نه تأیید، نه ممیزی و نه ابطال؛ لایه‌ای از هوش مصنوعی سایه که تیم‌های امنیت نمی‌توانند آن را ببینند یا کنترل کنند.</div>
  <div class="ast-more">خواندن AST09 ←</div>
</a>

<a class="ast-card med" href="/www-project-agentic-skills-top-10/translations/fa/ast10.html">
  <div class="ast-top">
    <span class="ast-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="9" height="6" rx="1.2"/><rect x="12" y="13" width="9" height="6" rx="1.2"/><path d="M12 8h3.5a2 2 0 0 1 2 2v1.5M12 16H8.5a2 2 0 0 1-2-2v-1.5"/></svg></span>
    <span class="ast-id">AST10</span><span class="ast-pill med">متوسط</span>
  </div>
  <div class="ast-title">بازاستفاده میان‌پلتفرمی</div>
  <div class="ast-desc">با انتقال مهارت میان پلتفرم‌ها، فراداده امنیتی قالب مبدأ از دست می‌رود و شکاف‌هایی قابل بهره‌برداری باز می‌شود.</div>
  <div class="ast-more">خواندن AST10 ←</div>
</a>

</div>
</div>

<div dir="rtl" lang="fa" markdown="1">

---

## جزئیات کامل

هر ریسک صفحه‌ای جداگانه دارد با سناریوهای حمله، اقدام‌های پیشگیرانه، نگاشت به OWASP و MAESTRO، و راهنمایی ویژه هر پلتفرم:

| # | ریسک | شدت |
|---|------|----------|
| [AST01](ast01.md) | مهارت‌های مخرب | بحرانی |
| [AST02](ast02.md) | نفوذ به زنجیره تأمین | بحرانی |
| [AST03](ast03.md) | مهارت‌های دارای دسترسی بیش از حد | بالا |
| [AST04](ast04.md) | فراداده ناامن | بالا |
| [AST05](ast05.md) | دستورالعمل‌های بیرونی غیرقابل‌اعتماد | بالا |
| [AST06](ast06.md) | جداسازی ضعیف | بالا |
| [AST07](ast07.md) | انحراف به‌روزرسانی | متوسط |
| [AST08](ast08.md) | اسکن ناکارآمد | متوسط |
| [AST09](ast09.md) | نبود حاکمیت | متوسط |
| [AST10](ast10.md) | بازاستفاده میان‌پلتفرمی | متوسط |

برای مرور کامل پروژه [صفحه اصلی](../../index.md) را ببینید؛ برای ممیزی عملی از [چک‌لیست امنیتی](checklist.md) استفاده کنید.

</div>
