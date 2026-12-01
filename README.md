
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#172554">
<title>Lingora - American English</title>
<style>
body{margin:0;background:#f5f7fc;color:#172554;font-family:-apple-system,BlinkMacSystemFont,Arial,sans-serif}
header{background:#172554;color:white;padding:35px 22px;border-radius:0 0 25px 25px}
h1{font-size:30px;margin:15px 0}
main{padding:20px;max-width:600px;margin:auto}
.card{background:white;padding:20px;margin:15px 0;border-radius:18px;box-shadow:0 3px 12px #0000000c}
button{border:0;background:#3157c8;color:white;padding:13px 17px;border-radius:12px;font-size:15px;margin:5px}
.phrase{font-size:25px;font-weight:bold;margin:15px 0}
.small{color:#758096}
</style>
</head>
<body>
<header>
<div>LINGORA</div>
<h1>Speak American.<br>Live Confidently.</h1>
<div>每天10分钟，练习地道美式英语。</div>
</header>
<main>
<h2>Today's Lesson 今日课程</h2>
<div class="card">
<strong>DAY 01 · 日常打招呼</strong>
<div class="phrase">How's it going?</div>
<div class="small">最近怎么样？</div>
<br>
<button onclick="say('How is it going?','female')">女声朗读</button>
<button onclick="say('How is it going?','male')">男声朗读</button>
</div>
<div class="card">
<h3>实用对话</h3>
<p><b>A:</b> Hi! How are you?</p>
<p>嗨！你好吗？</p>
<p><b>B:</b> Pretty good. How about you?</p>
<p>挺好的。你呢？</p>
<button onclick="say('Pretty good. How about you?','female')">听发音</button>
</div>
<div class="card">
<h3>Today's Practice</h3>
<p>请跟着读三遍：</p>
<div class="phrase">Nice to meet you!</div>
<div class="small">很高兴认识你！</div>
<button onclick="say('Nice to meet you!','female')">播放女声</button>
<button onclick="say('Nice to meet you!','male')">播放男声</button>
</div>
<div class="card">
<h3>学习进度</h3>
<p id="progress">今天还没有完成课程。</p>
<button onclick="finish()">完成今日学习 ✓</button>
</div>
</main>
<script>
function say(text,gender){
if(!window.speechSynthesis){alert('当前浏览器不支持语音');return;}
speechSynthesis.cancel();
let u=new SpeechSynthesisUtterance(text);
u.lang='en-US';
u.rate=0.88;
u.pitch=gender==='female'?1.1:0.9;
speechSynthesis.speak(u);
}
function finish(){
localStorage.setItem('lingora_done','yes');
document.getElementById('progress').innerText='恭喜！今天的课程已经完成。';
}
if(localStorage.getItem('lingora_done')==='yes'){
document.getElementById('progress').innerText='今天的课程已经完成。';
}
</script>
</body>
</html>
