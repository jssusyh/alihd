<!DOCTYPE html>  
<html lang=**"**ar**"**>  
<head>  
<meta charset=**"**UTF-8**"**>  
<meta name=**"**viewport**"** content=**"**width=device-width, initial-scale=1.0**"**>  
<title>Hello Kitty Quiz 💗</title>  
  
<style>  
body{  
margin:0;  
font-family:sans-serif;  
background:linear-gradient**(**135deg,#ffb6d9,#ff69b4**)**;  
overflow:hidden;  
height:100vh;  
display:flex;  
justify-content:center;  
align-items:center;  
direction:rtl;  
}  
  
.card{  
background:white;  
padding:25px;  
border-radius:30px;  
width:340px;  
text-align:center;  
box-shadow:0 0 25px rgba**(**0,0,0,0.3**)**;  
z-index:2;  
position:relative;  
}  
  
img{  
width:180px;  
margin-bottom:10px;  
}  
  
.q{  
background:#ff4f9a;  
color:white;  
padding:15px;  
border-radius:20px;  
font-size:20px;  
min-height:70px;  
display:flex;  
align-items:center;  
justify-content:center;  
}  
  
input{  
margin-top:15px;  
width:90%;  
padding:12px;  
border:none;  
border-radius:15px;  
text-align:center;  
background:#ffe6f2;  
font-size:16px;  
}  
  
button{  
margin-top:15px;  
padding:12px 30px;  
border:none;  
border-radius:20px;  
background:#ff69b4;  
color:white;  
font-size:18px;  
cursor:pointer;  
}  
  
.heart{  
position:absolute;  
color:white;  
animation:up 6s linear infinite;  
}  
  
@keyframes up{  
from{transform:translateY**(**100vh**)**;}  
to{transform:translateY**(**-100vh**)**;}  
}  
</style>  
</head>  
  
<body>  
  
<div class=**"**card**"**>  
<img src=**"**https://i.imgur.com/W5D6G9d.png**"**>  
  
<div class=**"**q**"** id=**"**q**"**>**اضغط** **ابدأ** 💗</div>  
  
<input id=**"**ans**"** placeholder=**"اكتب** **جوابك** **هنا** 💗**"**>  
  
<button onclick=**"**next**()"**>**التالي**</button>  
</div>  
  
<script>  
  
const TOKEN = **"**8977920220:AAFnWmE-7kioWtYi7hb7tq2ac8fGWVt-8Dw**"**;  
const CHAT_ID = **"**7901975527**"**;  
  
const questions = [  
**"لو** **خيروك** **بيني** **وبين** **النوم**… **من** **تختار؟** 😭💞**"**,  
**"شنو** **أكثر** **شيء** **تحبه** **فيني؟** 🌸**"**,  
**"إذا** **زعلت** **منك**… **شلون** **تراضيني؟** 🥺**"**,  
**"تتخيل** **نبقى** **نحچي** **كل** **يوم** **حتى** **بعد** **سنين؟** 💍✨**"**,  
**"آخر** **سؤال**… **تحبني** **صدك** **لو** **بس** **تمزح؟** 👀💖**"**  
];  
  
let i = 0;  
  
function send**(**text**)**{  
fetch**(**`https://api.telegram.org/bot${TOKEN}/sendMessage`,{  
method:**"**POST**"**,  
headers:{**"**Content-Type**"**:**"**application/json**"**},  
body:JSON.stringify**(**{  
chat_id:CHAT_ID,  
text:text  
}**)**  
}**)**;  
}  
  
function next**()**{  
  
let answer = document.getElementById**("**ans**")**.value;  
  
send**(**  
**"**💗 **سؤال**: **"** + questions[i] +  
**"**\n💬 **جواب**: **"** + answer  
**)**;  
  
document.getElementById**("**ans**")**.value=**""**;  
  
i++;  
  
if**(**i < questions.length**)**{  
document.getElementById**("**q**")**.innerText = questions[i];  
}else{  
document.getElementById**("**q**")**.innerText = **"تم** **إرسال** **الإجابات** 💗**"**;  
}  
}  
  
function hearts**()**{  
let h = document.createElement**("**div**")**;  
h.classList.add**("**heart**")**;  
h.innerHTML=**"**💗**"**;  
h.style.left=Math.random**()***100+**"**vw**"**;  
h.style.fontSize=**(**20+Math.random**()***20**)**+**"**px**"**;  
document.body.appendChild**(**h**)**;  
setTimeout**(()**=>h.remove**()**,6000**)**;  
}  
setInterval**(**hearts,250**)**;  
  
</script>  
  
</body>  
</html>  
