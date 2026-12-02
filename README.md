
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sana Özel Bir Gül 🌹</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    height: 100vh;
    overflow: hidden;
    font-family: Georgia, serif;
    background:
        radial-gradient(ellipse at 50% 65%, #25204a 0%, #10142d 45%, #030713 100%);
    color: white;
}

.scene {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
}

/* Yıldızlı gökyüzü */

.sky {
    position: absolute;
    inset: 0;
    background-image:
        radial-gradient(2px 2px at 10% 20%, white, transparent),
        radial-gradient(2px 2px at 80% 15%, #ffd9eb, transparent),
        radial-gradient(1px 1px at 35% 40%, white, transparent),
        radial-gradient(2px 2px at 65% 30%, white, transparent),
        radial-gradient(2px 2px at 90% 65%, #ffd9eb, transparent),
        radial-gradient(1px 1px at 20% 75%, white, transparent),
        radial-gradient(2px 2px at 50% 10%, white, transparent);
    background-size: 250px 250px;
    animation: skyMove 30s linear infinite;
}

@keyframes skyMove {
    to { background-position: 250px 250px; }
}

/* Ay */

.moon {
    position: absolute;
    width: 95px;
    height: 95px;
    top: 9%;
    right: 13%;
    border-radius: 50%;
    background: #fff0cf;
    box-shadow: 0 0 35px #ffe5ae, 0 0 100px #ffe5ae55;
    animation: moonGlow 4s infinite alternate;
}

@keyframes moonGlow {
    to { box-shadow: 0 0 55px #ffe5ae, 0 0 140px #ffe5ae88; }
}

/* Başlık */

.heading {
    position: absolute;
    top: 8%;
    width: 100%;
    text-align: center;
    padding: 0 15px;
    animation: fadeIn 3s ease forwards;
}

.heading h1 {
    font-size: clamp(25px, 5vw, 43px);
    font-weight: normal;
    color: #ffe0ed;
    text-shadow: 0 0 20px #ff5b9b;
}

.heading p {
    margin-top: 12px;
    color: #d9c5e7;
    letter-spacing: 3px;
    font-size: 12px;
}

/* Çiçek alanı */

.garden {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 320px;
    height: 490px;
}

.stem {
    position: absolute;
    bottom: 0;
    left: 50%;
    width: 7px;
    height: 0;
    transform: translateX(-50%);
    border-radius: 20px;
    background: linear-gradient(to top, #174b31, #79d98a);
    box-shadow: 0 0 15px #43c87588;
    animation: grow 4s 1s ease-out forwards;
}

@keyframes grow {
    to { height: 295px; }
}

/* Yapraklar */

.leaf {
    position: absolute;
    width: 105px;
    height: 48px;
    bottom: 130px;
    opacity: 0;
    background: linear-gradient(135deg, #a1ed91, #267c4a 75%);
    border-radius: 100% 0 100% 0;
    box-shadow: 0 0 18px #55d17b66;
}

.leaf.left {
    left: 40px;
    transform: rotate(15deg) scale(0);
    transform-origin: right bottom;
    animation: leafOpen 2s 3.8s ease-out forwards;
}

.leaf.right {
    right: 40px;
    bottom: 195px;
    transform: rotate(80deg) scale(0);
    transform-origin: left bottom;
    animation: leafOpenRight 2s 4.4s ease-out forwards;
}

@keyframes leafOpen {
    to { opacity: 1; transform: rotate(-25deg) scale(1); }
}

@keyframes leafOpenRight {
    to { opacity: 1; transform: rotate(25deg) scale(1); }
}

/* Gül */

.rose {
    position: absolute;
    bottom: 280px;
    left: 50%;
    width: 190px;
    height: 190px;
    transform: translateX(-50%) scale(0);
    animation: roseAppear 3s 5s cubic-bezier(.2,.8,.2,1) forwards;
}

@keyframes roseAppear {
    70% { transform: translateX(-50%) scale(1.15); }
    100% { transform: translateX(-50%) scale(1); }
}

.petal {
    position: absolute;
    width: 85px;
    height: 115px;
    left: 52px;
    top: 10px;
    transform-origin: 50% 90%;
    border-radius: 50% 50% 45% 45%;
    background: linear-gradient(145deg, #ffbad7, #fa438e 60%, #a90d54);
    box-shadow:
        inset -8px -8px 15px #9b124a66,
        0 0 20px #ff4d9566;
}

/* Dış taç yaprakları */

.petal:nth-child(1) { transform: rotate(0deg) translateY(-20px); }
.petal:nth-child(2) { transform: rotate(60deg) translateY(-20px); }
.petal:nth-child(3) { transform: rotate(120deg) translateY(-20px); }
.petal:nth-child(4) { transform: rotate(180deg) translateY(-20px); }
.petal:nth-child(5) { transform: rotate(240deg) translateY(-20px); }
.petal:nth-child(6) { transform: rotate(300deg) translateY(-20px); }

/* İç taç yaprakları */

.inner {
    position: absolute;
    width: 65px;
    height: 88px;
    top: 45px;
    left: 62px;
    border-radius: 50% 50% 40% 40%;
    background: linear-gradient(140deg, #ffb5d4, #e92d79);
    box-shadow: inset -5px -5px 12px #9b124a66;
}

.inner.one { transform: rotate(0deg); }
.inner.two { transform: rotate(90deg); }
.inner.three { transform: rotate(180deg); }
.inner.four { transform: rotate(270deg); }

.rose-center {
    position: absolute;
    width: 43px;
    height: 43px;
    left: 73px;
    top: 73px;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 30%, #ffdf9d, #e68a39 75%);
    box-shadow: 0 0 25px #ffc36a;
}

/* Alt ışık */

.ground {
    position: absolute;
    bottom: 0;
    left: 50%;
    width: 450px;
    height: 40px;
    transform: translateX(-50%);
    background: #69dc9b;
    border-radius: 50%;
    filter: blur(35px);
    opacity: .35;
    animation: groundGlow 3s infinite alternate;
}

@keyframes groundGlow {
    to { opacity: .65; }
}

/* Uçuşan ışıklar */

.firefly {
    position: absolute;
    width: 5px;
    height: 5px;
    background: #ffe8a4;
    border-radius: 50%;
    box-shadow: 0 0 12px 3px #ffe8a4;
    animation: float 5s infinite ease-in-out alternate;
}

@keyframes float {
    0% { transform: translate(0, 0); opacity: .1; }
    50% { opacity: 1; }
    100% { transform: translate(25px, -90px); opacity: .3; }
}

/* Son mesaj */

.footer {
    position: absolute;
    bottom: 6%;
    width: 100%;
    text-align: center;
    opacity: 0;
    animation: fadeIn 3s 8s forwards;
    padding: 0 15px;
}

.footer h2 {
    font-size: clamp(20px, 4vw, 30px);
    font-weight: normal;
    color: #ffd4e5;
    text-shadow: 0 0 20px #ff5b9b;
}

.footer p {
    color: #cdbbd9;
    font-size: 14px;
    margin-top: 12px;
}

@keyframes fadeIn {
    to { opacity: 1; }
}

/* Tekrar izle */

.replay {
    position: absolute;
    bottom: 2%;
    right: 18px;
    border: 1px solid #ffbad7;
    background: #ffffff12;
    color: #ffe0ed;
    padding: 10px 16px;
    border-radius: 30px;
    cursor: pointer;
    backdrop-filter: blur(10px);
    font-family: Georgia, serif;
    font-size: 13px;
}

.replay:hover {
    background: #ff5b9b44;
}

@media (max-height: 650px) {
    .garden { transform: translateX(-50%) scale(.75); transform-origin: bottom center; }
    .heading { top: 3%; }
    .footer { bottom: 3%; }
}

</style>
</head>

<body>

<div class="scene" id="scene">

    <div class="sky"></div>
    <div class="moon"></div>

    <div class="heading">
        <h1>Bir Gül, Bir Güzellik 🌹</h1>
        <p>GECENİN EN GÜZEL HEDİYESİ</p>
    </div>

    <div class="ground"></div>

    <div class="garden">
        <div class="stem"></div>
        <div class="leaf left"></div>
        <div class="leaf right"></div>

        <div class="rose">
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>

            <div class="inner one"></div>
            <div class="inner two"></div>
            <div class="inner three"></div>
            <div class="inner four"></div>
            <div class="rose-center"></div>
        </div>
    </div>

    <div class="footer">
        <h2>Senin için açtı bu güzel gül 🌸</h2>
        <p>Çünkü bazı güzellikler kelimelerle anlatılmaz...</p>
    </div>

    <button class="replay" onclick="replay()">↻ Tekrar izle</button>

</div>

<script>
const scene = document.getElementById("scene");

for (let i = 0; i < 45; i++) {
    const light = document.createElement("div");
    light.className = "firefly";
    light.style.left = Math.random() * 100 + "%";
    light.style.top = Math.random() * 100 + "%";
    light.style.animationDelay = Math.random() * 5 + "s";
    light.style.animationDuration = (3 + Math.random() * 5) + "s";
    scene.appendChild(light);
}

function replay() {
    scene.classList.remove("restart");
    void scene.offsetWidth;
    scene.classList.add("restart");

    const style = document.createElement("style");
    style.innerHTML = `
    .restart .stem { animation: grow 4s 1s ease-out forwards; }
    .restart .leaf.left { animation: leafOpen 2s 3.8s forwards; }
    .restart .leaf.right { animation: leafOpenRight 2s 4.4s forwards; }
    .restart .rose { animation: roseAppear 3s 5s forwards; }
    .restart .footer { animation: fadeIn 3s 8s forwards; }
    `;
    document.head.appendChild(style);
}
</script>

</body>
</html>

