<!doctype html>

<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mình hẹn hò nhé? — Mini Web</title>
  <style>
    :root{
      --card-w:380px; --radius:24px;
      --grad1:#f06; --grad2:#ff7a66; --text:#fff;
      --accent:#2ecf8f; --muted:#f0f0f0;
    }
    *{box-sizing:border-box}
    body{
      margin:0; min-height:100vh; display:grid; place-items:center; background:#f6efe8;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
    }.frame{
  width:calc(var(--card-w) + 40px); padding:20px; background:#fff; border-radius:20px; box-shadow:0 20px 30px rgba(10,10,10,0.08);
}

.card{
  width:var(--card-w); height:720px; border-radius:var(--radius); overflow:hidden; margin:0 auto;
  background:linear-gradient(180deg,var(--grad1),var(--grad2)); color:var(--text);
  display:flex; flex-direction:column; align-items:center; padding:36px 20px; position:relative;
}

.cat{
  width:160px; height:160px; margin-top:6px; filter:drop-shadow(0 6px 12px rgba(0,0,0,0.12));
}

h1{font-size:36px; text-align:center; margin:28px 0 10px; line-height:1.05}
.subtitle{font-size:18px; opacity:0.95}

.buttons{display:flex; gap:18px; margin-top:36px; position:relative;}
.btn{
  padding:12px 26px; border-radius:999px; border:none; font-size:16px; cursor:pointer; box-shadow:0 8px 18px rgba(0,0,0,0.12);
  display:inline-flex; align-items:center; gap:10px; user-select:none;
  transition: transform 0.3s ease, font-size 0.3s ease;
  position:relative;
}
.btn-yes{background:var(--accent); color:white; z-index:2}
.btn-no{background:rgba(255,255,255,0.85); color:#222; position:absolute;}

/* response modal */
.modal{position:absolute; inset:0; display:grid; place-items:center; background:transparent; pointer-events:none}
.dialog{min-width:260px; padding:18px 20px; border-radius:14px; background:rgba(255,255,255,0.95); color:#222; box-shadow:0 20px 40px rgba(0,0,0,0.12); text-align:center; transform:translateY(20px) scale(0.98); opacity:0; transition:all .28s cubic-bezier(.2,.9,.3,1); pointer-events:auto}
.dialog.show{opacity:1; transform:translateY(0) scale(1)}
.dialog h2{margin:6px 0; font-size:20px}
.dialog p{margin:6px 0 0; font-size:14px; color:#444}

/* floating hearts */
.heart{
  position:absolute; width:28px; height:28px; opacity:0; transform:translateY(0) scale(0.8);
  animation:floatUp 1600ms linear infinite;
  pointer-events:none;
}
@keyframes floatUp{
  0%{opacity:1; transform:translateY(0) scale(0.9)}
  100%{opacity:0; transform:translateY(-160px) scale(1.2)}
}

/* responsive */
@media (max-width:420px){:root{--card-w:340px} .card{height:700px} h1{font-size:30px}}

  </style>
</head>
<body>
  <div class="frame">
    <div class="card" role="main">
      <!-- Simple inline SVG cat (cute) -->
      <svg class="cat" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
        <defs>
          <linearGradient id="g" x1="0" x2="0" y1="0" y2="1">
            <stop offset="0" stop-color="#fff"/>
            <stop offset="1" stop-color="#ffecec"/>
          </linearGradient>
        </defs>
        <rect width="100%" height="100%" rx="24" fill="none"/>
        <g transform="translate(10,8)">
          <ellipse cx="90" cy="110" rx="62" ry="70" fill="url(#g)" stroke="#3a1f1f" stroke-width="4"/>
          <path d="M34 78 C22 58,30 34,54 36 C72 20,110 20,128 36 C155 34,167 58,156 78" fill="#fff" stroke="#3a1f1f" stroke-width="4"/>
          <circle cx="66" cy="86" r="6" fill="#f8c0c0" opacity="0.9"/>
          <circle cx="116" cy="86" r="6" fill="#f8c0c0" opacity="0.9"/>
          <path d="M78 106 q10 8 24 0" stroke="#3a1f1f" stroke-width="4" fill="none" stroke-linecap="round"/>
          <path d="M80 66 q10 -8 28 0" stroke="#3a1f1f" stroke-width="3" fill="none" stroke-linecap="round" opacity="0.6"/>
        </g>
      </svg><h1>Mình hẹn hò nhé? <span style="font-size:22px">🌹</span></h1>
  <div class="subtitle">Chọn đi, mình đang hồi hộp lắm 💓</div>

  <div class="buttons" role="group" aria-label="Chọn phản hồi">
    <button class="btn btn-yes" id="yesBtn">💖 Oke 💞</button>
    <button class="btn btn-no" id="noBtn">😭 Nah 😥</button>
  </div>

  <div class="modal" id="modal">
    <div class="dialog" id="dialog">
      <h2 id="dialogTitle"></h2>
      <p id="dialogText"></p>
    </div>
  </div>

  <!-- hearts container -->
  <div id="hearts"></div>
</div>

  </div><script>
  const yesBtn = document.getElementById('yesBtn');
  const noBtn = document.getElementById('noBtn');
  const dialog = document.getElementById('dialog');
  const dialogTitle = document.getElementById('dialogTitle');
  const dialogText = document.getElementById('dialogText');
  const hearts = document.getElementById('hearts');

  function showDialog(title, text){
    dialogTitle.textContent = title;
    dialogText.textContent = text;
    dialog.classList.add('show');
    setTimeout(()=> dialog.classList.remove('show'), 3200);
  }

  function spawnHeart(x){
    const el = document.createElement('div');
    el.className = 'heart';
    el.style.left = (x ?? (Math.random()*60 + 30)) + 'px';
    el.style.bottom = '28px';
    el.innerHTML = '❤️';
    hearts.appendChild(el);
    const dur = 1200 + Math.random()*900;
    el.style.animationDuration = dur + 'ms';
    setTimeout(()=> el.remove(), dur+50);
  }

  yesBtn.addEventListener('click', ()=>{
    showDialog('Tuyệt quá! 🎉','Mình vui lắm. Hẹn nhau đi chơi nhé!');
    for(let i=0;i<12;i++){ setTimeout(()=>spawnHeart(40 + Math.random()*300), i*80); }
  });

  // Khi bấm No: nút chạy sang vị trí khác + nút Yes to dần
  noBtn.addEventListener('mouseover', ()=>{
    // random vị trí trong khung .buttons
    const x = Math.random()*200 - 100;
    const y = Math.random()*100 - 50;
    noBtn.style.transform = `translate(${x}px, ${y}px)`;

    // làm nút Yes to dần mỗi lần No bị tránh
    let size = parseFloat(window.getComputedStyle(yesBtn).fontSize);
    yesBtn.style.fontSize = (size + 2) + 'px';
  });

  noBtn.addEventListener('click', ()=>{
    showDialog('Ôi... 😢','Không sao đâu, vẫn yêu đời nhé!');
  });

  document.addEventListener('keydown', (e)=>{
    if(e.key.toLowerCase()==='y') yesBtn.click();
    if(e.key.toLowerCase()==='n') noBtn.click();
  });
</script></body>
</html>
