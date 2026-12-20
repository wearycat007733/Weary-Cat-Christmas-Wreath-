# Weary-Cat-Christmas-Wreath-
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Christmas Wreath — weary.cat</title>
  <style>
    :root { --bg-page:#faf6f0; --panel-bg:#fff; --accent:#3e2b20; --text-main:#3e352f; --text-sub:#7a6e65; --border:#e7dfd4; }
    * { box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
    body { margin:0; padding:16px 14px 48px; font-family:-apple-system,BlinkMacSystemFont,"Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif; background:var(--bg-page); color:var(--text-main); display:flex; flex-direction:column; align-items:center; min-height:100vh; }
    header { text-align:center; margin-bottom:14px; width:100%; max-width:440px; }
    .title-img { width:100%; max-width:360px; height:auto; display:block; margin:0 auto; mix-blend-mode:multiply; }
    .app-container { width:100%; max-width:980px; display:flex; flex-wrap:wrap; gap:24px; justify-content:center; align-items:flex-start; }
    .canvas-wrapper { flex:1 1 320px; max-width:440px; width:100%; background:var(--panel-bg); padding:12px; border-radius:16px; border:1px solid var(--border); box-shadow:0 10px 28px rgba(62,53,47,.08); }
    .canvas-stage { position:relative; width:100%; aspect-ratio:4/6; border-radius:10px; overflow:hidden; background:#efe7d8; touch-action:none; }
    canvas { display:block; width:100%; height:100%; cursor:grab; }
    canvas:active { cursor:grabbing; }
    .canvas-tip { margin:8px 0 0; font-size:.78rem; color:var(--text-sub); text-align:center; }
    .controls { flex:1 1 320px; max-width:460px; width:100%; display:flex; flex-direction:column; gap:16px; }
    .card { background:var(--panel-bg); border:1px solid var(--border); border-radius:16px; padding:16px; box-shadow:0 6px 18px rgba(62,53,47,.04); }
    .card h2 { margin:0 0 12px; font-size:.96rem; color:var(--text-main); }
    .ornament-title-img { width:210px; max-width:75%; height:auto; display:block; margin:0 auto 12px; mix-blend-mode:multiply; }
    .ornament-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(72px,1fr)); gap:8px; }
    .ornament-btn { background:#faf6f0; border:1.5px solid var(--border); border-radius:12px; padding:6px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:3px; cursor:pointer; }
    .ornament-btn.dark-preview { background:#a67e5d; border-color:#8c6a4a; }
    .ornament-btn.dark-preview span { color:#fffaf4; }
    .ornament-btn img { width:52px; height:52px; object-fit:contain; pointer-events:none; }
    .ornament-btn span { font-size:.68rem; color:var(--text-sub); text-align:center; line-height:1.1; }
    .adjust-row { display:flex; align-items:center; gap:10px; margin-bottom:10px; font-size:.85rem; }
    .adjust-row label { width:42px; color:var(--text-sub); }
    .adjust-row input[type="range"] { flex:1; accent-color:var(--accent); }
    .btn-row { display:flex; gap:8px; flex-wrap:wrap; }
    .bg-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:8px; margin-bottom:10px; }
    .bg-thumb { width:100%; aspect-ratio:4/6; border-radius:8px; border:2px solid transparent; overflow:hidden; padding:0; background:none; cursor:pointer; }
    .bg-thumb.active { border-color:var(--accent); transform:scale(1.03); }
    .bg-thumb img { width:100%; height:100%; object-fit:cover; display:block; }
    button, .file-label { font-family:inherit; font-size:.88rem; border:none; border-radius:10px; padding:10px 12px; cursor:pointer; display:inline-flex; align-items:center; justify-content:center; }
    button:disabled { opacity:.45; cursor:not-allowed; }
    .btn-secondary { background:#f2ebe2; color:var(--text-main); flex:1; }
    .btn-danger { background:#f7e4e2; color:#a94438; flex:1; }
    .done-btn-img { background:none; border:none; padding:4px 0; width:100%; cursor:pointer; display:flex; justify-content:center; align-items:center; }
    .done-btn-img img { width:185px; max-width:70%; height:auto; display:block; mix-blend-mode:multiply; }
    input[type="file"] { display:none; }
    .status-note { font-size:.76rem; color:var(--text-sub); margin:6px 0 0; line-height:1.4; }
    .debug-box { margin-top:10px; padding:10px 12px; border-radius:12px; background:#fff4f2; border:1px solid #ecc7c1; color:#8f3a2f; font-size:.76rem; line-height:1.5; display:none; }
    .modal-backdrop { position:fixed; inset:0; background:rgba(30,26,22,.65); display:none; align-items:center; justify-content:center; padding:20px; z-index:100; }
    .modal-backdrop.open { display:flex; }
    .modal-content { background:#fff; border-radius:16px; padding:18px; max-width:380px; width:100%; text-align:center; }
    .modal-content img { width:100%; aspect-ratio:4/6; object-fit:contain; border-radius:8px; border:1px solid var(--border); margin:10px 0 14px; }
  </style>
</head>
<body>
  <header><img src="IMG_4329.PNG" onerror="this.onerror=null;this.src='IMG_4329.png';" alt="Christmas Wreath made by @weary.cat" class="title-img" /></header>
  <main class="app-container">
    <section class="canvas-wrapper">
      <div class="canvas-stage"><canvas id="wreathCanvas" width="1200" height="1800"></canvas></div>
      <p class="canvas-tip">點選花圈上的吊飾後，可直接拖曳移動位置</p>
      <div class="debug-box" id="debugBox"></div>
    </section>
    <section class="controls">
      <div class="card">
        <img src="IMG_4345.PNG" onerror="this.onerror=null;this.src='IMG_4345.png';" alt="Christmas Ornament" class="ornament-title-img" />
        <div class="ornament-grid" id="ornamentList"></div>
      </div>
      <div class="card">
        <h2>調整選中的吊飾</h2>
        <div class="adjust-row"><label for="scaleSlider">大小</label><input type="range" id="scaleSlider" min="0.4" max="2.2" step="0.05" value="1" disabled /></div>
        <div class="adjust-row"><label for="rotateSlider">旋轉</label><input type="range" id="rotateSlider" min="-180" max="180" step="1" value="0" disabled /></div>
        <div class="btn-row">
          <button type="button" class="btn-danger" id="deleteBtn" disabled>刪除選取</button>
          <button type="button" class="btn-secondary" id="clearBtn">全部清空</button>
        </div>
      </div>
      <div class="card">
        <h2>選擇背景</h2>
        <div class="bg-grid" id="bgGrid"></div>
        <label class="file-label btn-secondary" style="width:100%;" for="bgUploadInput">上傳我的照片當背景</label>
        <input type="file" id="bgUploadInput" accept="image/*" />
        <p class="status-note">上傳自己的照片時，會自動加上底部 <strong>weary.cat</strong> 浮水印並等比例裁切為 4×6。</p>
      </div>
      <button type="button" class="done-btn-img" id="exportBtn" aria-label="DONE"><img src="IMG_4328.PNG" onerror="this.onerror=null;this.src='IMG_4328.png';" alt="DONE" /></button>
    </section>
  </main>
  <div class="modal-backdrop" id="previewModal">
    <div class="modal-content">
      <h2 style="margin:0;font-size:1.05rem;">完成囉！</h2>
      <p style="margin:6px 0 0;font-size:.8rem;color:#7a6e65;">已自動下載 4×6 JPG；手機也可以長按圖片直接儲存。</p>
      <img id="previewImage" alt="完成後的聖誕花圈 4x6 JPG 預覽" />
      <button type="button" class="btn-secondary" style="width:100%;" id="closeModalBtn">繼續編輯</button>
    </div>
  </div>
  <script>
    const WREATH_CANDIDATES = ["IMG_4330.PNG", "IMG_4330.png"];
    const WATERMARK_CANDIDATES = ["IMG_4350.png", "IMG_4350.PNG", "IMG_4354.PNG", "IMG_4354.png"];
    const DEFAULT_BACKGROUNDS = [
      { id:"bg1", name:"暖棕", candidates:["IMG_4346.JPG", "IMG_4346.jpg", "IMG_4346.jpeg"] },
      { id:"bg2", name:"橄欖綠", candidates:["IMG_4347.JPG", "IMG_4347.jpg", "IMG_4347.jpeg"] },
      { id:"bg3", name:"鐵鏽紅", candidates:["IMG_4348.JPG", "IMG_4348.jpg", "IMG_4348.jpeg"] },
      { id:"bg4", name:"奶油米", candidates:["IMG_4349.JPG", "IMG_4349.jpg", "IMG_4349.jpeg"] }
    ];
    const ORNAMENT_ASSETS = [
      { id:"o1", name:"紅蝴蝶結", candidates:["IMG_4331.PNG","IMG_4331.png"], baseScale:.34 },
      { id:"o2", name:"小鈴鐺", candidates:["IMG_4332.PNG","IMG_4332.png"], baseScale:.30 },
      { id:"o3", name:"紅果綠葉", candidates:["IMG_4333.PNG","IMG_4333.png"], baseScale:.32 },
      { id:"o4", name:"松果", candidates:["IMG_4334.PNG","IMG_4334.png"], baseScale:.32 },
      { id:"o5", name:"白果葉", candidates:["IMG_4335.PNG","IMG_4335.png"], baseScale:.32 },
      { id:"o6", name:"黃蝴蝶結", candidates:["IMG_4336.PNG","IMG_4336.png"], baseScale:.38 },
      { id:"o7", name:"黃圓球", candidates:["IMG_4337.PNG","IMG_4337.png"], baseScale:.28 },
      { id:"o8", name:"小星星", candidates:["IMG_4338.JPG","IMG_4338.jpg","IMG_4338.jpeg","IMG_4338.PNG"], baseScale:.28 },
      { id:"o9", name:"黃葉枝右", candidates:["IMG_4339.PNG","IMG_4339.png"], baseScale:.34 },
      { id:"o10", name:"黃葉枝左", candidates:["IMG_4340.PNG","IMG_4340.png"], baseScale:.34 },
      { id:"o11", name:"橡果", candidates:["IMG_4341.PNG","IMG_4341.png"], baseScale:.28 },
      { id:"o12", name:"聖誕白貓", candidates:["IMG_4342.PNG","IMG_4342.png"], baseScale:.34 },
      { id:"o13", name:"聖誕黑貓", candidates:["IMG_4343.PNG","IMG_4343.png"], baseScale:.34 },
      { id:"o14", name:"聖誕小狗", candidates:["IMG_4344.PNG","IMG_4344.png"], baseScale:.34 },
      { id:"o15", name:"草寫字", candidates:["merry_christmas.png","merry_christmas.PNG","IMG_4327.PNG"], baseScale:.56, darkPreview:true }
    ];
    const CANVAS_W = 1200, CANVAS_H = 1800;
    const canvas = document.getElementById("wreathCanvas"), ctx = canvas.getContext("2d");
    const ornamentListEl = document.getElementById("ornamentList"), bgGridEl = document.getElementById("bgGrid"), debugBox = document.getElementById("debugBox");
    const scaleSlider = document.getElementById("scaleSlider"), rotateSlider = document.getElementById("rotateSlider");
    const deleteBtn = document.getElementById("deleteBtn"), clearBtn = document.getElementById("clearBtn");
    const bgUploadInput = document.getElementById("bgUploadInput"), exportBtn = document.getElementById("exportBtn");
    const previewModal = document.getElementById("previewModal"), previewImage = document.getElementById("previewImage"), closeModalBtn = document.getElementById("closeModalBtn");
    let bgImage = null, isCustomBg = false, wreathImage = null, watermarkImage = null;
    const loadedOrnaments = {}, resolvedBgSrc = {}, missingFiles = [];
    let placedItems = [], selectedIndex = -1, isDragging = false, dragOffsetX = 0, dragOffsetY = 0;

    function loadSingle(src, useCors = false) {
      return new Promise((res, rej) => {
        const img = new Image();
        if (useCors) img.crossOrigin = "anonymous";
        img.onload = () => res(img);
        img.onerror = () => rej(new Error(src));
        img.src = src;
      });
    }
    async function loadFromCandidates(candidates, label) {
      for (const src of candidates) {
        try { return await loadSingle(src, false); } catch (_) {}
      }
      missingFiles.push(`${label}（試過：${candidates.join(" / ")}）`);
      return null;
    }
    function removeWhiteBackground(img, threshold = 248, skipWhiteRemoval = false) {
      const off = document.createElement("canvas"); off.width = img.naturalWidth; off.height = img.naturalHeight;
      const octx = off.getContext("2d"); octx.drawImage(img, 0, 0);
      if (skipWhiteRemoval) return off;
      try {
        const data = octx.getImageData(0, 0, off.width, off.height), d = data.data;
        for (let i = 0; i < d.length; i += 4) if (d[i+3] && d[i] >= threshold && d[i+1] >= threshold && d[i+2] >= threshold) d[i+3] = 0;
        octx.putImageData(data, 0, 0);
      } catch (_) {}
      return off;
    }
    function drawCoverImage(tctx, img, tw, th) {
      const ir = img.width / img.height, tr = tw / th;
      let w = ir > tr ? th * ir : tw, h = ir > tr ? th : tw / ir;
      tctx.drawImage(img, (tw - w) / 2, (th - h) / 2, w, h);
    }
    function getItemSize(item) {
      const asset = loadedOrnaments[item.assetId], base = CANVAS_W * asset.baseScale, r = asset.canvas.width / asset.canvas.height;
      return r >= 1 ? { w: base * item.scale, h: (base * item.scale) / r } : { h: base * item.scale, w: (base * item.scale) * r };
    }
    function render(showSelection = true) {
      ctx.clearRect(0, 0, CANVAS_W, CANVAS_H);
      ctx.fillStyle = "#efe7d8"; ctx.fillRect(0, 0, CANVAS_W, CANVAS_H);
      if (bgImage) drawCoverImage(ctx, bgImage, CANVAS_W, CANVAS_H);
      if (wreathImage) {
        const w = CANVAS_W * .96, h = w / (wreathImage.width / wreathImage.height);
        ctx.drawImage(wreathImage, (CANVAS_W - w) / 2, CANVAS_H * .48 - h / 2, w, h);
      }
      placedItems.forEach((item, i) => {
        const asset = loadedOrnaments[item.assetId]; if (!asset) return;
        const { w, h } = getItemSize(item);
        ctx.save(); ctx.translate(item.x, item.y); ctx.rotate(item.rotation * Math.PI / 180);
        ctx.drawImage(asset.canvas, -w / 2, -h / 2, w, h);
        if (showSelection && i === selectedIndex) {
          ctx.strokeStyle = "rgba(62,43,32,.78)"; ctx.lineWidth = 4; ctx.setLineDash([12,8]);
          ctx.strokeRect(-w / 2, -h / 2, w, h); ctx.setLineDash([]);
        }
        ctx.restore();
      });
      if (isCustomBg && watermarkImage) drawCoverImage(ctx, watermarkImage, CANVAS_W, CANVAS_H);
    }
    function syncControls() {
      const ok = selectedIndex >= 0 && selectedIndex < placedItems.length;
      scaleSlider.disabled = rotateSlider.disabled = deleteBtn.disabled = !ok;
      if (ok) { scaleSlider.value = placedItems[selectedIndex].scale; rotateSlider.value = placedItems[selectedIndex].rotation; }
    }
    const getPoint = (e) => { const r = canvas.getBoundingClientRect(); return { x:(e.clientX-r.left)*(CANVAS_W/r.width), y:(e.clientY-r.top)*(CANVAS_H/r.height) }; };
    function hitTest(px, py) {
      for (let i = placedItems.length - 1; i >= 0; i--) {
        const it = placedItems[i], { w, h } = getItemSize(it), rad = -it.rotation * Math.PI / 180, dx = px - it.x, dy = py - it.y;
        if (Math.abs(dx*Math.cos(rad)-dy*Math.sin(rad)) <= w*.38 && Math.abs(dx*Math.sin(rad)+dy*Math.cos(rad)) <= h*.38) return i;
      }
      return -1;
    }
    canvas.addEventListener("pointerdown", (e) => {
      const pt = getPoint(e), hit = hitTest(pt.x, pt.y); selectedIndex = hit;
      if (hit >= 0) {
        isDragging = true; const it = placedItems.splice(hit, 1)[0]; placedItems.push(it); selectedIndex = placedItems.length - 1;
        dragOffsetX = pt.x - it.x; dragOffsetY = pt.y - it.y; canvas.setPointerCapture(e.pointerId);
      }
      syncControls(); render(true);
    });
    canvas.addEventListener("pointermove", (e) => { if (!isDragging || selectedIndex < 0) return; const pt = getPoint(e); placedItems[selectedIndex].x = pt.x - dragOffsetX; placedItems[selectedIndex].y = pt.y - dragOffsetY; render(true); });
    canvas.addEventListener("pointerup", (e) => { if (isDragging) { isDragging = false; canvas.releasePointerCapture(e.pointerId); } });
    scaleSlider.addEventListener("input", () => { if (selectedIndex >= 0) { placedItems[selectedIndex].scale = parseFloat(scaleSlider.value); render(true); } });
    rotateSlider.addEventListener("input", () => { if (selectedIndex >= 0) { placedItems[selectedIndex].rotation = parseFloat(rotateSlider.value); render(true); } });
    deleteBtn.addEventListener("click", () => { if (selectedIndex >= 0) { placedItems.splice(selectedIndex, 1); selectedIndex = -1; syncControls(); render(true); } });
    clearBtn.addEventListener("click", () => { placedItems = []; selectedIndex = -1; syncControls(); render(true); });
    bgUploadInput.addEventListener("change", (e) => {
      const f = e.target.files[0]; if (!f) return;
      const r = new FileReader();
      r.onload = async (ev) => { bgImage = await loadSingle(ev.target.result, false); isCustomBg = true; document.querySelectorAll(".bg-thumb").forEach(el => el.classList.remove("active")); render(true); };
      r.readAsDataURL(f); bgUploadInput.value = "";
    });
    function addOrnament(assetId) {
      placedItems.push({ assetId, x: CANVAS_W/2 + (assetId==="o15"?0:(Math.random()-.5)*160), y: CANVAS_H*.48 + (assetId==="o15"?0:(Math.random()-.5)*160), scale:1, rotation:assetId==="o15"?0:Math.round((Math.random()-.5)*18) });
      selectedIndex = placedItems.length - 1; syncControls(); render(true);
    }
    exportBtn.addEventListener("click", () => {
      render(false);
      try {
        const url = canvas.toDataURL("image/jpeg", .92);
        previewImage.src = url; previewModal.classList.add("open");
        const a = document.createElement("a"); a.download = "christmas-wreath-4x6.jpg"; a.href = url; a.click();
      } catch (_) {
        alert("目前瀏覽器限制直接匯出整張圖，可改用螢幕截圖保存。");
      }
      render(true);
    });
    closeModalBtn.addEventListener("click", () => previewModal.classList.remove("open"));
    previewModal.addEventListener("click", (e) => { if (e.target === previewModal) previewModal.classList.remove("open"); });
    async function init() {
      for (const bg of DEFAULT_BACKGROUNDS) {
        const img = await loadFromCandidates(bg.candidates, `背景-${bg.name}`);
        if (img) resolvedBgSrc[bg.id] = img;
      }
      DEFAULT_BACKGROUNDS.forEach((bg, idx) => {
        const btn = document.createElement("button"); btn.type = "button"; btn.className = "bg-thumb" + (idx===0?" active":""); btn.title = bg.name;
        const chosenSrc = resolvedBgSrc[bg.id]?.currentSrc || bg.candidates[0];
        btn.innerHTML = `<img src="${chosenSrc}" alt="${bg.name}" />`;
        btn.addEventListener("click", () => {
          if (!resolvedBgSrc[bg.id]) return;
          bgImage = resolvedBgSrc[bg.id]; isCustomBg = false;
          document.querySelectorAll(".bg-thumb").forEach(el => el.classList.remove("active"));
          btn.classList.add("active"); render(true);
        });
        bgGridEl.appendChild(btn);
      });
      bgImage = resolvedBgSrc.bg1 || null;
      const wreathRaw = await loadFromCandidates(WREATH_CANDIDATES, "花圈");
      if (wreathRaw) wreathImage = removeWhiteBackground(wreathRaw);
      watermarkImage = await loadFromCandidates(WATERMARK_CANDIDATES, "浮水印");
      for (const item of ORNAMENT_ASSETS) {
        const raw = await loadFromCandidates(item.candidates, `吊飾-${item.name}`);
        if (!raw) continue;
        const clean = removeWhiteBackground(raw, 248, Boolean(item.darkPreview));
        loadedOrnaments[item.id] = { ...item, canvas: clean };
        const btn = document.createElement("button"); btn.type = "button"; btn.className = "ornament-btn" + (item.darkPreview?" dark-preview":"");
        let thumbSrc = item.candidates[0];
        try { thumbSrc = clean.toDataURL("image/png"); } catch (_) {}
        btn.innerHTML = `<img src="${thumbSrc}" alt="${item.name}" /><span>${item.name}</span>`;
        btn.addEventListener("click", () => addOrnament(item.id));
        ornamentListEl.appendChild(btn);
      }
      if (missingFiles.length) {
        debugBox.style.display = "block";
        debugBox.innerHTML = "<strong>找不到以下圖檔（已跳過不影響其他功能）：</strong><br>" + missingFiles.join("<br>");
      }
      render(true);
    }
    init();
  </script>
</body>
</html>
