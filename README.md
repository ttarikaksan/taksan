
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sana Bir Çiçek 🌷</title>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
    height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle at center, #182c29, #050b0b 75%);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Georgia, serif;
}

.scene {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
}

.flower {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 220px;
    height: 440px;
}

.stem {
    position: absolute;
    bottom: 0;
    left: 50%;
    width: 5px;
    height: 0;
    background: linear-gradient(#75c878, #1c743e);
    border-radius: 10px;
    transform: translateX(-50%);
    animation: grow 4s ease forwards;
}

@keyframes grow {
    to { height: 260px; }
}

.leaf {
    position: absolute;
    width: 75px;
    height: 35px;
    background: linear-gradient(45deg, #287d43, #8bdb79);
    border-radius: 100% 0 100% 0;
    opacity: 0;
}

.leaf.left {
    bottom: 110px;
    left: 35px;
    transform: rotate(15deg);
    animation: leafLeft 2s 3s forwards;
}

.leaf.right {
    bottom: 165px;
    right: 35px;
    transform: rotate(75deg);
    animation: leafRight 2s 3.5s forwards;
}

@keyframes leafLeft {
    to { opacity: 1; transform: rotate(-25deg); }
}

@keyframes leafRight {
    to { opacity: 1; transform: rotate(25deg); }
}

.bloom {
    position: absolute;
    bottom: 245px;
    left: 50%;
    width: 140px;
    height: 140px;
    transform: translateX(-50%) scale(0);
    animation: bloom 2.5s 4s ease-out forwards;
}

@keyframes bloom {
    to { transform: translateX(-50%) scale(1); }
}

.petal {
    position: absolute;
    width: 58px;
    height: 78px;
    left: 41px;
    top: 0;
    transform-origin: 50% 100%;
    border-radius: 50% 50% 45% 45%;
    background: linear-gradient(135deg, #ff9bbd, #e83272);
    box-shadow: 0 0 20px #ff6b9d66;
}

.petal:nth-child(1) { transform: rotate(0deg); }
.petal:nth-child(2) { transform: rotate(72deg); }
.petal:nth-child(3) { transform: rotate(144deg); }
.petal:nth-child(4) { transform: rotate(216deg); }
.petal:nth-child(5) { transform: rotate(288deg); }

.center {
    position: absolute;
    width: 35px;
    height: 35px;
    background: radial-gradient(circle, #fff3a0, #ffb52e);
    border-radius: 50%;
    top: 53px;
    left: 53px;
    box-shadow: 0 0 25px #ffdf73;
}

.message {
    position: absolute;
    top: 12%;
    width: 100%;
    text-align: center;
    color: #ffe0eb;
    opacity: 0;
    animation: appear 2s 6s forwards;
    padding: 0 15px;
}

.message h1 {
    font-size: clamp(25px, 5vw, 42px);
    font-weight: normal;
    text-shadow: 0 0 20px #ff75a8;
}

.message p {
    margin-top: 12px;
    font-size: 17px;
    color: #eac5d3;
}

@keyframes appear {
    to { opacity: 1; }
}

.sparkle {
    position: absolute;
    color: #ffe5a6;
    animation: twinkle 3s infinite alternate;
}

@keyframes twinkle {
    from { opacity: .2; transform: scale(.7); }
    to { opacity: 1; transform: scale(1.4); }
}
</style>
</head>

<body>
<div class="scene">

    <div class="message">
        <h1>Senin için açan bir çiçek 🌸</h1>
        <p>Güzellikler hep seninle olsun...</p>
    </div>

    <div class="flower">
        <div class="stem"></div>
        <div class="leaf left"></div>
        <div class="leaf right"></div>

        <div class="bloom">
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="petal"></div>
            <div class="center"></div>
        </div>
    </div>

</div>

<script>
for (let i = 0; i < 35; i++) {
    const star = document.createElement("div");
    star.className = "sparkle";
    star.innerHTML = "✦";
    star.style.left = Math.random() * 100 + "%";
    star.style.top = Math.random() * 100 + "%";
    star.style.fontSize = (8 + Math.random() * 12) + "px";
    star.style.animationDelay = Math.random() * 3 + "s";
    document.querySelector(".scene").appendChild(star);
}
</script>
</body>
</html>
