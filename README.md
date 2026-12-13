
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Caling AI</title>
<style>
*{box-sizing:border-box}
body{
margin:0;
background:#080d19;
color:#fff;
font-family:Tahoma,Arial,sans-serif;
}
header{
height:70px;
padding:15px 6%;
display:flex;
align-items:center;
justify-content:space-between;
border-bottom:1px solid #1c2b45;
background:#0b1222;
}
.logo{font-size:25px;font-weight:bold;color:#35baff}
.logo span{color:white}
.status{color:#42d99a;font-size:12px}
main{
max-width:850px;
margin:auto;
padding:35px 18px;
}
.hero{text-align:center;margin:35px 0}
.hero h1{font-size:36px;color:#42bfff}
.hero p{color:#aab8d0;line-height:2}
.services{
display:flex;justify-content:center;flex-wrap:wrap;
gap:9px;margin:25px 0;
}
.services span{
background:#111e35;
border:1px solid #253e63;
padding:10px 15px;
border-radius:20px;
color:#b9dfff;font-size:13px;
}
.chat{
background:#101a2d;
border:1px solid #253a5b;
border-radius:18px;
min-height:320px;
padding:18px;
}
.messages{
min-height:250px;
max-height:420px;
overflow-y:auto;
}
.message{
padding:13px 16px;
border-radius:13px;
margin:12px 0;
line-height:2;
white-space:pre-wrap;
}
.user{background:#173b60;margin-right:15%;margin-left:0}
.bot{background:#1b263b;margin-left:15%;margin-right:0}
.input-area{display:flex;gap:10px;margin-top:15px}
textarea{
flex:1;
resize:none;
height:55px;
background:#080f1e;
border:1px solid #30476c;
border-radius:12px;
color:white;
padding:15px;
font-family:inherit;
outline:none;
}
button{
background:#159fe5;
border:0;
border-radius:12px;
padding:0 22px;
color:white;
font-size:15px;
cursor:pointer;
}
button:hover{background:#087dc1}
.note{text-align:center;color:#71829f;font-size:11px;margin-top:15px}
footer{text-align:center;color:#61718b;padding:25px}
@media(max-width:500px){
.hero h1{font-size:28px}
.input-area{gap:6px}
button{padding:0 14px}
}
</style>
</head>
<body>

<header>
<div class="logo">Caling <span>AI</span></div>
<div class="status">● آماده به کار</div>
</header>

<main>
<section class="hero">
<h1>به Caling AI خوش آمدید</h1>
<p>
دستیار هوشمند همه‌کاره شما<br>
هر چیزی می‌خواهید بپرسید؛ از برنامه‌نویسی تا آموزش و خلاقیت.
</p>
</section>

<div class="services">
<span>برنامه‌نویسی</span>
<span>آموزش</span>
<span>ترجمه</span>
<span>تولید محتوا</span>
<span>حل مسئله</span>
<span>ایده‌پردازی</span>
</div>

<section class="chat">
<div class="messages" id="messages">
<div class="message bot">
سلام! من کالینگ هستم.
چه کاری می‌توانم برای شما انجام دهم؟
</div>
</div>

<div class="input-area">
<textarea id="question" placeholder="پیام خود را بنویسید..."></textarea>
<button onclick="sendMessage()">ارسال</button>
</div>
<p class="note">Caling AI | دستیار هوشمند شما</p>
</section>
</main>

<footer>© 2026 Caling AI</footer>

<script>
function sendMessage(){
const input=document.getElementById("question");
const messages=document.getElementById("messages");
const text=input.value.trim();

if(!text)return;

const user=document.createElement("div");
user.className="message user";
user.textContent=text;
messages.appendChild(user);

const bot=document.createElement("div");
bot.className="message bot";
bot.textContent="پیام شما دریافت شد! برای پاسخ هوشمند، باید موتور هوش مصنوعی Caling AI به سایت متصل شود.";
messages.appendChild(bot);

input.value="";
messages.scrollTop=messages.scrollHeight;
}

document.getElementById("question").addEventListener("keydown",function(e){
if(e.key==="Enter"&&!e.shiftKey){
e.preventDefault();
sendMessage();
}
});
</script>

</body>
</html>
