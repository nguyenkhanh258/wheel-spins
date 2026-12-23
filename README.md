
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wheel Spin</title>
<style>
* {
    box-sizing: border-box;
}
body {
    background: #151525;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 30px 10px;
}
h1 {
    color: #ffd700;
}
.wheel-container {
    position: relative;
    width: 320px;
    height: 320px;
    margin: 35px auto;
}
canvas {
    width: 100%;
    height: 100%;
}
.pointer {
    position: absolute;
    top: -12px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 17px solid transparent;
    border-right: 17px solid transparent;
    border-top: 35px solid white;
    z-index: 2;
}
button {
    background: linear-gradient(45deg, #ff512f, #dd2476);
    border: none;
    color: white;
    padding: 15px 45px;
    font-size: 20px;
    font-weight: bold;
    border-radius: 30px;
    cursor: pointer;
}
button:disabled {
    opacity: 0.5;
}
#result {
    margin-top: 25px;
    font-size: 24px;
    color: #ffd700;
    font-weight: bold;
}
</style>
</head>
<body>

<h1>🎯 WHEEL SPIN</h1>

<div class="wheel-container">
    <div class="pointer"></div>
    <canvas id="wheel" width="600" height="600"></canvas>
</div>

<button id="spinBtn" onclick="spin()">QUAY NGAY</button>
<div id="result">Chúc bạn may mắn!</div>

<script>
const canvas = document.getElementById("wheel");
const ctx = canvas.getContext("2d");

const prizes = [
    "100K",
    "200K",
    "Chúc may mắn",
    "500K",
    "Voucher",
    "1 Triệu",
    "Thử lại",
    "Quà bí mật"
];

const colors = [
    "#FF4757",
    "#FFA502",
    "#2ED573",
    "#1E90FF",
    "#A55EEA",
    "#FF6B81",
    "#20BF6B",
    "#E056FD"
];

const total = prizes.length;
const arc = Math.PI * 2 / total;

let rotation = 0;
let spinning = false;

function drawWheel() {
    const center = 300;
    const radius = 290;

    ctx.clearRect(0, 0, 600, 600);

    for (let i = 0; i < total; i++) {
        const start = rotation + i * arc - Math.PI / 2;
        const end = start + arc;

        ctx.beginPath();
        ctx.moveTo(center, center);
        ctx.arc(center, center, radius, start, end);
        ctx.closePath();
        ctx.fillStyle = colors[i];
        ctx.fill();

        ctx.strokeStyle = "white";
        ctx.lineWidth = 4;
        ctx.stroke();

        ctx.save();
        ctx.translate(center, center);
        ctx.rotate(start + arc / 2);

        ctx.fillStyle = "white";
        ctx.font = "bold 25px Arial";
        ctx.textAlign = "right";
        ctx.fillText(prizes[i], radius - 25, 10);

        ctx.restore();
    }

    ctx.beginPath();
    ctx.arc(center, center, 35, 0, Math.PI * 2);
    ctx.fillStyle = "#fff";
    ctx.fill();

    ctx.beginPath();
    ctx.arc(center, center, 23, 0, Math.PI * 2);
    ctx.fillStyle = "#333";
    ctx.fill();
}

function spin() {
    if (spinning) return;

    spinning = true;
    document.getElementById("spinBtn").disabled = true;
    document.getElementById("result").textContent = "Đang quay...";

    const startRotation = rotation;
    const extraRotation = Math.PI * 2 * (5 + Math.random() * 5);
    const randomAngle = Math.random() * Math.PI * 2;
    const targetRotation = startRotation + extraRotation + randomAngle;

    const duration = 5000;
    const startTime = performance.now();

    function animate(now) {
        const progress = Math.min((now - startTime) / duration, 1);
        const ease = 1 - Math.pow(1 - progress, 4);

        rotation = startRotation +
            (targetRotation - startRotation) * ease;

        drawWheel();

        if (progress < 1) {
            requestAnimationFrame(animate);
        } else {
            rotation = rotation % (Math.PI * 2);

            // Kim nằm ở vị trí 12 giờ
            const normalized =
                (Math.PI * 2 - rotation % (Math.PI * 2))
                % (Math.PI * 2);

            const index = Math.floor(normalized / arc) % total;

            document.getElementById("result").textContent =
                "🎉 Kết quả: " + prizes[index];

            spinning = false;
            document.getElementById("spinBtn").disabled = false;
        }
    }

    requestAnimationFrame(animate);
}

drawWheel();
</script>

</body>
</html>
