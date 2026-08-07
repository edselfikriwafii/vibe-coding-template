---
name: architecture-view
description: Use when the user wants to see the project architecture or data structure as an interactive visual page. Triggers on "architecture view", "/architecture-view", "lihat struktur app", "lihat struktur data", "tampilkan arsitektur", "render architecture". Generates a self-contained, double-clickable docs/architecture.html from docs/architecture.md (rendered Mermaid diagrams, sidebar navigation, click-to-zoom, collapsible sections) without any build step or server.
---

# Architecture View

Tujuan: mengubah docs/architecture.md (markdown + Mermaid, sumber kebenaran yang dirawat AI) menjadi
halaman HTML interaktif yang bisa dibuka langsung di browser dengan double-click (tanpa server, tanpa
build). Untuk user awam: diagram alur dan struktur data tampil sebagai gambar yang bisa di-zoom dan
dinavigasi, bukan kode mentah.

## Prinsip (kenapa begini)
- docs/architecture.md TETAP sumber kebenaran. Skill ini tidak pernah mengedit .md, hanya membacanya.
- docs/architecture.html adalah turunan DISPOSABLE: digenerate ulang utuh tiap skill dipanggil, dan
  di-gitignore. Karena di-generate wholesale (tidak pernah diedit tangan), tidak ada drift dan tidak
  ada beban perawatan per-step.
- Self-contained: isi markdown ditanam inline di file, Mermaid + marked diambil dari CDN. Tidak butuh
  server lokal, jadi aman dari blokir CORS file:// saat user cuma double-click filenya.

## Langkah
1. Baca docs/architecture.md. Jika belum ada, beri tahu user file itu dibuat di Step 1 dan berhenti.
2. Tulis docs/architecture.html PERSIS dari template di bawah. Ganti `__ARCHITECTURE_MD__` (di dalam
   `<script id="src" type="text/markdown">`) dengan ISI MENTAH architecture.md apa adanya. Jangan ubah
   bagian lain dari template.
3. Pastikan docs/architecture.html sudah ada di .gitignore. Bila belum, tambahkan satu baris.
4. Beri tahu user dalam 2-3 kalimat: buka docs/architecture.html dengan double-click di file explorer
   (langsung tampil sebagai gambar di browser). Sebutkan fitur interaktifnya: klik judul section untuk
   melipat/membuka, klik diagram untuk zoom, sidebar kiri untuk navigasi cepat.

Regenerate kapan saja architecture.md berubah dan user ingin melihat versi terbaru. Tidak perlu
diregenerate otomatis tiap step (boros) - cukup saat user minta melihat.

