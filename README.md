# Boureyhan: Research Software

[فارسی](#persian) | **English**

Boureyhan is a Windows application for academic research, from the first question to the finished text. You define the problem and its hypotheses, register your sources, take cards from them, weigh the evidence for and against each hypothesis, and write the text with citations that lead back to the source and its page. Everything is kept in one file on your own computer.

The interface is fully available in Persian and English.

![Defining a new study](image/study.webp)

You can add any number of studies in the same way.

![The study as a book](image/book.webp)

## Download and run

1. Download the zip file from [boureyhan.ir](https://boureyhan.ir) or from the [Releases](https://github.com/afghari/Boureyhan/releases) page.
2. Extract the whole zip into a folder of your choice, even on a flash drive.
3. Run `Boureyhan.exe`. Nothing has to be installed.

Boureyhan needs a 64-bit Windows. The first time, Windows may show a "Windows protected your PC" window, because the program is not digitally signed yet. Click **More info**, then **Run anyway**. Do this only for a file you downloaded from one of the two addresses above.

## Screenshots

The pictures show the Persian interface, with a short sample study of al-Biruni's method.

| Cards taken from the sources | The evidence for each hypothesis |
| --- | --- |
| ![Cards](image/cards.webp) | ![Analysis](image/analysis.webp) |

How everything in the study is connected:

![Graph](image/graph.webp)

The assistant has written a section from the cards, with their citations:

![The assistant beside the text](image/assistant.webp)

## What it does

### Study
- Keep any number of studies in one file: article, book, proposal, thesis, plan, report and other writings.
- Record the method (qualitative, quantitative or mixed), the problem, the questions and a hypothesis for each question.

### Sources
- Register twenty types of sources, from books, articles and theses to manuscripts, interviews, laws, datasets and films.
- Import them from BibTeX, RIS, EndNote and CSL JSON files, by DOI or web address, or from the clipboard.
- Attach PDFs, pictures and other files to a source, read them inside the application and mark them.

### Cards and notes
- Take direct and indirect quotations, abstracts, summaries and free cards, each tied to its source and page.
- Write your own reflections, ideas, questions, conclusions and reminders as notes.

### Analysis
- Place cards and notes for, against or neutral to each hypothesis, give them weight, and record your verdict with its reasoning.
- See what each source says about each hypothesis in the matrix, and how everything is connected in the graph.

### Writing and output
- Write section by section. The sections of an article, a thesis or a book can be made for you.
- Cite a source or a card, and the list of references is written by itself in APA, Chicago, Harvard, MLA or Vancouver style.
- Keep versions of the text before a big change.
- Export the whole study to Word, PDF or plain text.

### Smart eye (OCR)
- Read scanned pages in Persian and English. It is built on [Tesseract](https://github.com/tesseract-ocr/tesseract), with a model tuned further for Persian pages.
- Pages it is unsure about are marked, so you know which ones to check.

## The assistant

The assistant reads the current study, its cards and its analysis, answers your questions, and writes in the text when you ask it to. By default it asks for your permission before each change, shows what it removes and what it writes, and its changes can be undone.

The free version of Boureyhan does not come with an AI service of its own. You can still use this feature with your own ChatGPT or Claude account, or [contact us](mailto:info@boureyhan.ir) for a version equipped with AI specialised in research.

The assistant connects through [Claude Code](https://claude.com/product/claude-code), [Codex](https://openai.com/codex), or any service compatible with OpenAI, such as [OpenRouter](https://openrouter.ai). Its costs are charged by that provider. Whatever the assistant needs from your study is sent to the provider you chose, so take care with confidential research. Everything else works without the assistant.

## Your data

Your studies are kept in a file with the `.std` extension, wherever you save it. The application keeps its own settings in its own folder. To move it to another computer, close it and copy the whole folder, and copy your study files too.

When it starts, Boureyhan asks its website for a newer version and installs it if there is one. Your studies and settings are not touched by an update. With that question it sends a random, nameless key, the version, the operating system and the language, so that we know how many devices use it; nothing of you or your studies is sent, and it can be turned off in the settings.

## Why "Boureyhan"?

This software is named "Boureyhan" in honour of the Persian polymath Abu Rayhan al-Biruni (362–440 AH, 973–1048 CE). He was one of the greatest scholars and sages of his age, who wrote on astronomy, mathematics, geography, history, medicine, mineralogy and the study of other cultures. In Persian his name also appears in the shortened form "Boureyhan", where "Bu" stands for "Abu", as in "Boali" for Abu Ali.

Anyone who has read Biruni's works will see at once that he was a researcher in the truest sense of the word. He compared sources instead of copying them, tested reports against observation and measurement, named his sources, and wrote down where he doubted them. In *al-Athar al-Baqiya an al-Qurun al-Khaliya* ("The Remaining Traces of Past Centuries") he set side by side the calendars, eras and festivals of the Iranians, Greeks, Jews, Christians and Arabs, and reconciled their accounts by weighing each against the others and against astronomical data. In *Kitab al-Hind* he studied India from Indian sources and from what he had learned first-hand, and he also calculated the radius of the Earth from the height of a mountain.

The software bears his name in tribute to this way of working: sources gathered with care, every claim tied to its source and page, and the researcher's own judgement left in charge.

The first Boureyhan appeared in 2012, in Persian only. Version 2 has been written anew.

## License

Boureyhan is not open source; this repository is only for introducing and downloading the application.

Boureyhan is currently free for non-commercial use. This is no guarantee that it will always be free, or that future versions will come under the same terms. For other uses, please get in touch.

## Contact

- Website: [boureyhan.ir](https://boureyhan.ir)
- Email: [info@boureyhan.ir](mailto:info@boureyhan.ir)
- Author: [afghari.ir](https://www.afghari.ir)
- Contact me: [mohammad.afghari@gmail.com](mailto:mohammad.afghari@gmail.com)

All intellectual property rights of this software belong to [Dr Mohammad Afghari](https://www.afghari.ir), a software engineer, a graduate of the Ph.D. and postdoctoral programmes in Iranian history at the University of Isfahan, and a second-doctorate candidate at the Faculty of World Studies, University of Tehran.

---

<a id="persian"></a>

<div dir="rtl">

# بوریحان، نرم‌افزار روش تحقیق

بوریحان یک برنامه ویندوز برای کار پژوهشی است، از نخستین پرسش تا متن پایانی. مسئله و فرضیه‌ها را تعریف می‌کنید، منابع را ثبت می‌کنید، از آن‌ها فیش برمی‌دارید، شواهد موافق و مخالف هر فرضیه را می‌سنجید و متن را با ارجاع‌هایی می‌نویسید که به منبع و صفحه آن می‌رسند. همه چیز در یک فایل روی کامپیوتر خودتان می‌ماند.

برنامه کاملا به دو زبان فارسی و انگلیسی است.

![تعریف پژوهش جدید](image/study.webp)

هر تعداد پژوهش را می‌توانید به همین روش اضافه کنید.

![پژوهش به شکل کتاب](image/book.webp)

## دانلود و اجرا

۱. فایل زیپ را از [boureyhan.ir](https://boureyhan.ir) یا صفحه [Releases](https://github.com/afghari/Boureyhan/releases) بگیرید.

۲. کل زیپ را در پوشه‌ای که دوست دارید باز کنید، حتی روی فلش.

۳. فایل `Boureyhan.exe` را اجرا کنید. به نصب نیاز ندارد.

بوریحان به ویندوز ۶۴ بیتی نیاز دارد. بار اول شاید ویندوز پنجره «Windows protected your PC» را نشان بدهد، چون برنامه هنوز امضای دیجیتال ندارد. روی **More info** و سپس **Run anyway** کلیک کنید. این کار را فقط برای فایلی انجام دهید که از یکی از دو نشانی بالا گرفته‌اید.

## تصاویر برنامه

| فیش‌های برداشته‌شده از منابع | شواهد هر فرضیه |
| --- | --- |
| ![فیش‌ها](image/cards.webp) | ![تحلیل](image/analysis.webp) |

گراف پژوهش، که نشان می‌دهد همه چیز چگونه به هم وصل است:

![گراف](image/graph.webp)

دستیار بخشی را از روی فیش‌ها و با ارجاع به آن‌ها نوشته است:

![دستیار کنار متن](image/assistant.webp)

## امکانات

### پژوهش
- هر تعداد پژوهش را در یک فایل نگه دارید: مقاله، کتاب، پروپوزال، پایان‌نامه، طرح، گزارش و نوشته‌های دیگر.
- روش (کیفی، کمی یا ترکیبی)، مسئله، پرسش‌ها و فرضیه هر پرسش را ثبت کنید.

### منابع
- بیست نوع منبع را ثبت کنید، از کتاب و مقاله و پایان‌نامه تا دست‌نوشته، مصاحبه، قانون، مجموعه داده و فیلم.
- منابع را از فایل‌های BibTeX، RIS، EndNote و CSL JSON، با DOI یا نشانی وب، یا از متن کپی‌شده وارد کنید.
- فایل PDF، تصویر و فایل‌های دیگر را به منبع پیوست کنید، درون برنامه بخوانید و حاشیه بنویسید.

### فیش و یادداشت
- نقل مستقیم و غیرمستقیم، چکیده، خلاصه و فیش آزاد بردارید؛ هر کدام به منبع و صفحه خود وصل است.
- تامل، ایده، پرسش، نتیجه و یادآور خود را به صورت یادداشت بنویسید.

### تحلیل
- فیش‌ها و یادداشت‌ها را موافق، مخالف یا ممتنع زیر هر فرضیه بگذارید، به آن‌ها وزن بدهید و حکم خود را با استدلالش ثبت کنید.
- در ماتریس ببینید هر منبع درباره هر فرضیه چه می‌گوید و در گراف ببینید همه چیز چگونه به هم وصل است.

### نگارش و خروجی
- متن را بخش به بخش بنویسید. بخش‌های مقاله، پایان‌نامه یا کتاب می‌تواند خودکار ساخته شود.
- به منبع یا فیش ارجاع دهید تا فهرست منابع خودش به سبک APA، Chicago، Harvard، MLA یا Vancouver نوشته شود.
- پیش از تغییر بزرگ، از متن نسخه نگه دارید.
- کل پژوهش را به Word، PDF یا متن ساده خروجی بگیرید.

### چشم هوشمند (OCR)
- صفحه‌های اسکن‌شده فارسی و انگلیسی را به متن تبدیل کنید. چشم هوشمند بر پایه [Tesseract](https://github.com/tesseract-ocr/tesseract) است، با مدلی که برای صفحه‌های فارسی بیشتر آموزش دیده است.
- صفحه‌هایی که از آن‌ها مطمئن نیست علامت می‌خورند تا بدانید کدام را باید بازبینی کنید.

## دستیار هوشمند

دستیار پژوهش جاری، فیش‌ها و تحلیل شما را می‌خواند، به پرسش‌ها پاسخ می‌دهد و اگر بخواهید در متن می‌نویسد. در حالت معمول پیش از هر تغییر اجازه می‌گیرد، نشان می‌دهد چه چیزی را برمی‌دارد و چه چیزی را می‌نویسد، و تغییرهایش برگشت‌پذیر است.

بوریحان در نسخه رایگان از ارائه API هوش مصنوعی معذور است. با این حال شما می‌توانید با استفاده از اکانت ChatGPT یا Claude خود همچنان از این امکان نرم‌افزار استفاده کنید، یا برای دریافت نسخه مجهز به هوش مصنوعی تخصصی پژوهشگری با ما [تماس بگیرید](mailto:info@boureyhan.ir).

دستیار از راه این‌ها وصل می‌شود: [Claude Code](https://claude.com/product/claude-code)، [Codex](https://openai.com/codex) یا هر سرویس سازگار با OpenAI مانند [OpenRouter](https://openrouter.ai). هزینه آن را همان ارائه‌دهنده می‌گیرد. هر چه از پژوهش برای پاسخ لازم باشد برای ارائه‌دهنده‌ای که انتخاب کرده‌اید فرستاده می‌شود؛ پس در پژوهش محرمانه احتیاط کنید. بقیه برنامه بدون دستیار هم کار می‌کند.

## داده‌های شما

پژوهش‌ها در فایلی با پسوند `.std` می‌مانند، هر جا که خودتان ذخیره کنید. تنظیمات برنامه در پوشه خودش است. برای بردن برنامه به کامپیوتر دیگر، آن را ببندید و کل پوشه را کپی کنید؛ فایل‌های پژوهش را هم جداگانه ببرید.

بوریحان هر بار که باز می‌شود، بررسی می‌کند که نسخه تازه‌ای منتشر شده است یا نه و در صورت وجود، آن را خودکار نصب می‌کند. پژوهش‌ها و تنظیمات شما در به‌روزرسانی تغییری نمی‌کنند. هنگام این بررسی، یک کلید تصادفی و بی‌نام همراه با شماره نسخه، سیستم‌عامل و زبان برنامه فرستاده می‌شود تا بدانیم چند دستگاه از بوریحان استفاده می‌کنند. هیچ اطلاعاتی از شما و پژوهش‌هایتان فرستاده نمی‌شود و می‌توانید این شمارش را در تنظیمات خاموش کنید.

## وجه تسمیه

این نرم‌افزار به افتخار دانشمند ایرانی ابوریحان بیرونی (۳۶۲–۴۴۰ هجری قمری، ۹۷۳–۱۰۴۸ میلادی) «بوریحان» نام گرفته است. او یکی از بزرگ‌ترین فرزانگان روزگار خود بود که در نجوم، ریاضیات، جغرافیا، تاریخ، پزشکی، کانی‌شناسی و شناخت فرهنگ‌های دیگر قلم زد. نام او در فارسی به‌صورت کوتاه‌شده «بوریحان» نیز می‌آید و «بو» همان «ابو» است، مانند «بوعلی» برای ابوعلی.

هر که آثار بیرونی را خوانده باشد بی‌درنگ درمی‌یابد که او به معنای واقعی کلمه پژوهشگر بود. وی منابع را با هم می‌سنجید و از آن‌ها صرفاً رونویسی نمی‌کرد، گزارش‌ها را با مشاهده و اندازه‌گیری می‌آزمود، منابعش را نام می‌برد و جاهایی را که به آن‌ها شک داشت می‌نوشت. در *آثار الباقیه عن القرون الخالیه* گاه‌شماری‌ها، تاریخ‌ها و جشن‌های ایرانیان، یونانیان، یهودیان، مسیحیان و اعراب را کنار هم نهاد و روایت‌هایشان را با سنجیدن یکدیگر و با داده‌های نجومی سامان داد. در *تحقیق ما للهند* هند را از روی منابع هندی و آموخته‌های خود از نزدیک بررسی کرد، و شعاع زمین را نیز از روی ارتفاع یک کوه محاسبه کرد.

نام بیرونی به پاس همین شیوه کار بر این نرم‌افزار نهاده شده است: منابعی که با دقت گردآوری شوند، هر ادعایی که به منبع و صفحه خود پیوسته باشد، و داوری خود پژوهشگر که همچنان در دست او بماند.

نخستین بوریحان در سال ۲۰۱۲ و تنها به فارسی منتشر شد. نسخه ۲ از نو نوشته شده است.

## مجوز

بوریحان متن‌باز نیست؛ این ریپو فقط برای معرفی و دانلود برنامه است.

بوریحان اکنون برای استفاده غیرتجاری رایگان است. این به معنی تضمین رایگان ماندن آن برای همیشه، یا انتشار نسخه‌های بعدی با همین شرایط نیست. برای استفاده‌های دیگر با ما تماس بگیرید.

## تماس

- سایت: [boureyhan.ir](https://boureyhan.ir)
- ایمیل: [info@boureyhan.ir](mailto:info@boureyhan.ir)
- پدیدآور: [afghari.ir](https://www.afghari.ir)
- تماس با من: [mohammad.afghari@gmail.com](mailto:mohammad.afghari@gmail.com)

همه حقوق مالکیت فکری این نرم‌افزار متعلق به دکتر [محمد افقری](https://www.afghari.ir)، مهندس نرم‌افزار، دانش‌آموخته دکتری و پسادکتری تاریخ ایران از دانشگاه اصفهان و کاندیدای دکتری دوم دانشکده مطالعات جهان دانشگاه تهران است.

</div>
