<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<meta name="theme-color" content="#0b0f17">
<title>BTX28 Chart AI — V0.2</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#090d14;color:#f5f7fb;font-family:Arial,sans-serif}
main{max-width:720px;margin:auto;padding:22px 18px 40px}.brand{font-size:28px;font-weight:900;margin:8px 0}.sub{color:#9aa8ba;margin-bottom:20px}
.card{background:#121925;border:1px solid #283446;border-radius:20px;padding:18px;margin:14px 0}
.upload{display:block;border:2px dashed #71819a;border-radius:16px;padding:28px 14px;text-align:center;cursor:pointer}
.upload:active{transform:scale(.99)}.icon{font-size:44px}.upload b{display:block;font-size:18px;margin:10px 0}.hint{color:#9aa8ba;line-height:1.5}
input[type=file]{position:absolute;width:1px;height:1px;opacity:0}
.preview{width:100%;max-height:430px;object-fit:contain;border-radius:14px;margin-top:15px;display:none;background:#06080c}
.btn{width:100%;border:0;border-radius:13px;padding:16px;margin-top:14px;font-size:16px;font-weight:900;background:#eef2f7;color:#10151e}.btn:disabled{opacity:.4}
.smallbtn{width:100%;border:1px solid #3b485c;background:#182131;color:#eef2f7;border-radius:12px;padding:13px;margin-top:10px;font-weight:700}
.result{display:none}.bias{font-size:32px;font-weight:900;margin:8px 0}.muted{color:#9aa8ba;line-height:1.55}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.box{background:#0d131e;border-radius:12px;padding:13px}.label{color:#8997aa;font-size:11px}.value{font-size:17px;font-weight:800;margin-top:5px}
.tag{display:inline-block;background:#202b3b;padding:6px 9px;border-radius:8px;font-size:12px;margin:3px}
.warn{font-size:12px;color:#9aa8ba;margin-top:14px}
footer{text-align:center;color:#657287;font-size:12px;margin-top:25px}
</style>
</head>
<body>
<main>
<div class="brand">BTX28 CHART AI 📈</div>
<div class="sub">Chart-analysis assistant — V0.2 mobile prototype</div>

<section class="card">
<label class="upload" for="chartFile">
<div class="icon">📸</div>
<b>Tap here to upload your chart</b>
<div class="hint">Choose a TradingView screenshot from Gallery / Files.<br>On Android, select an image after tapping.</div>
</label>
<input id="chartFile" type="file" accept="image/*" capture="environment">

<img id="preview" class="preview" alt="Chart preview">

<button id="cameraBtn" class="smallbtn" type="button">📷 Take chart photo</button>
<button id="analyzeBtn" class="btn" type="button" disabled>🤖 ANALYZE CHART</button>
<div id="status" class="hint" style="margin-top:10px;text-align:center"></div>
</section>

<section id="result" class="card result">
<div class="label">PROTOTYPE RESULT</div>
<div class="bias">NO TRADE</div>
<p class="muted">V0.2 is the interface only. The real AI vision engine will be connected next.</p>
<div class="grid">
<div class="box"><div class="label">SETUP STRENGTH</div><div class="value">— / 100</div></div>
<div class="box"><div class="label">TIME HORIZON</div><div class="value">5–10 min</div></div>
<div class="box"><div class="label">ENTRY</div><div class="value">Waiting for AI</div></div>
<div class="box"><div class="label">INVALIDATION</div><div class="value">Waiting for AI</div></div>
</div>
<p><b>AI checks we will add:</b></p>
<span class="tag">Structure</span><span class="tag">BOS / CHoCH</span><span class="tag">Liquidity</span><span class="tag">FVG</span><span class="tag">Order Block</span><span class="tag">Supply / Demand</span>
<div class="warn">⚠️ The final system will give a probability-based bias, not a guaranteed prediction.</div>
</section>

<footer>BTX28 Chart AI • V0.2</footer>
</main>

<script>
const file=document.getElementById('chartFile');
const preview=document.getElementById('preview');
const analyze=document.getElementById('analyzeBtn');
const result=document.getElementById('result');
const status=document.getElementById('status');
const cameraBtn=document.getElementById('cameraBtn');

function loadImage(f){
 if(!f || !f.type.startsWith('image/')){status.textContent='Please choose an image file.';return;}
 const url=URL.createObjectURL(f);
 preview.src=url; preview.style.display='block'; analyze.disabled=false;
 status.textContent='✅ Chart uploaded. You can analyze it.';
}
file.addEventListener('change',()=>loadImage(file.files[0]));

cameraBtn.addEventListener('click',()=>{
 file.setAttribute('capture','environment');
 file.click();
});

analyze.addEventListener('click',()=>{
 result.style.display='block';
 result.scrollIntoView({behavior:'smooth',block:'start'});
 status.textContent='Prototype analysis displayed.';
});
</script>
</body>
</html>
