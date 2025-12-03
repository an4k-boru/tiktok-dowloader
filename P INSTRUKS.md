# tiktok-dowloader
hanya tes aja

<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Uploader / hanya tes purpose only</title>
  <style>
    body { font-family: system-ui, Arial; max-width:800px; margin:24px auto; padding:0 12px; }
    .card { border:1px solid #eee; padding:16px; border-radius:12px; box-shadow: 0 6px 18px rgba(0,0,0,0.03); }
    input[type=file]{ display:block; margin:12px 0; }
    button{ padding:8px 12px; border-radius:8px; cursor:pointer; }
    ul{ padding-left:18px; }
    li{ margin-bottom:8px; }
    .small{ font-size:0.9rem; color:#555; }
  </style>
</head>
<body>
  <h1>Uploader / Downloader (sekali lagi ini hanya personal only)</h1>

  <div class="card">
    <form id="uploadForm">
      <label>Pilih file video (ini hrus punya hak, mau gk mau) :</label>
      <input type="file" id="fileInput" name="video" accept="video/*" required />
      <div>
        <button type="submit">Unggah</button>
      </div>
    </form>
    <div id="uploadResult" class="small" style="margin-top:12px"></div>
  </div>

  <h2 style="margin-top:18px">File yang tersedia</h2>
  <div class="card">
    <div id="filesList">tunggu yaa…</div>
  </div>

<script>
async function listFiles(){
  const el = document.getElementById('filesList');
  try {
    const r = await fetch('/files');
    const files = await r.json();
    if (files.length === 0) { el.innerHTML = '<div class="small">Belum ada file.</div>'; return; }
    const ul = document.createElement('ul');
    files.forEach(f=>{
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.href = '/download/' + encodeURIComponent(f.filename);
      a.textContent = f.filename;
      a.setAttribute('download', f.filename);
      li.appendChild(a);
      const meta = document.createElement('div');
      meta.className = 'small';
      meta.textContent = `(${(f.size/1024).toFixed(1)} KB)`;
      li.appendChild(meta);
      ul.appendChild(li);
    });
    el.innerHTML = '';
    el.appendChild(ul);
  } catch (e) {
    el.innerHTML = '<div class="small">Gagal memuat file.</div>';
  }
}

document.getElementById('uploadForm').addEventListener('submit', async (ev)=>{
  ev.preventDefault();
  const input = document.getElementById('fileInput');
  if (!input.files.length) return alert('Pilih file terlebih dahulu.');
  const form = new FormData();
  form.append('video', input.files[0]);
  document.getElementById('uploadResult').textContent = 'Mengunggah…';
  try {
    const res = await fetch('/upload', { method: 'POST', body: form });
    const json = await res.json();
    if (res.ok) {
      document.getElementById('uploadResult').innerHTML = `Berhasil! <a href="${json.url}" download>Unduh ${json.originalname}</a>`;
      listFiles();
    } else {
      document.getElementById('uploadResult').textContent = 'Upload gagal: ' + (json.error || res.statusText);
    }
  } catch (err) {
    document.getElementById('uploadResult').textContent = ' maaf ya kalo ada salah bagian sini, biasanya ngestuck 🙏.';
  }
});

listFiles();
</script>
</body>
</html>

// server.js
const express = require('express');
const multer  = require('multer');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;

const UPLOAD_DIR = path.join(__dirname, 'uploads');
if (!fs.existsSync(UPLOAD_DIR)) fs.mkdirSync(UPLOAD_DIR);

// konfigurasi multer (simpan file ke folder uploads)
const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, UPLOAD_DIR),
  filename: (req, file, cb) => {
    // beri nama unik: timestamp + original name (hindari overwrite)
    const safeName = Date.now() + '-' + file.originalname.replace(/\s+/g, '_');
    cb(null, safeName);
  }
});
const upload = multer({ storage });

// serve file statis frontend
app.use(express.static(path.join(__dirname, 'public')));

// endpoint upload (untuk file yang pengguna punya haknya)
app.post('/upload', upload.single('video'), (req, res) => {
  if (!req.file) return res.status(400).json({ error: 'No file uploaded' });
  res.json({
    filename: req.file.filename,
    originalname: req.file.originalname,
    url: `/download/${encodeURIComponent(req.file.filename)}`
  });
});

// daftar file yang tersedia
app.get('/files', (req, res) => {
  fs.readdir(UPLOAD_DIR, (err, files) => {
    if (err) return res.status(500).json({ error: 'Unable to list files' });
    // kirim nama file dan ukuran
    const list = files.map(f => {
      const stat = fs.statSync(path.join(UPLOAD_DIR, f));
      return { filename: f, size: stat.size };
    });
    res.json(list);
  });
});

// endpoint download
app.get('/download/:filename', (req, res) => {
  const filename = req.params.filename;
  const filePath = path.join(UPLOAD_DIR, filename);
  if (!fs.existsSync(filePath)) return res.status(404).send('File not found');
  res.download(filePath);
});

app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
