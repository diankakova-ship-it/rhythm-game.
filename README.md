<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Ритмический конструктор</title>
  <style>
    body { background: #f6f1e7; font-family: Arial,sans-serif; text-align:center; }
    #container { background:#fff; margin:50px auto; padding:32px 36px; border-radius:22px; box-shadow:0 0 22px #ffe0b2; width:390px; }
    h1 { color:#FFB300; }
    .btn-sound {
      font-size: 2.5em; width:90px; height:90px; margin:0 18px;
      border:none; border-radius:50px; background:#FFCC80; cursor:pointer; transition:background .2s;
    }
    .btn-sound:active { background:#ffa726; }
    #btnPlay {background:#29b6f6;color:#fff;font-size:1.1em;padding:10px 22px;border-radius:10px;}
    #btnPlay:active {background: #0288d1;}
    #result { font-size:1.2em; margin:22px 0; }
    #sequence {font-size:1.5em;letter-spacing:2px;}
    #btnNext {margin: 14px;}
  </style>
</head>
<body>
  <div id="container">
    <h1>Ритмический конструктор</h1>
    <div>
      <button onclick="playRhythm()" id="btnPlay">🔊 Услышать ритм</button>
    </div>
    <div id="sequence"></div>
    <div style="margin:18px 0">
      <button class="btn-sound" onclick="userStep('clap')">👏</button>
      <button class="btn-sound" onclick="userStep('snap')">🫰</button>
    </div>
    <div id="userSequence"></div>
    <div id="result"></div>
    <button onclick="nextRound()" id="btnNext">▶ Следующий ритм</button>
  </div>
<script>
const SOUNDS = {
  clap: new Audio('https://cdn.pixabay.com/audio/2022/10/16/audio_12b3ac700b.mp3'), // хлопок
  snap: new Audio('https://cdn.pixabay.com/audio/2022/03/15/audio_b79d3d65a7.mp3')  // щелчок
};
const EMOJIS = {clap:'👏', snap:'🫰'};
let pattern = [];
let userPattern = [];
function makePattern(len=4) {
  let arr=[];
  for (let i=0; i<len; i++)
    arr.push( Math.random()>0.5 ? 'clap' : 'snap' );
  return arr;
}
function playSound(type) {
  SOUNDS[type].currentTime = 0;
  SOUNDS[type].play();
}
function showPattern(arr) {
  let str = '';
  for (let k of arr) str += EMOJIS[k] + ' ';
  document.getElementById('sequence').innerText = "Повтори ритм: " + str.trim();
}
async function playRhythm() {
  showPattern(pattern);
  document.getElementById('result').innerHTML = "";
  for (let k of pattern) {
    playSound(k);
    await new Promise(res=>setTimeout(res,600));
  }
}
function userStep(type) {
  playSound(type);
  userPattern.push(type);
  document.getElementById('userSequence').innerHTML = userPattern.map(x=>EMOJIS[x]).join(' ');
  if (userPattern.length === pattern.length) checkResult();
}
function checkResult() {
  let correct = pattern.join(',')===userPattern.join(',');
  document.getElementById('result').innerHTML = (correct
   ? "<span style='color:green;'>Правильно!</span> 👏✅"
   : "<span style='color:red;'>Неправильно. Попробуй ещё!</span> 🔄")
}
function nextRound() {
  pattern = makePattern(3+Math.floor(Math.random()*2)); // 3-4 шага
  userPattern = [];
  document.getElementById('userSequence').innerHTML='';
  document.getElementById('result').innerHTML='';
  showPattern(pattern);
}
window.onload = nextRound;
</script>
</body>
</html>
