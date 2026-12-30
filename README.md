# Opera-Go
Mon intelligence artificielle

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OPÉRA GO</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#10101b;color:white}
header{padding:18px;display:flex;align-items:center;gap:12px;border-bottom:1px solid #303044}
.logo{background:#7955ed;padding:13px;border-radius:14px;font-weight:bold}
header h2{margin:0}
header small{color:#aaa}
main{max-width:700px;margin:auto;padding:25px 18px 110px}
.welcome{text-align:center;margin-top:65px}
.welcome h1{font-size:30px}
.welcome span{color:#987cff}
.welcome p{color:#aaa}
.suggestions{display:grid;gap:10px;margin-top:30px}
.suggestions button{background:#202033;color:white;border:1px solid #35354c;padding:16px;border-radius:12px;text-align:left;font-size:15px}
#messages{display:flex;flex-direction:column;gap:15px;margin-top:25px}
.message{padding:14px;border-radius:14px;max-width:90%;line-height:1.5}
.user{background:#7152db;align-self:flex-end}
.bot{background:#252538;align-self:flex-start}
.composer{position:fixed;bottom:0;left:0;right:0;padding:15px;background:#10101b;border-top:1px solid #303044;display:flex;gap:10px}
.composer input{flex:1;min-width:0;padding:15px;border-radius:12px;border:1px solid #45455e;background:#202033;color:white;font-size:16px}
.composer button{border:0;border-radius:12px;background:#7955ed;color:white;padding:0 18px;font-size:18px}
</style>
</head>
<body>
<header>
<div class="logo">OG</div>
<div><h2>OPÉRA GO</h2><small>Ton assistant intelligent</small></div>
</header>
<main>
<section class="welcome" id="welcome">
<h1>Bonjour !</h1>
<h1>Je suis <span>OPÉRA GO</span></h1>
<p>Que souhaites-tu faire aujourd'hui ?</p>
<div class="suggestions">
<button onclick="suggest('Aide-moi avec mes devoirs')">Aide aux devoirs</button>
<button onclick="suggest('Aide-moi à créer un jeu')">Créer un jeu vidéo</button>
<button onclick="suggest('Aide-moi à écrire du code')">Écrire du code</button>
</div>
</section>
<div id="messages"></div>
</main>
<div class="composer">
<input id="question" placeholder="Écris ton message..." onkeydown="if(event.key==='Enter')sendMessage()">
<button onclick="sendMessage()">➤</button>
</div>
<script>
function suggest(text){
document.getElementById("question").value=text;
sendMessage();
}
function sendMessage(){
const input=document.getElementById("question");
const text=input.value.trim();
if(!text)return;
document.getElementById("welcome").style.display="none";
const messages=document.getElementById("messages");
const user=document.createElement("div");
user.className="message user";
user.textContent=text;
messages.appendChild(user);
const bot=document.createElement("div");
bot.className="message bot";
bot.textContent="Bonjour ! Je suis OPÉRA GO. Mon interface est prête. Mon intelligence artificielle sera connectée dans la prochaine étape.";
messages.appendChild(bot);
input.value="";
window.scrollTo(0,document.body.scrollHeight);
}
</script>
</body>
</html>
