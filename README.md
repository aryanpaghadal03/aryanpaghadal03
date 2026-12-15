<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Firefly Catcher | Aryan Paghadal</title>
<style>
  html, body { margin: 0; height: 100%; overflow: hidden; background: #070d1f; touch-action: none; -webkit-user-select: none; user-select: none; }
  canvas { display: block; width: 100%; height: 100%; cursor: none; }
  #back {
    position: fixed; left: 14px; bottom: 12px; z-index: 5;
    font: 600 13px system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    color: #cfe8ff; text-decoration: none; background: rgba(8, 16, 40, .55);
    padding: 7px 12px; border-radius: 999px; border: 1px solid rgba(255, 255, 255, .18);
    backdrop-filter: blur(4px);
  }
  #back:hover { color: #ffe9a8; border-color: rgba(255, 233, 168, .6); }
</style>
</head>
<body>
<canvas id="c"></canvas>
<a id="back" href="https://github.com/aryanpaghadal03">&larr; Back to Aryan's GitHub</a>

<script>
(() => {
  const cv = document.getElementById('c');
  const ctx = cv.getContext('2d');
  const DURATION = 45;
  const rand = (a, b) => a + Math.random() * (b - a);
  const clamp = (v, a, b) => Math.max(a, Math.min(b, v));

  let W = 0, H = 0, DPR = 1, sc = 1;
  let stars = [], treesBack = [], treesFront = [];
  const mouse = { x: -200, y: -200, type: 'mouse', pulse: 0 };
  let state = 'menu', timeLeft = DURATION, score = 0, combo = 0, mult = 1;
  let best = 0, newBest = false, overAt = 0, t = 0, nextShoot = 3, caught = 0;
  try { best = +localStorage.getItem('firefly_best') || 0; } catch (e) {}

  const flies = [], parts = [], floaters = [], ripples = [], shoots = [];

  function resize() {
    DPR = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth; H = window.innerHeight;
    cv.width = W * DPR; cv.height = H * DPR;
    ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
    sc = clamp(Math.min(W / 900, H / 600), 0.6, 1.2);
    stars = Array.from({ length: Math.floor(W * H / 8000) }, () => ({
      x: rand(0, W), y: rand(0, H * 0.62), r: rand(0.4, 1.6), p: rand(0, 6.28), s: rand(0.5, 2)
    }));
    treesBack = Array.from({ length: Math.ceil(W / 55) + 2 }, (_, i) => ({ x: i * 55 + rand(-15, 15), s: rand(0.7, 1.1) }));
    treesFront = Array.from({ length: Math.ceil(W / 95) + 2 }, (_, i) => ({ x: i * 95 + rand(-25, 25), s: rand(1.1, 1.8) }));
  }
  window.addEventListener('resize', resize);
  resize();

  /* ---------- game flow ---------- */
  function start() {
    state = 'play'; timeLeft = DURATION; score = 0; combo = 0; mult = 1; caught = 0; newBest = false;
  }
  function end() {
    state = 'over'; overAt = t;
    if (score > best) {
      best = score; newBest = true;
      try { localStorage.setItem('firefly_best', String(best)); } catch (e) {}
    }
  }

  function spawn() {
    const gold = Math.random() < 0.12;
    const a = rand(0, Math.PI * 2);
    const sp = gold ? rand(110, 150) : rand(45, 95);
    flies.push({
      x: rand(W * 0.05, W * 0.95), y: rand(H * 0.15, H * 0.8),
      a, sp, gold, size: gold ? 5.5 : rand(3.2, 4.6), age: 0,
      life: gold ? rand(3, 4.2) : rand(5, 8), ph: rand(0, 6.28)
    });
  }

  function burst(x, y, gold) {
    const n = gold ? 26 : 14;
    for (let i = 0; i < n; i++) {
      const a = rand(0, Math.PI * 2), s = rand(40, gold ? 260 : 190);
      parts.push({ x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s, life: 0, max: rand(0.5, 1.0),
        r: rand(1.5, 3.2), c: gold ? [255, 214, 90] : [190, 255, 120] });
    }
  }

  function tryCatch(x, y) {
    const rad = (mouse.type === 'touch' ? 54 : 38) * sc;
    let bestF = null, bestD = 1e9;
    for (const f of flies) {
      const al = flyAlpha(f);
      if (al < 0.3) continue;
      const d = Math.hypot(f.x - x, f.y - y) - f.size;
      if (d < rad && d < bestD) { bestD = d; bestF = f; }
    }
    mouse.pulse = 1;
    if (bestF) {
      const f = bestF;
      combo++; mult = Math.min(5, 1 + Math.floor(combo / 5));
      const pts = (f.gold ? 5 : 1) * mult;
      score += pts; caught++;
      burst(f.x, f.y, f.gold);
      floaters.push({ x: f.x, y: f.y - 10, txt: '+' + pts, life: 0, c: f.gold ? '#ffd65a' : '#c9ff9a' });
      if (f.gold) {
        timeLeft += 2;
        floaters.push({ x: f.x, y: f.y - 36, txt: '+2s', life: 0, c: '#8fd8ff' });
      }
      flies.splice(flies.indexOf(f), 1);
    } else {
      combo = 0; mult = 1;
      ripples.push({ x, y, life: 0 });
    }
  }

  function press(x, y) {
    if (state === 'menu') { start(); return; }
    if (state === 'over') { if (t - overAt > 0.8) start(); return; }
    tryCatch(x, y);
  }

  function flyAlpha(f) {
    return Math.min(1, f.age / 0.6, (f.life - f.age) / 1.0);
  }

  /* ---------- input ---------- */
  cv.addEventListener('pointermove', e => { mouse.x = e.clientX; mouse.y = e.clientY; mouse.type = e.pointerType; });
  cv.addEventListener('pointerdown', e => {
    e.preventDefault();
    mouse.x = e.clientX; mouse.y = e.clientY; mouse.type = e.pointerType;
    press(e.clientX, e.clientY);
  });
  cv.addEventListener('pointerup', e => { if (e.pointerType === 'touch') { mouse.x = -200; mouse.y = -200; } });
  cv.addEventListener('pointerleave', () => { mouse.x = -200; mouse.y = -200; });
  cv.addEventListener('contextmenu', e => e.preventDefault());
  window.addEventListener('keydown', e => {
    if (e.code === 'Space' || e.code === 'Enter') {
      e.preventDefault();
      if (state === 'menu' || (state === 'over' && t - overAt > 0.8)) start();
    }
  });

  /* ---------- update ---------- */
  function update(dt) {
    t += dt;
    if (state === 'play') {
      timeLeft -= dt;
      if (timeLeft <= 0) { timeLeft = 0; end(); }
    }
    const target = state === 'play' ? 11 + Math.min(6, Math.floor((DURATION - timeLeft) / 8)) : 7;
    if (flies.length < target && Math.random() < dt * 5) spawn();

    for (let i = flies.length - 1; i >= 0; i--) {
      const f = flies[i];
      f.age += dt;
      f.a += (Math.random() - 0.5) * 6 * dt;
      f.x += Math.cos(f.a) * f.sp * dt;
      f.y += Math.sin(f.a) * f.sp * dt;
      if (f.x < 20) { f.x = 20; f.a = Math.PI - f.a; }
      if (f.x > W - 20) { f.x = W - 20; f.a = Math.PI - f.a; }
      if (f.y < H * 0.12) { f.y = H * 0.12; f.a = -f.a; }
      if (f.y > H * 0.84) { f.y = H * 0.84; f.a = -f.a; }
      if (f.age >= f.life) flies.splice(i, 1);
    }
    for (let i = parts.length - 1; i >= 0; i--) {
      const p = parts[i]; p.life += dt;
      p.x += p.vx * dt; p.y += p.vy * dt; p.vy += 120 * dt; p.vx *= 0.985;
      if (p.life > p.max) parts.splice(i, 1);
    }
    for (let i = floaters.length - 1; i >= 0; i--) {
      const f = floaters[i]; f.life += dt; f.y -= 40 * dt;
      if (f.life > 0.9) floaters.splice(i, 1);
    }
    for (let i = ripples.length - 1; i >= 0; i--) {
      ripples[i].life += dt; if (ripples[i].life > 0.5) ripples.splice(i, 1);
    }
    for (let i = shoots.length - 1; i >= 0; i--) {
      const s = shoots[i]; s.life += dt; s.x += s.vx * dt; s.y += s.vy * dt;
      if (s.life > 0.9) shoots.splice(i, 1);
    }
    nextShoot -= dt;
    if (nextShoot <= 0) {
      shoots.push({ x: rand(0, W * 0.7), y: rand(0, H * 0.25), vx: 520, vy: 210, life: 0 });
      nextShoot = rand(4, 9);
    }
    mouse.pulse = Math.max(0, mouse.pulse - dt * 4);
  }

  /* ---------- drawing helpers ---------- */
  function ridge(base, amp, seed, color, off) {
    ctx.beginPath(); ctx.moveTo(-20, H);
    for (let x = -20; x <= W + 20; x += 10) {
      const xx = x + off;
      const y = base - amp * (0.5 + 0.5 * (0.55 * Math.sin(xx * 0.004 + seed) + 0.3 * Math.sin(xx * 0.011 + seed * 2.3) + 0.15 * Math.sin(xx * 0.027 + seed * 4.1)));
      ctx.lineTo(x, y);
    }
    ctx.lineTo(W + 20, H); ctx.closePath(); ctx.fillStyle = color; ctx.fill();
  }

  function pine(x, baseY, s, color) {
    const h = 70 * s, w = 34 * s;
    ctx.fillStyle = color; ctx.beginPath();
    for (let i = 0; i < 3; i++) {
      const top = baseY - h + i * h * 0.28, bot = top + h * 0.42, half = (w / 2) * (0.6 + 0.22 * i);
      ctx.moveTo(x, top); ctx.lineTo(x - half, bot); ctx.lineTo(x + half, bot);
    }
    ctx.fill();
    ctx.fillRect(x - 2 * s, baseY - h * 0.1, 4 * s, h * 0.12);
  }

  function text(str, x, y, size, color, align, weight) {
    ctx.font = (weight || 600) + ' ' + size + 'px system-ui, -apple-system, "Segoe UI", Roboto, sans-serif';
    ctx.textAlign = align || 'center'; ctx.textBaseline = 'middle'; ctx.fillStyle = color;
    ctx.fillText(str, x, y);
  }

  function glowText(str, x, y, size, color, glow, align, weight) {
    ctx.save(); ctx.shadowColor = glow; ctx.shadowBlur = 18;
    text(str, x, y, size, color, align, weight); ctx.restore();
  }

  function rrect(x, y, w, h, r) {
    ctx.beginPath();
    if (ctx.roundRect) ctx.roundRect(x, y, w, h, r); else ctx.rect(x, y, w, h);
  }

  function drawFly(f) {
    const al = flyAlpha(f); if (al <= 0) return;
    const c = f.gold ? '255,214,90' : '190,255,120';
    const flick = 0.75 + 0.25 * Math.sin(t * 6 + f.ph);
    const R = f.size;
    const g = ctx.createRadialGradient(f.x, f.y, 0, f.x, f.y, R * 6);
    g.addColorStop(0, 'rgba(' + c + ',' + (0.95 * al * flick) + ')');
    g.addColorStop(0.25, 'rgba(' + c + ',' + (0.35 * al * flick) + ')');
    g.addColorStop(1, 'rgba(' + c + ',0)');
    ctx.fillStyle = g; ctx.beginPath(); ctx.arc(f.x, f.y, R * 6, 0, 6.2832); ctx.fill();
    ctx.fillStyle = 'rgba(255,255,235,' + al + ')';
    ctx.beginPath(); ctx.arc(f.x, f.y, R * 0.55, 0, 6.2832); ctx.fill();
  }

  /* ---------- render ---------- */
  function render() {
    const px = clamp(mouse.x < 0 ? W / 2 : mouse.x, 0, W);
    const par = (px - W / 2) / W;

    const sky = ctx.createLinearGradient(0, 0, 0, H);
    sky.addColorStop(0, '#060b1c'); sky.addColorStop(0.55, '#14224a'); sky.addColorStop(1, '#3a3a73');
    ctx.fillStyle = sky; ctx.fillRect(0, 0, W, H);

    for (const s of stars) {
      ctx.globalAlpha = 0.35 + 0.65 * (0.5 + 0.5 * Math.sin(t * s.s + s.p));
      ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, 6.2832); ctx.fill();
    }
    ctx.globalAlpha = 1;

    const mx = W * 0.82, my = H * 0.17, mr = 36 * sc;
    const mg = ctx.createRadialGradient(mx, my, 0, mx, my, mr * 4.5);
    mg.addColorStop(0, 'rgba(255,255,255,.55)'); mg.addColorStop(0.3, 'rgba(190,210,255,.22)'); mg.addColorStop(1, 'rgba(150,180,255,0)');
    ctx.fillStyle = mg; ctx.beginPath(); ctx.arc(mx, my, mr * 4.5, 0, 6.2832); ctx.fill();
    ctx.fillStyle = '#fbfcff'; ctx.beginPath(); ctx.arc(mx, my, mr, 0, 6.2832); ctx.fill();
    ctx.fillStyle = 'rgba(120,140,190,.18)';
    ctx.beginPath(); ctx.arc(mx - mr * 0.3, my - mr * 0.15, mr * 0.28, 0, 6.2832); ctx.fill();
    ctx.beginPath(); ctx.arc(mx + mr * 0.35, my + mr * 0.3, mr * 0.2, 0, 6.2832); ctx.fill();

    for (const s of shoots) {
      const a = 1 - s.life / 0.9;
      const g = ctx.createLinearGradient(s.x, s.y, s.x - s.vx * 0.12, s.y - s.vy * 0.12);
      g.addColorStop(0, 'rgba(255,255,255,' + a + ')'); g.addColorStop(1, 'rgba(255,255,255,0)');
      ctx.strokeStyle = g; ctx.lineWidth = 2; ctx.beginPath();
      ctx.moveTo(s.x, s.y); ctx.lineTo(s.x - s.vx * 0.12, s.y - s.vy * 0.12); ctx.stroke();
    }

    ridge(H * 0.62, H * 0.17, 1.3, '#1d2d5c', par * -10);
    ridge(H * 0.72, H * 0.13, 4.2, '#142348', par * -22);
    for (const tr of treesBack) pine(tr.x + par * -34, H * 0.87, tr.s, '#0c2420');
    const gr = ctx.createLinearGradient(0, H * 0.85, 0, H);
    gr.addColorStop(0, '#0d2a24'); gr.addColorStop(1, '#06130f');
    ctx.fillStyle = gr; ctx.fillRect(0, H * 0.86, W, H * 0.14 + 2);

    ctx.globalCompositeOperation = 'lighter';
    for (const f of flies) drawFly(f);
    ctx.globalCompositeOperation = 'source-over';

    for (const tr of treesFront) pine(tr.x + par * -58, H * 1.0, tr.s, '#050f0c');

    ctx.globalCompositeOperation = 'lighter';
    for (const p of parts) {
      const a = 1 - p.life / p.max;
      ctx.fillStyle = 'rgba(' + p.c[0] + ',' + p.c[1] + ',' + p.c[2] + ',' + a + ')';
      ctx.beginPath(); ctx.arc(p.x, p.y, p.r * (0.5 + a), 0, 6.2832); ctx.fill();
    }
    ctx.globalCompositeOperation = 'source-over';

    for (const r of ripples) {
      const a = 1 - r.life / 0.5;
      ctx.strokeStyle = 'rgba(255,140,120,' + a + ')'; ctx.lineWidth = 2;
      ctx.beginPath(); ctx.arc(r.x, r.y, 8 + r.life * 60, 0, 6.2832); ctx.stroke();
    }
    for (const f of floaters) {
      ctx.globalAlpha = 1 - f.life / 0.9;
      glowText(f.txt, f.x, f.y, 24 * sc, f.c, f.c);
    }
    ctx.globalAlpha = 1;

    if (state === 'play') drawHUD();
    if (state === 'menu') drawMenu();
    if (state === 'over') drawOver();
    drawCursor();
  }

  function drawHUD() {
    const bw = Math.min(W * 0.5, 440), x0 = (W - bw) / 2, y0 = 16;
    ctx.fillStyle = 'rgba(255,255,255,.15)'; rrect(x0, y0, bw, 9, 5); ctx.fill();
    const ratio = clamp(timeLeft / DURATION, 0, 1);
    ctx.fillStyle = ratio > 0.3 ? '#8cf27a' : '#ff9f43';
    if (ratio > 0) { rrect(x0, y0, bw * ratio, 9, 5); ctx.fill(); }
    glowText(Math.ceil(timeLeft) + 's', W / 2, 44, 20 * sc, '#fff', 'rgba(255,255,255,.4)');
    glowText('Score ' + score, 18, 40, 22 * sc, '#fff', 'rgba(140,242,122,.5)', 'left');
    text('Best ' + Math.max(best, score), W - 18, 40, 18 * sc, 'rgba(255,255,255,.75)', 'right');
    if (mult > 1) glowText('x' + mult + ' COMBO', W / 2, 72, 22 * sc, '#ffd65a', '#ffb347', 'center', 800);
    else if (combo > 1) text(combo + ' in a row', W / 2, 72, 17 * sc, 'rgba(255,255,255,.7)');
  }

  function dim(a) { ctx.fillStyle = 'rgba(5,10,28,' + a + ')'; ctx.fillRect(0, 0, W, H); }

  function drawMenu() {
    dim(0.5);
    glowText('Firefly Catcher', W / 2, H * 0.3, 64 * sc, '#ffe9a8', '#ffb347', 'center', 800);
    text('Catch the glowing fireflies before they fade away', W / 2, H * 0.3 + 56 * sc, 20 * sc, '#cfe8ff');
    text('Golden fireflies = 5 points and +2 seconds', W / 2, H * 0.3 + 100 * sc, 17 * sc, '#ffd65a');
    text('Chain catches for up to x5 combo. A missed click breaks it!', W / 2, H * 0.3 + 128 * sc, 17 * sc, 'rgba(255,255,255,.8)');
    const a = 0.6 + 0.4 * Math.sin(t * 3);
    ctx.globalAlpha = a;
    glowText('Tap / click / press Space to start', W / 2, H * 0.3 + 190 * sc, 24 * sc, '#8cf27a', '#8cf27a', 'center', 700);
    ctx.globalAlpha = 1;
    if (best > 0) text('Your best: ' + best, W / 2, H * 0.3 + 232 * sc, 17 * sc, 'rgba(255,255,255,.7)');
  }

  function drawOver() {
    dim(0.55);
    glowText("Time's up!", W / 2, H * 0.28, 58 * sc, '#ffe9a8', '#ffb347', 'center', 800);
    glowText(score + ' points', W / 2, H * 0.28 + 66 * sc, 36 * sc, '#fff', 'rgba(140,242,122,.6)', 'center', 700);
    text(caught + ' fireflies caught', W / 2, H * 0.28 + 108 * sc, 18 * sc, '#cfe8ff');
    if (newBest) glowText('New personal best!', W / 2, H * 0.28 + 148 * sc, 24 * sc, '#ffd65a', '#ffb347', 'center', 800);
    else text('Best: ' + best, W / 2, H * 0.28 + 148 * sc, 20 * sc, 'rgba(255,255,255,.75)');
    if (t - overAt > 0.8) {
      ctx.globalAlpha = 0.6 + 0.4 * Math.sin(t * 3);
      glowText('Tap / click / press Space to play again', W / 2, H * 0.28 + 205 * sc, 22 * sc, '#8cf27a', '#8cf27a', 'center', 700);
      ctx.globalAlpha = 1;
    }
  }

  function drawCursor() {
    if (mouse.x < 0) return;
    const r = (state === 'play' ? 26 : 18) * sc + mouse.pulse * 12;
    ctx.save();
    ctx.shadowColor = '#ffd27a'; ctx.shadowBlur = 14;
    ctx.strokeStyle = 'rgba(255,214,120,.95)'; ctx.lineWidth = 2;
    ctx.beginPath(); ctx.arc(mouse.x, mouse.y, r, 0, 6.2832); ctx.stroke();
    ctx.fillStyle = 'rgba(255,214,120,.95)';
    ctx.beginPath(); ctx.arc(mouse.x, mouse.y, 2.5, 0, 6.2832); ctx.fill();
    ctx.restore();
  }

  /* ---------- loop ---------- */
  let last = performance.now();
  function frame(now) {
    const dt = Math.min(0.05, (now - last) / 1000); last = now;
    update(dt); render();
    requestAnimationFrame(frame);
  }
  for (let i = 0; i < 7; i++) { spawn(); flies[i].age = rand(0, 2); }
  requestAnimationFrame(frame);
})();
</script>
</body>
</html>
