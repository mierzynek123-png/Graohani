<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PTOSZEK 2.0</title>

<style>
body{
    margin:0;
    height:100vh;
    background: radial-gradient(circle at top, #1a1a1a, #000);
    color:white;
    font-family:Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    overflow:hidden;
    user-select:none;
    touch-action:manipulation;
    cursor:pointer;
}

#bird{
    font-size:110px;
    transition:0.1s;
}

.pop{
    transform:scale(1.3) rotate(8deg);
}

#text{
    margin-top:15px;
    font-size:22px;
    text-align:center;
    padding:0 20px;
}

#counter{
    margin-top:10px;
    font-size:18px;
    opacity:0.8;
}

.particle{
    position:absolute;
    font-size:24px;
    animation: fly 1s linear forwards;
}

@keyframes fly{
    0%{transform:translateY(0) scale(1); opacity:1;}
    100%{transform:translateY(-200px) scale(0.5); opacity:0;}
}
</style>
</head>

<body>

<div id="bird">🐦</div>
<div id="text">Kliknij / dotknij / spacja = CHAOS</div>
<div id="counter">Kliknięcia: 0</div>

<script>
let count = localStorage.getItem("ptoszek") || 0;
count = parseInt(count);

const bird = document.getElementById("bird");
const text = document.getElementById("text");
const counter = document.getElementById("counter");

const memes = [
    "ĆWIR ĆWIR 😭",
    "PTOSZEK OSZALAŁ",
    "CO TY ROBISZ XD",
    "BEEP BEEP 🐦",
    "TRYB GŁUPAWKI",
    "NIE PRZESTAWAJ",
    "ALE CZAD",
    "MEM MODE ON"
];

function sound(){
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();

    osc.type = "square";
    osc.frequency.value = 200 + Math.random()*600;

    gain.gain.value = 0.1;

    osc.connect(gain);
    gain.connect(ctx.destination);

    osc.start();
    osc.stop(ctx.currentTime + 0.1);
}

function particle(){
    const el = document.createElement("div");
    el.className = "particle";
    el.innerText = ["🐦","🔥","💥","✨","🤣"][Math.floor(Math.random()*5)];
    el.style.left = Math.random()*window.innerWidth + "px";
    el.style.top = (window.innerHeight - 100) + "px";
    document.body.appendChild(el);

    setTimeout(()=>el.remove(),1000);
}

function boom(){
    count++;
    localStorage.setItem("ptoszek", count);

    counter.innerText = "Kliknięcia: " + count;

    bird.classList.add("pop");

    text.innerText = memes[Math.floor(Math.random()*memes.length)];

    sound();
    particle();

    setTimeout(()=>bird.classList.remove("pop"),100);

    if(count > 30){
        document.body.style.background = "radial-gradient(circle at top, #3a0000, #000)";
    }

    if(count > 80){
        text.innerText = "🔥 TRYB CHAOS AKTYWNY 🔥";
    }
}

// klik / dotyk
document.body.addEventListener("click", boom);
document.body.addEventListener("touchstart", boom);

// spacja
document.addEventListener("keydown", e=>{
    if(e.code === "Space"){
        boom();
    }
});
</script>

</body>
</html>
