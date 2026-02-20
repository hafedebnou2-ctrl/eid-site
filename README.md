<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شنقيط | رمضان وعيد الفطر</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;600;800&display=swap" rel="stylesheet">

<style>
body{
margin:0;
font-family:'Cairo',sans-serif;
background:#0f2027;
color:white;
text-align:center;
}

.hero{
height:60vh;
background:url("https://images.unsplash.com/photo-1501785888041-af3ef285b470") center/cover;
display:flex;
align-items:center;
justify-content:center;
flex-direction:column;
background-attachment:fixed;
}

.overlay{
background:rgba(0,0,0,0.6);
padding:40px;
border-radius:15px;
}

h1{font-size:40px;margin:0}

.container{
max-width:1000px;
margin:auto;
padding:40px 20px;
}

.countdown{
display:flex;
justify-content:center;
gap:15px;
flex-wrap:wrap;
margin-top:20px;
}

.box{
background:rgba(255,255,255,0.08);
padding:20px;
border-radius:12px;
width:110px;
}

.box span{
font-size:30px;
font-weight:bold;
}

.section{
margin-top:50px;
background:rgba(255,255,255,0.05);
padding:30px;
border-radius:15px;
line-height:1.9;
}

.course{
background:rgba(255,255,255,0.08);
padding:20px;
margin:15px 0;
border-radius:10px;
}

.btn{
display:inline-block;
padding:12px 25px;
margin-top:10px;
border-radius:25px;
text-decoration:none;
color:white;
background:#25D366;
font-weight:bold;
}

audio{margin-top:15px}

footer{
margin-top:40px;
padding:20px;
opacity:0.8;
}
</style>
</head>

<body>

<div class="hero">
<div class="overlay">
<h1>🌙 رمضان كريم</h1>
<p>العداد التنازلي لرمضان وعيد الفطر</p>
</div>
</div>

<div class="container">

<h2>بداية رمضان</h2>
<div class="countdown">
<div class="box"><span id="rdays">0</span><br>يوم</div>
<div class="box"><span id="rhours">0</span><br>ساعة</div>
<div class="box"><span id="rminutes">0</span><br>دقيقة</div>
<div class="box"><span id="rseconds">0</span><br>ثانية</div>
</div>

<h2>عيد الفطر</h2>
<div class="countdown">
<div class="box"><span id="edays">0</span><br>يوم</div>
<div class="box"><span id="ehours">0</span><br>ساعة</div>
<div class="box"><span id="eminutes">0</span><br>دقيقة</div>
<div class="box"><span id="eseconds">0</span><br>ثانية</div>
</div>

<div class="section">
<h2>تكبيرات العيد</h2>
<audio controls>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_5f0d41f6c2.mp3" type="audio/mpeg">
</audio>
</div>

<div class="section">
<h2>بلاد شنقيط</h2>
<p>
شنقيط أرض العلم والمخطوطات الإسلامية،
ومهد العلماء في الصحراء الكبرى.
كانت مركزاً للقوافل التجارية وطلب العلم،
وما زالت رمزاً للهوية الثقافية الموريتانية.
</p>
</div>

<div class="section">
<h2>الدورات التدريبية</h2>

<div class="course">
<h3>تعلم البرمجة من الصفر</h3>
<p>دورة عملية لبناء مواقع احترافية</p>
<a class="btn" href="https://wa.me/22248040667">اشترك الآن</a>
</div>

<div class="course">
<h3>تصميم المواقع الحديثة</h3>
<p>تعلم HTML و CSS و JavaScript</p>
<a class="btn" href="https://wa.me/22248040667">اشترك الآن</a>
</div>

</div>

</div>

<footer>
© موقع شنقيط — كل عام وأنتم بخير
</footer>

<script>
const ramadanDate = new Date("2026-02-17T00:00:00").getTime();
const eidDate = new Date("2026-03-20T00:00:00").getTime();

function updateCountdown(target, d, h, m, s){
const now = new Date().getTime();
const diff = target - now;

document.getElementById(d).innerText = Math.floor(diff/(1000*60*60*24));
document.getElementById(h).innerText = Math.floor((diff%(1000*60*60*24))/(1000*60*60));
document.getElementById(m).innerText = Math.floor((diff%(1000*60*60))/(1000*60));
document.getElementById(s).innerText = Math.floor((diff%(1000*60))/1000);
}

setInterval(()=>{
updateCountdown(ramadanDate,"rdays","rhours","rminutes","rseconds");
updateCountdown(eidDate,"edays","ehours","eminutes","eseconds");
},1000);
</script>

</body>
</html>
