
# SHOCK

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#09090e">
<meta name="description" content="SHOCK؛ آرشیو پرونده‌های عجیب علمی، تاریخی و اسرار ذهن. ساخته شده توسط امیرحسین مواظب.">
<title>SHOCK | آرشیو پرونده‌های محرمانه</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800;900&display=swap');

:root{
 --bg:#09090e;
 --panel:#111119;
 --panel2:#171721;
 --green:#baff00;
 --yellow:#ffe600;
 --purple:#ad69ff;
 --white:#f4f3fa;
 --muted:#9997a9;
 --line:#ffffff16;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 margin:0;background:var(--bg);color:var(--white);
 font-family:Vazirmatn,sans-serif;
}
button,input{font-family:inherit}
button{cursor:pointer}
a{text-decoration:none;color:inherit}
::selection{background:var(--green);color:#000}

/* HEADER */
header{
 position:sticky;top:0;z-index:20;
 background:#09090eed;backdrop-filter:blur(16px);
 border-bottom:1px solid var(--line);
}
.nav{
 max-width:1200px;margin:auto;padding:14px 22px;
 display:flex;align-items:center;justify-content:space-between;
}
.brand{
 font-size:30px;font-weight:900;letter-spacing:5px;
 color:var(--green);
 text-shadow:0 0 20px #baff0040;
}
.brand span{color:var(--purple)}
.nav-links{display:flex;gap:25px;font-size:12px;color:var(--muted)}
.nav-links a:hover{color:var(--green)}
.status{
 font-size:10px;color:var(--green);
 border:1px solid #baff0040;padding:7px 10px;
 border-radius:5px;
}

/* HERO */
.hero{
 max-width:1200px;margin:auto;padding:90px 22px 65px;
 position:relative;overflow:hidden;
}
.hero:after{
 content:"";position:absolute;
 width:300px;height:300px;left:5%;top:0;
 background:var(--purple);filter:blur(150px);opacity:.16;
 pointer-events:none;
}
.eyebrow{
 display:inline-flex;align-items:center;gap:9px;
 border:1px solid #baff0045;color:var(--green);
 padding:8px 13px;font-size:11px;border-radius:4px;
}
.dot{
 width:7px;height:7px;border-radius:50%;
 background:var(--green);box-shadow:0 0 12px var(--green);
}
.hero h1{
 font-size:clamp(65px,12vw,125px);
 line-height:1;margin:25px 0 12px;
 letter-spacing:7px;font-weight:900;
}
.hero h1 span{
 color:var(--green);
 text-shadow:0 0 35px #baff0050;
}
.subtitle{
 font-size:14px;color:var(--purple);
 letter-spacing:3px;direction:ltr;text-align:right;
}
.hero-desc{
 max-width:570px;color:var(--muted);
 font-size:13px;line-height:2.4;margin-top:25px;
}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:27px}
.btn{
 padding:12px 21px;border-radius:5px;
 border:1px solid transparent;font-weight:700;
 font-size:12px;transition:.2s;
}
.primary{background:var(--green);color:#09090e}
.primary:hover{box-shadow:0 0 25px #baff0060;transform:translateY(-3px)}
.secondary{background:#ffffff08;color:white;border-color:var(--line)}
.secondary:hover{border-color:var(--purple)}
.stamp{
 position:absolute;left:30px;bottom:55px;
 border:3px solid #ad69ff55;color:#ad69ff;
 transform:rotate(-13deg);padding:10px 17px;
 font-size:18px;font-weight:900;letter-spacing:3px;
 opacity:.7;
}

/* STATS */
.stats{
 max-width:1150px;margin:0 auto 30px;padding:0 22px;
 display:grid;grid-template-columns:repeat(3,1fr);gap:12px;
}
.stat{
 background:var(--panel);border:1px solid var(--line);
 padding:18px;border-radius:7px;
}
.stat strong{font-size:25px;color:var(--green);display:block}
.stat small{color:var(--muted);font-size:11px}

/* SECTIONS */
.section{max-width:1150px;margin:auto;padding:48px 22px}
.section-head{
 display:flex;align-items:center;justify-content:space-between;
 gap:15px;flex-wrap:wrap;margin-bottom:25px;
}
.section-head h2{font-size:23px;margin:0}
.section-head h2 span{color:var(--green)}
.label{
 font-size:10px;color:var(--purple);letter-spacing:2px;
 direction:ltr;
}
.notice{
 background:#baff0009;border:1px solid #baff0030;
 padding:15px;border-radius:6px;
 color:#d5d5c7;font-size:12px;line-height:2.2;
 margin-bottom:22px;
}
.notice b{color:var(--green)}
.search{
 width:100%;padding:14px 17px;
 background:var(--panel);border:1px solid var(--line);
 border-radius:6px;color:white;font-size:13px;
 outline:none;margin-bottom:18px;
}
.search:focus{border-color:var(--green)}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:23px}
.filter{
 background:transparent;border:1px solid var(--line);
 color:var(--muted);padding:8px 14px;border-radius:4px;
 font-size:11px;
}
.filter:hover,.filter.active{
 color:#111;background:var(--green);border-color:var(--green);
}

/* FILE CARDS */
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.card{
 background:var(--panel);border:1px solid var(--line);
 border-radius:7px;overflow:hidden;transition:.25s;
}
.card:hover{
 transform:translateY(-5px);
 border-color:#baff0060;
 box-shadow:0 12px 35px #0005;
}
.card-art{
 height:145px;position:relative;
 display:grid;place-items:center;
 font-size:52px;overflow:hidden;
 background:radial-gradient(circle at center,#372253,#15131e 70%);
}
.card:nth-child(3n+2) .card-art{
 background:radial-gradient(circle at center,#363016,#17151b 70%);
}
.card:nth-child(3n) .card-art{
 background:radial-gradient(circle at center,#123c31,#14161d 70%);
}
.card-art:after{
 content:"";position:absolute;inset:0;
 background:repeating-linear-gradient(0deg,transparent 0px,transparent 3px,#ffffff05 4px);
 pointer-events:none;
}
.card-id{
 position:absolute;top:12px;right:12px;
 color:var(--green);font-size:10px;direction:ltr;
}
.classified{
 position:absolute;bottom:11px;left:11px;
 border:1px solid #ad69ff90;color:var(--purple);
 padding:3px 7px;font-size:9px;font-weight:900;
 transform:rotate(-6deg);
}
.card-body{padding:16px}
.card-category{font-size:10px;color:var(--purple)}
.card h3{font-size:16px;margin:9px 0}
.card p{font-size:11px;line-height:2.1;color:var(--muted);min-height:45px}
.card-bottom{
 display:flex;align-items:center;justify-content:space-between;
 border-top:1px solid var(--line);padding-top:13px;margin-top:12px;
}
.read{
 background:none;border:0;color:var(--green);
 font-size:11px;font-weight:800;
}
.card-date{font-size:9px;color:#777}
.empty{display:none;text-align:center;padding:35px;color:var(--muted)}

/* FEATURE */
.feature{
 background:linear-gradient(110deg,#241333,#11111b);
 border:1px solid #ad69ff50;border-radius:9px;
 padding:27px;display:flex;justify-content:space-between;
 align-items:center;gap:20px;
}
.feature h3{margin:8px 0;font-size:20px}
.feature p{font-size:12px;color:var(--muted);line-height:2}
.feature-icon{font-size:65px}
.purple-text{color:var(--purple)}

/* ABOUT */
.about{
 background:var(--panel);border:1px solid var(--line);
 padding:25px;border-radius:8px;
}
.about h3{color:var(--green)}
.about p{font-size:12px;color:var(--muted);line-height:2.5}
.about strong{color:var(--purple)}

/* MODAL */
.modal{
 display:none;position:fixed;inset:0;z-index:50;
 background:#000d;backdrop-filter:blur(9px);
 align-items:center;justify-content:center;padding:15px;
}
.modal.show{display:flex}
.modal-content{
 width:100%;max-width:720px;max-height:90vh;
 overflow:auto;background:#111119;
 border:1px solid #ad69ff65;border-radius:9px;
 padding:24px;
}
.modal-top{
 display:flex;justify-content:space-between;
 align-items:center;gap:10px;
}
.close{
 background:#ffffff12;border:1px solid var(--line);
 color:white;padding:8px 13px;border-radius:4px;
}
.modal-id{font-size:11px;color:var(--green);direction:ltr}
.modal-content h2{font-size:25px;margin:20px 0 12px}
.modal-content p{
 color:#c3c0d0;font-size:13px;line-height:2.5;
}
.modal-section{
 border-right:3px solid var(--purple);
 padding:5px 13px;margin:22px 0;
}
.modal-section h3{font-size:14px;color:var(--green)}
.modal-section p{margin:5px 0}
.modal-section.evidence{border-color:var(--green)}
.modal-section.conclusion{border-color:var(--yellow)}
.modal-section h3.yellow{color:var(--yellow)}
.modal-note{
 background:#ad69ff0d;border:1px solid #ad69ff35;
 padding:13px;border-radius:5px;font-size:11px;
 line-height:2.2;color:#d4c7ec;
}
footer{
 border-top:1px solid var(--line);
 text-align:center;padding:32px 15px;
 color:var(--muted);font-size:11px;line-height:2.5;
}
footer strong{color:var(--green)}
footer .signature{color:var(--purple);font-weight:800}

@media(max-width:800px){
 .grid{grid-template-columns:repeat(2,1fr)}
 .stamp{display:none}
}
@media(max-width:520px){
 .grid{grid-template-columns:1fr}
 .nav-links{gap:12px;font-size:10px}
 .status{display:none}
 .hero{padding-top:65px}
 .stats{gap:7px}
 .stat{padding:12px}
 .stat strong{font-size:20px}
 .feature{flex-direction:column;align-items:flex-start}
 .modal-content{padding:17px}
}
</style>
</head>

<body>

<header>
 <nav class="nav">
  <a href="#" class="brand">SH<span>O</span>CK.</a>
  <div class="nav-links">
   <a href="#home">خانه</a>
   <a href="#archive">آرشیو</a>
   <a href="#about">درباره</a>
  </div>
  <span class="status">● SYSTEM ONLINE</span>
 </nav>
</header>

<main>

<!-- HERO -->
<section class="hero" id="home">
 <span class="eyebrow"><span class="dot"></span> آرشیو دیجیتال پرونده‌های ناشناخته</span>

 <h1>SH<span>O</span>CK.</h1>
 <div class="subtitle">THE CLASSIFIED ARCHIVE</div>

 <p class="hero-desc">
  بعضی اتفاقات آن‌قدر عجیب‌اند که باورکردنشان سخت است.
  اینجا به سراغ پرونده‌هایی می‌رویم که تاریخ، علم و ذهن انسان را
  به چالش می‌کشند. حقیقت را پیدا کن؛ نه فقط عجیب‌ترین داستان را.
 </p>

 <div class="hero-actions">
  <a href="#archive" class="btn primary">ورود به آرشیو ←</a>
  <a href="#about" class="btn secondary">درباره پروژه</a>
 </div>

 <div class="stamp">CLASSIFIED</div>
</section>

<!-- STATS -->
<div class="stats">
 <div class="stat"><strong id="fileCount">010</strong><small>پرونده ثبت‌شده</small></div>
 <div class="stat"><strong>02</strong><small>دسته اصلی</small></div>
 <div class="stat"><strong>∞</strong><small>سؤال بی‌پاسخ</small></div>
</div>

<!-- ARCHIVE -->
<section class="section" id="archive">
 <div class="section-head">
  <h2>آرشیو <span>پرونده‌ها</span></h2>
  <span class="label">DATABASE / 001-010</span>
 </div>

 <div class="notice">
  <b>اطلاعیه آرشیو:</b>
  پرونده‌ها بر اساس گزارش‌ها و شواهد تاریخی و علمی تهیه شده‌اند.
  میان واقعیت، فرضیه و افسانه تفاوت وجود دارد.
 </div>

 <input class="search" id="search" type="search"
 placeholder="جست‌وجوی نام پرونده، مکان یا موضوع...">

 <div class="filters">
  <button class="filter active" data-filter="all">همه پرونده‌ها</button>
  <button class="filter" data-filter="history">تاریخی</button>
  <button class="filter" data-filter="science">علمی</button>
  <button class="filter" data-filter="mind">ذهن و انسان</button>
 </div>

 <div class="grid" id="grid"></div>
 <div class="empty" id="empty">پرونده‌ای با این مشخصات پیدا نشد.</div>
</section>

<!-- FEATURE -->
<section class="section">
 <div class="feature">
  <div>
   <span class="label">SPECIAL INVESTIGATION</span>
   <h3>هر معما، یک دنیای تازه</h3>
   <p>
    هدف SHOCK فقط تعریف داستان‌های عجیب نیست؛
    ما دنبال شواهد، بررسی نظریه‌ها و رسیدن به توضیح‌های قابل‌اعتماد هستیم.
   </p>
   <a href="#archive" class="btn primary">مشاهده پرونده‌ها</a>
  </div>
  <div class="feature-icon">⌕</div>
 </div>
</section>

<!-- ABOUT -->
<section class="section" id="about">
 <div class="section-head">
  <h2>درباره <span>SHOCK</span></h2>
  <span class="label">ABOUT THE PROJECT</span>
 </div>
 <div class="about">
  <h3>به دنیای ناشناخته‌ها خوش آمدی.</h3>
  <p>
   SHOCK یک پروژه مستقل برای بررسی پرونده‌های عجیب علمی،
   تاریخی و معماهای ذهن انسان است.
   ما تلاش می‌کنیم هر موضوع را با دیدگاه انتقادی،
   منابع معتبر و تفکیک واقعیت از حدس بررسی کنیم.
  </p>
  <p>
   بنیان‌گذار و سازنده:
   <strong>امیرحسین مواظب</strong>
  </p>
  <p>نسخه 1.0 | SHOCK DIGITAL ARCHIVE</p>
 </div>
</section>

</main>

<footer>
 <div class="signature">SHOCK — THE CLASSIFIED ARCHIVE</div>
 ساخته شده توسط <strong>امیرحسین مواظب</strong>
 <br>
 هر حقیقتی، یک شوک تازه!
</footer>

<!-- DETAIL MODAL -->
<div class="modal" id="modal">
 <div class="modal-content">
  <div class="modal-top">
   <span class="modal-id" id="modalId">FILE 001</span>
   <button class="close" id="close">بستن ✕</button>
  </div>
  <div id="modalContent"></div>
 </div>
</div>

<script>
const files = [
{
 id:"001",title:"کشتی بدون سرنشین",
 category:"history",categoryName:"پرونده تاریخی",
 icon:"🚢",date:"۱۸۷۲",
 description:"کشتی‌ای در اقیانوس پیدا شد که خدمه‌اش ناپدید شده بودند.",
 intro:"در دسامبر ۱۸۷۲ کشتی تجاری مری سلست در اقیانوس اطلس پیدا شد. کشتی شناور بود، اما هیچ‌یک از افراد حاضر در آن پیدا نشدند.",
 story:"کشتی Mary Celeste از نیویورک به سمت اروپا حرکت کرده بود. وقتی کشتی دیگری آن را در دریا پیدا کرد، خدمه‌ای در آن حضور نداشتند. کشتی همچنان قابلیت شناور ماندن داشت و محموله اصلی آن نیز تا حد زیادی باقی مانده بود. قایق نجات کشتی در دسترس نبود.",
 evidence:"گزارش‌های رسمی آن زمان، ثبت کشتی و مدارک مربوط به بار و مسیر سفر، وجود کشتی و ناپدیدشدن خدمه را تأیید می‌کنند.",
 theories:"فرضیه‌هایی مانند نگرانی از ورود آب، بخار ناشی از الکل صنعتی موجود در محموله و تصمیم به ترک موقت کشتی مطرح شده‌اند. هیچ‌کدام به شکل قطعی ثابت نشده‌اند.",
 conclusion:"ناپدیدشدن خدمه واقعیت تاریخی دارد؛ اما علت دقیق ترک کشتی هنوز مشخص نیست. داستان‌های فراطبیعی درباره آن شواهد قابل اتکایی ندارند.",
 source:"Britannica — Mary Celeste"
},
{
 id:"002",title:"سیگنال WOW!",
 category:"science",categoryName:"پرونده علمی",
 icon:"📡",date:"۱۹۷۷",
 description:"یک سیگنال رادیویی غیرعادی ثبت شد؛ منشأ آن هنوز قطعی مشخص نیست.",
 intro:"در ۱۵ اوت ۱۹۷۷ تلسکوپ رادیویی Big Ear در آمریکا سیگنالی غیرمعمول ثبت کرد که بعدها با نام Wow! Signal شناخته شد.",
 story:"جری امان، اخترشناس داوطلب، هنگام بررسی خروجی چاپی داده‌ها به الگویی غیرمعمول برخورد کرد و کنار آن عبارت WOW را نوشت. این سیگنال حدود ۷۲ ثانیه در داده‌های تلسکوپ دیده شد.",
 evidence:"داده‌های اصلی ثبت‌شده از تلسکوپ وجود یک سیگنال قوی و باریک‌باند را نشان می‌دهند. این سیگنال هرگز به شکل قطعی دوباره مشاهده نشد.",
 theories:"منشأ طبیعی، تداخل زمینی و منابع نجومی مختلف بررسی شده‌اند. هیچ توضیح نهایی و مورد توافقی وجود ندارد.",
 conclusion:"این سیگنال یک مشاهده رادیویی واقعی است؛ اما مدرکی برای ارتباط با موجودات فرازمینی نیست.",
 source:"Ohio State University Radio Observatory"
},
{
 id:"003",title:"کتاب رمزآلود وینیچ",
 category:"history",categoryName:"پرونده تاریخی",
 icon:"📜",date:"قرن پانزدهم",
 description:"نسخه خطی عجیبی با نوشته‌ها و تصاویر گیاهان ناشناخته.",
 intro:"دست‌نوشته وینیچ یکی از معروف‌ترین نسخه‌های خطی رمزآلود دنیاست؛ کتابی که متن آن هنوز به طور قطعی خوانده نشده است.",
 story:"این نسخه خطی شامل نوشته‌هایی با الفبایی ناشناخته و تصاویر گیاهان، نمودارهای نجومی و شکل‌های انسانی است. بررسی کربن‌سنجی نشان داده که پوست آن به اوایل قرن پانزدهم تعلق دارد.",
 evidence:"نسخه اصلی در کتابخانه Beinecke دانشگاه Yale نگهداری می‌شود. آزمایش‌های تاریخ‌گذاری، قدمت پوست کتاب را بررسی کرده‌اند.",
 theories:"زبان ناشناخته، رمزگذاری، متن ساختگی و حتی سیستم نوشتاری ویژه از نظریه‌های مطرح هستند.",
 conclusion:"قدمت نسخه خطی مشخص شده، اما معنای نوشته‌ها و هدف دقیق نگارش آن همچنان محل پژوهش است.",
 source:"Yale University — Beinecke Library"
},
{
 id:"004",title:"کامپیوتر باستانی",
 category:"science",categoryName:"پرونده علمی",
 icon:"⚙️",date:"حدود ۲۰۰۰ سال پیش",
 description:"دستگاهی مکانیکی از یونان باستان برای محاسبات نجومی.",
 intro:"دستگاه آنتیکیترا یکی از شگفت‌انگیزترین آثار مکانیکی کشف‌شده از دوران باستان است.",
 story:"این دستگاه در یک کشتی غرق‌شده نزدیک جزیره آنتیکیترا کشف شد. داخل آن چرخ‌دنده‌های برنزی پیچیده‌ای وجود داشت که برای محاسبه و نمایش چرخه‌های نجومی به کار می‌رفتند.",
 evidence:"قطعات برنزی، نوشته‌های حک‌شده و بررسی تصویربرداری از داخل دستگاه، عملکرد پیچیده آن را آشکار کرده‌اند.",
 theories:"پژوهش‌ها نشان می‌دهند که این ابزار برای مدل‌سازی چرخه‌های نجومی و پیش‌بینی برخی رویدادهای آسمانی طراحی شده بود.",
 conclusion:"این دستگاه یک ابزار محاسباتی واقعی و بسیار پیشرفته برای زمان خودش بوده است؛ نه یک فناوری متعلق به آینده.",
 source:"Nature — Antikythera Mechanism Research"
},
{
 id:"005",title:"راز گذرگاه دیاتلوف",
 category:"history",categoryName:"پرونده تاریخی",
 icon:"🏔️",date:"۱۹۵۹",
 description:"حادثه مرموز یک گروه کوهنورد در کوهستان اورال.",
 intro:"در سال ۱۹۵۹ گروهی از کوهنوردان در منطقه‌ای دورافتاده از کوهستان اورال با حادثه‌ای مرگبار روبه‌رو شدند.",
 story:"گروه ایگور دیاتلوف در یک سفر کوهستانی درگذشتند. شرایط محل اردو و تصمیم به ترک چادر باعث شد این حادثه برای سال‌ها موضوع بحث و بررسی باشد.",
 evidence:"گزارش‌های رسمی، تصاویر محل و پژوهش‌های بعدی درباره شرایط جغرافیایی و آب‌وهوایی منطقه وجود دارند.",
 theories:"پژوهش‌های جدید، از جمله مطالعه‌ای در سال ۲۰۲۱، احتمال وقوع بهمن تخته‌ای کوچک را بررسی کرده‌اند. شرایط سخت محیطی نیز نقش مهمی داشته است.",
 conclusion:"این حادثه دیگر الزاماً یک معمای فراطبیعی نیست. توضیح بهمن یکی از فرضیه‌های علمی مهم و پشتیبانی‌شده است، هرچند همه جزئیات قطعی نیستند.",
 source:"Communications Earth & Environment, 2021"
},
{
 id:"006",title:"انفجار عظیم تونگوسکا",
 category:"science",categoryName:"پرونده علمی",
 icon:"☄️",date:"۱۹۰۸",
 description:"انفجاری بزرگ در سیبری که جنگل‌های گسترده‌ای را تحت تأثیر قرار داد.",
 intro:"صبح ۳۰ ژوئن ۱۹۰۸ انفجاری عظیم در منطقه تونگوسکا در سیبری رخ داد.",
 story:"انفجار در ارتفاع جو رخ داد و موج آن درختان بسیاری را در منطقه‌ای وسیع خواباند. این رویداد یکی از مهم‌ترین نمونه‌های برخورد اجرام کیهانی با جو زمین است.",
 evidence:"گزارش‌های شاهدان، بررسی آثار تخریب جنگل و پژوهش‌های زمین‌شناسی و جوی وجود انفجار را تأیید می‌کنند.",
 theories:"مهم‌ترین توضیح علمی، انفجار هوایی یک جرم کیهانی مانند سیارک یا دنباله‌دار در جو زمین است.",
 conclusion:"مدل انفجار هوایی جرم کیهانی با شواهد موجود سازگار است؛ اما ماهیت دقیق جسم و جزئیات آن کاملاً مشخص نیست.",
 source:"NASA — Tunguska Event"
},
{
 id:"007",title:"ماجرای رقص سال ۱۵۱۸",
 category:"mind",categoryName:"پرونده ذهن و انسان",
 icon:"💃",date:"۱۵۱۸",
 description:"گزارش تاریخی از پدیده رقص گسترده در شهر استراسبورگ.",
 intro:"در تابستان سال ۱۵۱۸ گزارش‌هایی از رقص مداوم شماری از مردم در استراسبورگ منتشر شد.",
 story:"اسناد تاریخی از افرادی سخن می‌گویند که در خیابان‌ها به شکلی غیرمعمول می‌رقصیدند. جزئیات دقیق تعداد افراد و مدت این رویداد در منابع مختلف یکسان نیست.",
 evidence:"گزارش‌های تاریخی و اسناد اداری آن دوران درباره این رویداد مورد بررسی پژوهشگران قرار گرفته‌اند.",
 theories:"استرس اجتماعی، شرایط فرهنگی و پدیده‌های روان‌شناختی جمعی از توضیحات پیشنهادی هستند. فرضیه مسمومیت غذایی نیز مطرح شده، اما اثبات قطعی نشده است.",
 conclusion:"اصل گزارش تاریخی شناخته شده است، ولی علت دقیق آن و حتی برخی جزئیات رویداد همچنان محل اختلاف پژوهشگران است.",
 source:"Historical research on the Dancing Plague of 1518"
},
{
 id:"008",title:"چراغ‌های هسدالن",
 category:"science",categoryName:"پرونده علمی",
 icon:"💡",date:"دهه ۱۹۸۰ تا امروز",
 description:"نورهای غیرمعمول گزارش‌شده در دره‌ای در کشور نروژ.",
 intro:"در دره هسدالن نروژ، گزارش‌هایی از مشاهده نورهای غیرعادی در آسمان وجود دارد.",
 story:"مشاهدات این نورها از دهه ۱۹۸۰ مورد توجه قرار گرفت. پژوهشگران با تجهیزات مختلف تلاش کردند ویژگی‌های نوری و الکترومغناطیسی آن‌ها را ثبت کنند.",
 evidence:"برخی مشاهدات با ابزارهای علمی ثبت شده‌اند؛ با این حال همه گزارش‌های مردمی الزاماً یک پدیده واحد را توصیف نمی‌کنند.",
 theories:"پدیده‌های جوی، گردوغبار، شرایط زمین‌شناسی و خطاهای مشاهده از موضوعات بررسی‌شده هستند.",
 conclusion:"وجود گزارش‌های نورهای غیرمعمول مستند است، اما برای همه مشاهدات یک توضیح قطعی و واحد وجود ندارد.",
 source:"Project Hessdalen"
},
{
 id:"009",title:"صدای مرموز تائوس",
 category:"mind",categoryName:"پرونده ذهن و انسان",
 icon:"🔊",date:"دهه ۱۹۹۰",
 description:"گزارش‌هایی از شنیدن صدای بم و ممتد توسط برخی ساکنان.",
 intro:"برخی ساکنان شهر تائوس در نیومکزیکو از شنیدن صدای بم و ممتدی گزارش داده‌اند که همه افراد آن را نمی‌شنوند.",
 story:"این پدیده با عنوان Taos Hum شناخته می‌شود. پژوهشگران تلاش کردند منابع صوتی محیط، شرایط شنیداری و عوامل احتمالی را بررسی کنند.",
 evidence:"گزارش‌های شخصی وجود دارند، اما ثبت یک منبع صوتی مشخص و مشترک برای همه گزارش‌ها دشوار بوده است.",
 theories:"منابع صوتی محلی، پدیده‌های شنوایی و وزوز گوش از توضیحاتی هستند که بررسی شده‌اند.",
 conclusion:"گزارش‌های شنیدن صدا واقعی‌اند، اما وجود یک منبع صوتی واحد و ناشناخته به اثبات نرسیده است.",
 source:"Research on the Taos Hum"
},
{
 id:"010",title:"دریاچه پنهان زیر یخ",
 category:"science",categoryName:"پرونده علمی",
 icon:"❄️",date:"کشف در دهه ۱۹۹۰",
 description:"دریاچه‌ای عظیم در زیر کیلومترها یخ قطب جنوب.",
 intro:"دریاچه وستوک یکی از بزرگ‌ترین دریاچه‌های زیر یخی شناخته‌شده در قطب جنوب است.",
 story:"این دریاچه زیر لایه ضخیمی از یخ قرار گرفته و برای مدت بسیار طولانی از محیط بیرونی جدا بوده است. وجود آن با کمک داده‌های راداری و مطالعات ژئوفیزیکی شناسایی شد.",
 evidence:"تصاویر راداری و بررسی‌های علمی، وجود پهنه آبی زیر یخ را نشان می‌دهند.",
 theories:"دانشمندان درباره شرایط شیمیایی آب و احتمال وجود میکروارگانیسم‌های سازگار با محیط‌های بسیار خاص تحقیق کرده‌اند.",
 conclusion:"وجود دریاچه قطعی است؛ اما درباره زیست‌بوم آن هنوز پرسش‌های علمی مهمی وجود دارد.",
 source:"NASA / Antarctic research publications"
}
];

let currentFilter="all";

const grid=document.getElementById("grid");
const search=document.getElementById("search");
const empty=document.getElementById("empty");

function render(){
 const q=search.value.trim().toLowerCase();

 const results=files.filter(f=>{
  const matchesCategory=currentFilter==="all"||f.category===currentFilter;
  const text=(f.title+" "+f.description+" "+f.categoryName+" "+f.date).toLowerCase();
  return matchesCategory&&text.includes(q);
 });

 grid.innerHTML=results.map(f=>`
  <article class="card">
   <div class="card-art">
    <span class="card-id">FILE #${f.id}</span>
    <span>${f.icon}</span>
    <span class="classified">CLASSIFIED</span>
   </div>
   <div class="card-body">
    <span class="card-category">${f.categoryName}</span>
    <h3>${f.title}</h3>
    <p>${f.description}</p>
    <div class="card-bottom">
     <button class="read" onclick="openFile('${f.id}')">باز کردن پرونده ←</button>
     <span class="card-date">${f.date}</span>
    </div>
   </div>
  </article>
 `).join("");

 empty.style.display=results.length?"none":"block";
}

document.querySelectorAll(".filter").forEach(btn=>{
 btn.addEventListener("click",()=>{
  document.querySelectorAll(".filter").forEach(b=>b.classList.remove("active"));
  btn.classList.add("active");
  currentFilter=btn.dataset.filter;
  render();
 });
});

search.addEventListener("input",render);

function openFile(id){
 const f=files.find(x=>x.id===id);
 if(!f)return;

 document.getElementById("modalId").textContent="CLASSIFIED FILE #"+f.id;

 document.getElementById("modalContent").innerHTML=`
  <span class="label">${f.categoryName} / ${f.date}</span>
  <h2>${f.icon} ${f.title}</h2>

  <div class="modal-note">
   ACCESS GRANTED — پرونده شماره ${f.id} با موفقیت باز شد.
  </div>

  <p>${f.intro}</p>

  <div class="modal-section">
   <h3>01 / شرح ماجرا</h3>
   <p>${f.story}</p>
  </div>

  <div class="modal-section evidence">
   <h3>02 / شواهد موجود</h3>
   <p>${f.evidence}</p>
  </div>

  <div class="modal-section">
   <h3>03 / نظریه‌های مطرح‌شده</h3>
   <p>${f.theories}</p>
  </div>

  <div class="modal-section conclusion">
   <h3 class="yellow">04 / نتیجه بررسی</h3>
   <p>${f.conclusion}</p>
  </div>

  <div class="modal-note">
   منبع پیشنهادی برای مطالعه بیشتر: ${f.source}
   <br>
   توجه: عنوان منبع به معنی بررسی مستقیم همه جزئیات مقاله نیست؛
   برای انتشار نهایی، ارجاع دقیق منبع را تکمیل کنید.
  </div>

  <p style="text-align:center;color:#ad69ff;font-weight:700">
   SHOCK ARCHIVE — AMIRHOSEIN MOVAZEB
  </p>
 `;

 document.getElementById("modal").classList.add("show");
 document.body.style.overflow="hidden";
}

function closeModal(){
 document.getElementById("modal").classList.remove("show");
 document.body.style.overflow="";
}

document.getElementById("close").addEventListener("click",closeModal);

document.getElementById("modal").addEventListener("click",e=>{
 if(e.target.id==="modal")closeModal();
});

document.addEventListener("keydown",e=>{
 if(e.key==="Escape")closeModal();
});

document.getElementById("fileCount").textContent=
 String(files.length).padStart(3,"0");

render();
</script>

</body>
</html>
