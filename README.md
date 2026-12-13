
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Caling AI Studio</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
font-family:Tahoma,Arial;
background:#0b1020;
color:white;
text-align:center;
}
header{padding:35px 15px}
h1{color:#55d6ff;font-size:38px}
p{color:#c5cce0;line-height:2}
main{max-width:700px;margin:25px auto;padding:20px}
.card{
background:#151e35;
border:1px solid #293b60;
border-radius:18px;
padding:25px;
margin:20px 0;
}
button{
background:#16b9e8;
border:0;
padding:13px 25px;
border-radius:10px;
font-size:16px;
cursor:pointer;
}
input,textarea{
width:100%;
padding:14px;
margin:10px 0;
border-radius:10px;
border:1px solid #405274;
background:#0b1020;
color:white;
font-size:15px;
}
textarea{min-height:110px}
footer{padding:25px;color:#8592ae}
</style>
</head>
<body>
<header>
<h1>Caling AI</h1>
<p>استودیوی هوش مصنوعی و خدمات دیجیتال</p>
</header>
<main>
<div class="card">
<h2>به Caling AI خوش آمدید</h2>
<p>ایده‌های خود را به پروژه‌های واقعی تبدیل کنید.</p>
</div>
<div class="card">
<h2>ثبت سفارش</h2>
<p>توضیحات پروژه خود را بنویسید.</p>
<input id="name" placeholder="نام شما">
<input id="email" placeholder="ایمیل شما">
<textarea id="message" placeholder="توضیحات سفارش شما"></textarea>
<button onclick="sendOrder()">ارسال سفارش</button>
<p id="result"></p>
</div>
</main>
<footer>Caling AI Studio © 2026</footer>
<script>
function sendOrder(){
const n=document.getElementById('name').value;
const e=document.getElementById('email').value;
const m=document.getElementById('message').value;
if(!n||!e||!m){
document.getElementById('result').innerText='لطفاً همه قسمت‌ها را پر کنید.';
return;
}
const subject=encodeURIComponent('سفارش جدید از Caling AI');
const body=encodeURIComponent('نام: '+n+'\nایمیل: '+e+'\nتوضیحات: '+m);
window.location.href='mailto:?subject='+subject+'&body='+body;
}
</script>
</body>
</html>