## Template docs/architecture.html
```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Arsitektur Aplikasi</title>
<style>
  :root{
    --bg:#f7f8fa; --surface:#ffffff; --text:#1e2430; --muted:#5b6472;
    --border:#e3e7ee; --accent:#2f6df6; --accent-soft:#eaf1ff;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;line-height:1.65;display:flex;min-height:100vh}
  #toc{width:280px;flex:0 0 280px;background:var(--surface);border-right:1px solid var(--border);padding:24px 18px;position:sticky;top:0;height:100vh;overflow-y:auto}
  #toc .title{font-size:13px;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);margin-bottom:14px}
  #toc a{display:block;color:var(--muted);text-decoration:none;font-size:14px;padding:5px 10px;border-radius:6px;border-left:2px solid transparent}
  #toc a.lvl-3{padding-left:22px;font-size:13px}
  #toc a:hover{background:var(--bg);color:var(--text)}
  #toc a.active{color:var(--accent);background:var(--accent-soft);border-left-color:var(--accent)}
  main{flex:1;max-width:900px;margin:0 auto;padding:40px 48px 120px}
  #content h1{font-size:30px;margin:0 0 8px}
  .doc-section{border-bottom:1px solid var(--border);padding:10px 0}
  .doc-section > h2{font-size:22px;margin:18px 0 12px;cursor:pointer;display:flex;align-items:center;gap:10px}
  .doc-section > h2::before{content:"\25BE";color:var(--accent);font-size:14px;transition:transform .15s}
  .doc-section.collapsed > h2::before{transform:rotate(-90deg)}
  .doc-section.collapsed > *:not(h2){display:none}
  #content h3{font-size:17px;margin:18px 0 8px}
  #content p{margin:10px 0}
  #content ul,#content ol{margin:10px 0 10px 22px}
  #content code{background:#eef1f6;border:1px solid var(--border);border-radius:4px;padding:1px 5px;font-size:.9em;font-family:ui-monospace,Menlo,monospace}
  #content pre{background:#0f1729;color:#e6edf7;border-radius:8px;padding:14px 16px;overflow-x:auto;margin:12px 0}
  #content pre code{background:none;border:none;color:inherit;padding:0}
  #content table{border-collapse:collapse;width:100%;margin:12px 0}
  #content th,#content td{border:1px solid var(--border);padding:8px 12px;text-align:left;font-size:14px}
  #content th{background:var(--bg)}
  .mermaid{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:18px;margin:16px 0;text-align:center;cursor:zoom-in;overflow-x:auto}
  .mermaid svg{max-width:100%;height:auto}
  #zoom{display:none;position:fixed;inset:0;background:rgba(15,23,41,.85);z-index:50;padding:32px;cursor:zoom-out;align-items:center;justify-content:center}
  #zoom.open{display:flex}
  #zoom .stage{background:#fff;border-radius:10px;padding:20px;max-width:95vw;max-height:92vh;overflow:auto}
  #toggle{display:none;position:fixed;top:14px;left:14px;z-index:40;background:var(--accent);color:#fff;border:none;border-radius:8px;padding:8px 12px;font-size:14px;cursor:pointer}
  @media(max-width:880px){
    #toc{position:fixed;left:0;top:0;z-index:45;transform:translateX(-100%);transition:transform .2s}
    #toc.open{transform:translateX(0)}
    #toggle{display:block}
    main{padding:64px 20px 100px}
  }
</style>
</head>
<body>
<button id="toggle">Menu</button>
<nav id="toc"><div class="title">Navigasi</div></nav>
<main><div id="content"></div></main>
<div id="zoom"><div class="stage"></div></div>

<script type="module">
import { marked } from 'https://cdn.jsdelivr.net/npm/marked@12/lib/marked.esm.js';
import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
mermaid.initialize({ startOnLoad:false, theme:'neutral', securityLevel:'loose' });

const md = document.getElementById('src').textContent;
const content = document.getElementById('content');
content.innerHTML = marked.parse(md);

// Ubah blok ```mermaid hasil render marked menjadi <div class="mermaid"> agar bisa digambar Mermaid.
content.querySelectorAll('code.language-mermaid').forEach(code=>{
  const div=document.createElement('div');
  div.className='mermaid';
  div.textContent=code.textContent;
  code.closest('pre').replaceWith(div);
});

// Kelompokkan tiap H2 + isinya jadi satu section agar bisa dilipat saat judulnya diklik.
let current=null;
[...content.childNodes].forEach(node=>{
  if(node.nodeType===1 && node.tagName==='H2'){
    current=document.createElement('section');
    current.className='doc-section';
    content.insertBefore(current,node);
    current.appendChild(node);
  } else if(current){
    current.appendChild(node);
  }
});
content.querySelectorAll('.doc-section > h2').forEach(h2=>{
  h2.addEventListener('click',()=>h2.parentElement.classList.toggle('collapsed'));
});

// Gambar semua diagram, lalu pasang klik-untuk-zoom.
await mermaid.run({ querySelector:'.mermaid' });
const zoom=document.getElementById('zoom');
const stage=zoom.querySelector('.stage');
content.querySelectorAll('.mermaid').forEach(box=>{
  box.addEventListener('click',()=>{
    const svg=box.querySelector('svg');
    if(!svg) return;
    stage.innerHTML='';
    stage.appendChild(svg.cloneNode(true));
    zoom.classList.add('open');
  });
});
zoom.addEventListener('click',()=>zoom.classList.remove('open'));

// Bangun sidebar dari semua heading, lalu sorot heading yang sedang terlihat saat scroll.
const toc=document.getElementById('toc');
let i=0;
content.querySelectorAll('h1,h2,h3').forEach(h=>{
  if(!h.id) h.id='h'+(i++);
  const a=document.createElement('a');
  a.href='#'+h.id;
  a.textContent=h.textContent;
  a.className='lvl-'+h.tagName[1];
  toc.appendChild(a);
});
const links=[...toc.querySelectorAll('a')];
const map=new Map(links.map(a=>[a.getAttribute('href').slice(1),a]));
const obs=new IntersectionObserver(es=>{
  es.forEach(e=>{ if(e.isIntersecting){
    links.forEach(l=>l.classList.remove('active'));
    map.get(e.target.id)?.classList.add('active');
  }});
},{rootMargin:'-10% 0px -80% 0px'});
content.querySelectorAll('h1,h2,h3').forEach(h=>obs.observe(h));

const toggle=document.getElementById('toggle');
toggle.addEventListener('click',()=>toc.classList.toggle('open'));
toc.addEventListener('click',e=>{ if(e.target.tagName==='A') toc.classList.remove('open'); });
</script>

<script id="src" type="text/markdown">
__ARCHITECTURE_MD__
</script>
</body>
</html>
```
