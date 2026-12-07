[测试网站.html](https://github.com/user-attachments/files/35970180/default.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>测试下载专用网站（阿也）（阿也）（阿也）（阿也）（阿也）</title>
<style>
  :root{
    --bg:#0b1020;
    --card:rgba(255,255,255,.06);
    --line:rgba(255,255,255,.12);
    --text:#e8ecf5;
    --sub:#8b96ad;
    --brand:#4f8cff;
    --brand2:#8b5cf6;
  }
  *{box-sizing:border-box;margin:0;padding:0;}
  body{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif;
    color:var(--text);
    background:
      radial-gradient(900px 600px at 15% -10%, rgba(79,140,255,.28), transparent 60%),
      radial-gradient(800px 600px at 100% 100%, rgba(139,92,246,.25), transparent 60%),
      var(--bg);
  }
  .wrap{width:100%;max-width:720px;}
  .card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:20px;
    padding:40px 32px;
    backdrop-filter:blur(14px);
    -webkit-backdrop-filter:blur(14px);
    box-shadow:0 24px 70px rgba(0,0,0,.45);
    text-align:center;
  }
  h1{
    font-size:clamp(26px,5vw,40px);
    font-weight:800;
    letter-spacing:.5px;
    line-height:1.3;
    background:linear-gradient(90deg,#fff,#a8c4ff 45%,#c9b3ff);
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .sub{
    margin-top:14px;
    font-size:14px;
    line-height:1.8;
    color:var(--sub);
  }
  .grid{
    margin-top:32px;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
    gap:12px;
  }
  .btn{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:4px;
    padding:16px 10px;
    border-radius:14px;
    border:1px solid var(--line);
    background:rgba(255,255,255,.04);
    color:var(--text);
    font-size:14px;
    font-weight:600;
    cursor:pointer;
    transition:.22s ease;
    font-family:inherit;
  }
  .btn span{font-size:11px;font-weight:400;color:var(--sub);}
  .btn:hover{
    transform:translateY(-3px);
    border-color:rgba(79,140,255,.7);
    background:rgba(79,140,255,.14);
    box-shadow:0 12px 28px rgba(79,140,255,.22);
  }
  .btn:active{transform:translateY(0) scale(.98);}
  .status{
    margin-top:26px;
    min-height:22px;
    font-size:13px;
    color:var(--sub);
    transition:.25s;
  }
  .status.ok{color:#4ade80;}
  .status.err{color:#f87171;}
  footer{
    margin-top:28px;
    font-size:12px;
    color:rgba(139,150,173,.7);
  }
</style>
</head>
<body>

<div class="wrap">
  <div class="card">
    <h1>测试下载专用网站（阿也）（阿也）（阿也）（阿也）</h1>
    <p class="sub">仅用于下载功能测试，所有文件均在本地即时生成，不上传、不存储。</p>

    <div class="grid" id="grid">
      <button class="btn" data-type="txt"  data-size="1">1 KB 文本<span>text/plain</span></button>
      <button class="btn" data-type="txt"  data-size="1024">1 MB 文本<span>text/plain</span></button>
      <button class="btn" data-type="json" data-size="0">JSON 文件<span>application/json</span></button>
      <button class="btn" data-type="csv"  data-size="0">CSV 表格<span>text/csv</span></button>
      <button class="btn" data-type="bin"  data-size="5">5 MB 二进制<span>application/octet-stream</span></button>
      <button class="btn" data-type="bin"  data-size="20">20 MB 二进制<span>application/octet-stream</span></button>
    </div>

    <div class="status" id="status">请选择上方任意文件开始测试下载</div>

    <footer>Generated locally in your browser</footer>
  </div>
</div>

<script>
(function () {
  const statusEl = document.getElementById('status');

  const setStatus = (msg, cls) => {
    statusEl.textContent = msg;
    statusEl.className = 'status' + (cls ? ' ' + cls : '');
  };

  const pad = n => String(n).padStart(2, '0');
  const stamp = () => {
    const d = new Date();
    return `${d.getFullYear()}${pad(d.getMonth() + 1)}${pad(d.getDate())}_${pad(d.getHours())}${pad(d.getMinutes())}${pad(d.getSeconds())}`;
  };

  /* ---------- 生成内容 ---------- */
  const builders = {
    txt(sizeKB) {
      const line = 'This is a test line generated for download testing purposes. 测试下载内容。\n';
      const target = sizeKB * 1024;
      let out = '';
      while (out.length < target) out += line;
      return {
        name: `test_${sizeKB}KB_${stamp()}.txt`,
        mime: 'text/plain;charset=utf-8',
        data: out.slice(0, target)
      };
    },

    json() {
      const obj = {
        site: '测试下载专用网站（阿也）（阿也）（阿也）（阿也）',
        purpose: 'download-test',
        generatedAt: new Date().toISOString(),
        sample: {
          id: 10086,
          name: 'Test User',
          tags: ['download', 'test', 'demo'],
          enabled: true,
          score: 99.5
        },
        list: Array.from({ length: 50 }, (_, i) => ({
          index: i + 1,
          value: Math.round(Math.random() * 10000)
        }))
      };
      return {
        name: `test_${stamp()}.json`,
        mime: 'application/json;charset=utf-8',
        data: JSON.stringify(obj, null, 2)
      };
    },

    csv() {
      let rows = 'id,name,category,price,stock\n';
      for (let i = 1; i <= 500; i++) {
        rows += `${i},测试商品_${i},分类${(i % 10) + 1},${(Math.random() * 999).toFixed(2)},${Math.floor(Math.random() * 500)}\n`;
      }
      return {
        name: `test_${stamp()}.csv`,
        mime: 'text/csv;charset=utf-8',
        data: '\uFEFF' + rows   // BOM 让 Excel 正常识别中文
      };
    },

    bin(sizeMB) {
      const bytes = sizeMB * 1024 * 1024;
      const chunk = new Uint8Array(1024 * 1024);
      for (let i = 0; i < chunk.length; i++) chunk[i] = Math.floor(Math.random() * 256);

      const parts = [];
      let left = bytes;
      while (left > 0) {
        const n = Math.min(left, chunk.length);
        parts.push(n === chunk.length ? chunk : chunk.slice(0, n));
        left -= n;
      }
      return {
        name: `test_${sizeMB}MB_${stamp()}.bin`,
        mime: 'application/octet-stream',
        data: new Blob(parts, { type: 'application/octet-stream' })
      };
    }
  };

  /* ---------- 触发下载 ---------- */
  function download(file) {
    const blob = file.data instanceof Blob
      ? file.data
      : new Blob([file.data], { type: file.mime });

    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = file.name;
    a.style.display = 'none';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);

    // 延迟释放，兼容部分浏览器
    setTimeout(() => URL.revokeObjectURL(url), 3000);

    const kb = (blob.size / 1024).toFixed(blob.size > 1048576 ? 0 : 1);
    setStatus(`✅ 已开始下载：${file.name}（约 ${kb} KB）`, 'ok');
  }

  /* ---------- 事件绑定 ---------- */
  document.getElementById('grid').addEventListener('click', function (e) {
    const btn = e.target.closest('.btn');
    if (!btn) return;

    const type = btn.dataset.type;
    const size = Number(btn.dataset.size) || 0;

    try {
      btn.disabled = true;
      setStatus('正在生成测试文件，请稍候…');

      // 让浏览器有机会先渲染状态文字
      setTimeout(() => {
        const file = builders[type](size);
        download(file);
        btn.disabled = false;
      }, 30);
    } catch (err) {
      btn.disabled = false;
      setStatus('❌ 生成失败：' + err.message, 'err');
    }
  });
})();
</script>
</body>
</html># -WW-llllly-.github.io
