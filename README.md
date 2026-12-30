<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Для тебя</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body {
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at 50% 42%, #240c16 0%, #0d070c 68%, #070407 100%);
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    overflow: hidden;
    user-select: none;
    -webkit-user-select: none;
  }
  .app {
    position: relative;
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 16px 14px 18px;
  }
  .bg-glow {
    position: absolute;
    border-radius: 50%;
    filter: blur(20px);
    opacity: 0.45;
    pointer-events: none;
    animation: floatGlow 6s ease-in-out infinite alternate;
  }
  .g1 { width: 95px; height: 95px; background: #ff2e63; top: 14%; left: 10%; }
  .g2 { width: 115px; height: 115px; background: #ff4d80; top: 24%; right: 8%; animation-delay: 1.5s; }
  .g3 { width: 85px; height: 85px; background: #d61c4e; bottom: 34%; left: 14%; animation-delay: 2.5s; }
  @keyframes floatGlow {
    0% { transform: translateY(0) scale(1); opacity: 0.35; }
    100% { transform: translateY(-14px) scale(1.15); opacity: 0.6; }
  }
  .top-bar {
    position: relative;
    z-index: 5;
    text-align: center;
    padding-top: 6px;
  }
  .header-text {
    font-size: 24px;
    font-weight: 500;
    letter-spacing: 0.5px;
    color: #ffeaf0;
    text-shadow: 0 0 14px rgba(255, 77, 128, 0.55);
    min-height: 32px;
  }
  .replay-btn {
    position: absolute;
    top: 4px;
    right: 4px;
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 130, 165, 0.35);
    color: #ffd6e2;
    font-size: 13px;
    padding: 5px 10px;
    border-radius: 12px;
    cursor: pointer;
    display: none;
    z-index: 10;
  }
  .canvas-wrap {
    position: relative;
    flex: 1;
    width: 100%;
    min-height: 260px;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 3;
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
  .terminal {
    position: relative;
    z-index: 5;
    width: 100%;
    max-width: 440px;
    margin: 0 auto;
    height: 132px;
    background: rgba(15, 16, 22, 0.88);
    border: 1px solid rgba(255, 110, 150, 0.22);
    border-radius: 12px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .term-head {
    height: 28px;
    background: rgba(28, 30, 38, 0.95);
    padding: 0 12px;
    display: flex;
    align-items: center;
    gap: 6px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  }
  .dot { width: 9px; height: 9px; border-radius: 50%; }
  .d-red { background: #ff5f56; }
  .d-yel { background: #ffbd2e; }
  .d-grn { background: #27c93f; }
  .term-title {
    margin-left: 6px;
    font-family: "Courier New", Courier, monospace;
    font-size: 11.5px;
    color: #a9b1c6;
  }
  .term-body {
    flex: 1;
    padding: 8px 12px;
    font-family: "Courier New", Courier, monospace;
    font-size: 11.5px;
    line-height: 1.45;
    color: #d8dee9;
    overflow: hidden;
    white-space: pre-wrap;
  }
  .kw { color: #ff79c6; }
  .fn { color: #8be9fd; }
  .str { color: #f1fa8c; }
  .cm { color: #6272a4; }
</style>
</head>
<body>
<div class="app">
  <div class="bg-glow g1"></div>
  <div class="bg-glow g2"></div>
  <div class="bg-glow g3"></div>

  <div class="top-bar">
    <div class="header-text" id="headerText">для тебя:</div>
    <button class="replay-btn" id="replayBtn">↻ заново</button>
  </div>

  <div class="canvas-wrap" id="canvasWrap">
    <canvas id="scene" width="360" height="440"></canvas>
  </div>

  <div class="terminal">
    <div class="term-head">
      <span class="dot d-red"></span>
      <span class="dot d-yel"></span>
      <span class="dot d-grn"></span>
      <span class="term-title" id="termTitle">love_languages.py — main()</span>
    </div>
    <div class="term-body" id="termBody"><span class="kw">import</span> math, time</div>
  </div>
</div>

<script>
(function() {
  var canvas = document.getElementById('scene');
  var wrap = document.getElementById('canvasWrap');
  var ctx = canvas.getContext('2d');
  var headerText = document.getElementById('headerText');
  var termTitle = document.getElementById('termTitle');
  var termBody = document.getElementById('termBody');
  var replayBtn = document.getElementById('replayBtn');

  var W = 360;
  var H = 440;

  function resize() {
    var rect = wrap.getBoundingClientRect();
    var nw = Math.floor(rect.width || window.innerWidth || 360);
    var nh = Math.floor(rect.height || (window.innerHeight - 200) || 440);
    if (nw > 40 && nh > 40) {
      W = nw;
      H = nh;
      canvas.width = W;
      canvas.height = H;
    }
  }
  resize();
  window.addEventListener('resize', resize);

  var phrases = [
    "Я люблю тебя",
    "I love you",
    "Te amo",
    "Je t'aime",
    "Ti amo",
    "Ich liebe dich",
    "愛してる",
    "사랑해",
    "我爱你",
    "Eu te amo",
    "Seni seviyorum",
    "Σ' αγαπώ",
    "Kocham cię",
    "Miluji tě",
    "Te iubesc",
    "Ik hou van jou",
    "Jeg elsker dig",
    "Jag älskar dig",
    "Minä rakastan sinua",
    "Szeretlek",
    "Мен сені сүйемін",
    "Я цябе кахаю",
    "Я тебе кохаю",
    "მიყვარხარ",
    "Ես քեզ սիրում եմ",
    "Səni sevirəm",
    "أحبك",
    "אני אוהב אותך",
    "मैं तुमसे प्यार करता हूँ",
    "ฉันรักคุณ",
    "Anh yêu em",
    "Mahal kita",
    "Aku cinta kamu",
    "Aloha wau iā ʻoe",
    "Amo-te",
    "Ngiyakuthanda",
    "Ég elska þig",
    "Volim te",
    "Ljubim te",
    "Obicham te"
  ];

  var codeLines = [
    '<span class="kw">import</span> math, time',
    '<span class="kw">def</span> <span class="fn">build_heart</span>(languages=<span class="str">40</span>):',
    '    <span class="cm"># 3D parametric heart spiral</span>',
    '    <span class="kw">for</span> i, phrase <span class="kw">in</span> enumerate(langs):',
    '        t = (i / len(langs)) * <span class="str">2</span> * math.pi',
    '        x = <span class="str">16</span> * math.sin(t) ** <span class="str">3</span>',
    '        y = <span class="str">13</span>*cos(t) - <span class="str">5</span>*cos(<span class="str">2</span>*t)',
    '        <span class="fn">render_phrase</span>(phrase, x, y)',
    '    <span class="kw">return</span> <span class="str">"Я люблю тебя ❤️"</span>'
  ];

  var nodes = [];
  var palette = ['#ff4d80', '#ff85a2', '#ff2a6d', '#ffb3c6', '#ff5c8a', '#ffffff'];

  // Внешний плотный контур сердца + внутренние слои из фраз
  var rings = [
    { scale: 1.00, count: 44, zOffset: 0.00, sizeMul: 1.00 },
    { scale: 0.78, count: 32, zOffset: 0.28, sizeMul: 0.88 },
    { scale: 0.78, count: 32, zOffset: -0.28, sizeMul: 0.88 },
    { scale: 0.54, count: 20, zOffset: 0.42, sizeMul: 0.78 },
    { scale: 0.54, count: 20, zOffset: -0.42, sizeMul: 0.78 },
    { scale: 0.28, count: 10, zOffset: 0.00, sizeMul: 0.72 }
  ];

  var idxCounter = 0;
  for (var r = 0; r < rings.length; r++) {
    var ring = rings[r];
    for (var i = 0; i < ring.count; i++) {
      var u = (i / ring.count) * Math.PI * 2 + r * 0.31;
      var hx = 16 * Math.pow(Math.sin(u), 3);
      var hy = 13 * Math.cos(u) - 5 * Math.cos(2 * u) - 2 * Math.cos(3 * u) - Math.cos(4 * u);
      hx /= 16.5;
      hy /= 16.5;

      var phraseText = phrases[idxCounter % phrases.length];
      var color = palette[idxCounter % palette.length];
      // Порядок появления: от центра и снизу вверх по спирали
      var orderNorm = idxCounter / 158;

      nodes.push({
        x: hx * ring.scale,
        y: hy * ring.scale + 0.10,
        z: ring.zOffset + Math.sin(u * 2) * 0.12,
        text: phraseText,
        color: color,
        sizeMul: ring.sizeMul,
        appearAt: orderNorm * 9.5
      });
      idxCounter++;
    }
  }

  // Сортируем порядок появления, чтобы сердце собиралось красиво и плавно
  nodes.sort(function(a, b) {
    return (a.y - b.y) + (Math.abs(a.x) - Math.abs(b.x)) * 0.4;
  });
  for (var n = 0; n < nodes.length; n++) {
    nodes[n].appearAt = (n / nodes.length) * 9.5;
  }

  var startTime = Date.now();
  var finished = false;

  function resetAnimation() {
    startTime = Date.now();
    finished = false;
    replayBtn.style.display = 'none';
    headerText.textContent = 'для тебя:';
  }
  replayBtn.addEventListener('click', resetAnimation);

  function render() {
    if (W <= 40 || H <= 40) resize();
    var elapsed = (Date.now() - startTime) / 1000;

    ctx.clearRect(0, 0, W, H);
    var cx = W / 2;
    var cy = H * 0.48;
    var scaleBase = Math.min(W, H) * 0.44;

    if (elapsed >= 10.5 && !finished) {
      finished = true;
      replayBtn.style.display = 'block';
    }

    if (elapsed < 9.5) {
      headerText.textContent = 'для тебя:';
    } else {
      headerText.textContent = 'я люблю тебя ❤️';
    }

    var lineCount = Math.min(codeLines.length, Math.floor(elapsed * 1.1) + 1);
    termBody.innerHTML = codeLines.slice(0, lineCount).join('<br>');

    // Мягкое 3D-покачивание и вращение
    var rotY = Math.sin(elapsed * 0.55) * 0.55;
    var cosY = Math.cos(rotY);
    var sinY = Math.sin(rotY);

    // Лёгкая пульсация после сборки
    var beat = elapsed > 9.5 ? (1 + 0.055 * Math.sin((elapsed - 9.5) * 4.2)) : 1.0;
    var totalScale = scaleBase * beat;

    var drawList = [];
    for (var i = 0; i < nodes.length; i++) {
      var nd = nodes[i];
      if (elapsed < nd.appearAt) continue;

      var age = elapsed - nd.appearAt;
      var fade = Math.min(1, age / 1.1);
      // Плавный вылет из глубины на своё место
      var ease = 1 - Math.pow(1 - fade, 3);
      var curScale = totalScale * (0.45 + 0.55 * ease);

      var rx = nd.x * cosY - nd.z * sinY;
      var rz = nd.x * sinY + nd.z * cosY;
      var persp = 2.6 / (2.6 - rz);

      var depthAlpha = 0.35 + 0.65 * ((rz + 0.65) / 1.3);
      drawList.push({
        sx: cx + rx * curScale * persp,
        sy: cy - nd.y * curScale * persp,
        z: rz,
        fontSize: Math.max(8, Math.round(10.5 * nd.sizeMul * persp)),
        color: nd.color,
        text: nd.text,
        alpha: fade * depthAlpha
      });
    }

    drawList.sort(function(a, b) { return a.z - b.z; });

    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    for (var k = 0; k < drawList.length; k++) {
      var item = drawList[k];
      ctx.globalAlpha = Math.max(0.05, Math.min(1, item.alpha));
      ctx.fillStyle = item.color;
      if (item.z > 0.25) {
        ctx.shadowColor = '#ff2a6d';
        ctx.shadowBlur = 6;
      } else {
        ctx.shadowBlur = 0;
      }
      ctx.font = '600 ' + item.fontSize + 'px -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif';
      ctx.fillText(item.text, item.sx, item.sy);
    }
    ctx.shadowBlur = 0;
    ctx.globalAlpha = 1;
  }

  render();
  setInterval(render, 40);
})();
</script>
</body>
</html>
