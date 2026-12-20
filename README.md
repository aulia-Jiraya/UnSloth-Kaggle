# UnSloth-Kaggle
alat untuk menggunakan kaggle sehingga bisa di akses lewat "Coding-agent harness" lewat Unsloth.

------------
# 🎮 Unsloth Studio Control Panel

> Launcher satu-cell untuk menjalankan [Unsloth Studio](https://unsloth.ai) di **Kaggle Jupyter** dengan akses publik via Cloudflare Quick Tunnel.

---

## ✨ Fitur

| Fitur | Keterangan |
|-------|------------|
| 🚀 **One-Click Start** | Tombol Start mengotomatiskan: cek GPU → install → jalankan server → buat tunnel |
| 🌐 **Akses Publik** | Otomatis membuat URL publik via Cloudflare Quick Tunnel |
| 🔑 **Bootstrap Password** | Otomatis membaca & menampilkan password login |
| 🛑 **Clean Stop** | Tombol Stop untuk menghentikan semua proses dengan rapi |
| ⚙️ **Centralized Config** | Semua parameter (port, timeout, path) di satu tempat |
| 📋 **Health Check** | Loop deteksi kesiapan server sebelum tunnel diaktifkan |
| 🐛 **Error Logging** | Log tersimpan di `/tmp/studio.log`, ditampilkan otomatis saat crash |

---

## 📋 Prasyarat

- **Platform**: [Kaggle Notebook](https://www.kaggle.com/code) (bukan Jupyter lokal)
- **GPU**: T4 x2 (aktifkan di **Settings → GPU**)
- **Internet**: Aktifkan toggle **Internet** di Settings Kaggle
- **Runtime**: Python 3.10+ (default Kaggle)

---

## 🚀 Cara Pakai

### 1. Buat Notebook di Kaggle

1. Buka [kaggle.com](https://kaggle.com) → **Create → Notebook --> Import Noteboook**
arahkan ke Repo github ini.
2. Di **Settings**, aktifkan:
   - ✅ **GPU** → T4 x2
   - ✅ **Internet** → ON

### 2. Paste Kode

Copy seluruh isi file `main.py` (atau `launcher.py`) dari repository ini ke **satu cell** notebook.

### 3. Run & Start

```
Klik "Run" → Tunggu dashboard muncul → Klik "🚀 Start Studio"
```

### 4. Akses Studio

Setelah proses selesai, dashboard akan menampilkan:

- **Public URL** → klik untuk membuka Unsloth Studio di browser
- **Login Password** → paste ke field *"Current Password"* saat login

> ⚠️ **Penting**: Selalu klik **"🛑 Stop Studio"** sebelum menutup notebook atau kernel. Jika tidak, proses server & tunnel akan tetap berjalan di background dan memakan GPU.

---

## ⚙️ Konfigurasi

Semua parameter terpusat di dict `CONFIG` di bagian atas script:

```python
CONFIG = {
    "PORT": 8899,               # Port internal server
    "HF_HOME": "/tmp/hf",       # Cache HuggingFace
    "STUDIO_LOG": "/tmp/studio.log",  # File log
    "TUNNEL_PATH": "/tmp/cf",   # Binary cloudflared
    "STARTUP_TIMEOUT": 120,     # Detik tunggu server siap
    "TUNNEL_TIMEOUT": 60,       # Detik tunggu link publik
    "C_S_LOG_TAIL": 50          # Baris log saat error
}
```

---

## 📁 Struktur Repository

```
├── main.py              # Script launcher (paste ke Kaggle Notebook)
├── README.md            # File ini
└── LICENSE              # Lisensi proyek
```

---

## 🐛 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| `❌ GPU tidak terdeteksi` | Aktifkan GPU T4 x2 di **Settings → GPU** Kaggle |
| `❌ Internet tidak aktif` | Aktifkan toggle Internet di **Settings** Kaggle |
| `❌ Studio berhenti tiba-tiba` | Cek log di `/tmp/studio.log` (otomatis ditampilkan di dashboard) |
| `❌ Studio tidak merespons (Timeout)` | Coba run ulang; pastikan GPU tidak occupied notebook lain |
| `❌ Gagal mendapatkan URL tunnel` | Cek apakah port 8899 sudah bebas; run ulang cell |
| Password tidak ditemukan | Pastikan `~/.unsloth/studio/auth/.bootstrap_password` sudah dibuat (otomatis setelah install pertama) |

---

## 🔒 Keamanan

- Server Unsloth **hanya mendengarkan di `127.0.0.1`** (tidak langsung terbuka ke internet)
- Akses publik hanya melalui **Cloudflare Quick Tunnel** (URL acak, tidak bisa ditebak)
- Login tetap memerlukan **password**
- Tunnel bersifat **efimer** — mati saat proses `cloudflared` di-terminate

> ⚠️ Jangan gunakan untuk meng-hosting data sensitif. URL tunnel bisa dibagikan siapa pun yang mendapat tautannya.

---

## 📄 Lisensi

Distributed under the [MIT License](LICENSE).

---

## 🙏 Kredit

- [Unsloth](https://github.com/unslothai/unsloth) — Platform fine-tuning & inference LLM
- [Cloudflare](https://github.com/cloudflare/cloudflared) — Quick Tunnel
- [Kaggle](https://www.kaggle.com) — Platform compute
```

---

## Tips Tambahan untuk Repository

| Item | Saran |
|------|-------|
| **Nama file script** | Ganti jadi `main.py` atau `launcher.py` agar jelas di GitHub |
| **`.gitignore`** | Tambahkan baris `/tmp/`, `*.log`, `__pycache__/` |
| **License** | Tambahkan file `LICENSE` (MIT paling umum untuk project seperti ini) |
| **Topic tags** | Di GitHub repo settings, tambahkan: `unsloth`, `kaggle`, `llm`, `fine-tuning`, `cloudflare-tunnel`, `jupyter` |
| **GitHub Pages** (opsional) | Jika ingin README tampil sebagai landing page, aktifkan GitHub Pages |

Selamat deploy! 🚀

