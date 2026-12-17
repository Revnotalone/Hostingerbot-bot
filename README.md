# Rev Hosting Bot

Panel Telegram untuk meng-host bot Python dan Node.js milik pengguna: unggah file atau ZIP, pemindaian keamanan, persetujuan admin, jalankan/hentikan, paket berbayar lewat QRIS, dan backup.

> **Peringatan keamanan.** Panel ini menjalankan kode unggahan pengguna **tanpa isolasi**: proses anak berjalan sebagai user sistem yang sama dan bisa membaca `bot.py`, `storage/`, serta bot pengguna lain. Pemindai berbasis pola bisa dilewati. Terima unggahan hanya dari orang yang Anda percaya, kecuali Anda sudah menambah isolasi (container/VM per bot).

## Persyaratan
- Python 3.11 (sesuai `runtime.txt`)
- Node.js + npm, hanya untuk meng-host bot JavaScript (`nixpacks.toml` memasang Node 20)
- Token bot dari @BotFather

Dependensi: `pyTelegramBotAPI`, `requests`, `cryptography`, `flask`, `psutil`, `Pillow` (belum dikunci versinya). Paket yang belum ada dipasang otomatis saat start.

## Sebelum menjalankan (wajib)
1. **Ganti token bot.** `bot.py` berisi token yang ditulis langsung di `BOT_TOKEN_HARDCODED`. Cabut lewat BotFather, kosongkan nilainya, lalu pakai env `BOT_TOKEN`.
2. **Kunci kepemilikan.** Kode membaca env bernama `8086581937`, bukan `OWNER_ID`. Akibatnya `OWNER_ID` diabaikan dan **orang pertama yang mengirim `/start` menjadi owner**. Segera kirim `/start` setelah deploy, atau perbaiki baris itu:
   ```python
   OWNER_ID = int(os.environ.get("OWNER_ID"))
   ```

## Menjalankan lokal
Tidak ada tahap kompilasi.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export BOT_TOKEN="token-anda"    # PowerShell: $env:BOT_TOKEN="token-anda"
python bot.py
```

Lingkungan Linux disarankan; penghentian kelompok proses memakai fitur POSIX.

## Deploy ke Railway
1. Push isi folder ini ke repo privat (tanpa token).
2. Buat project dari repo; `railway.json` menjalankan `python bot.py` dengan restart saat gagal (maks. 10).
3. Isi variabel `BOT_TOKEN`.
4. Penyimpanan container bersifat sementara: pasang volume untuk `storage/` dan `sandbox/`, atau aktifkan backup GitHub.

`Procfile` (`worker: python bot.py`) disediakan untuk platform bergaya Heroku.

## Environment variable

| Env | Fungsi | Default |
|---|---|---|
| `BOT_TOKEN` | Token bot (alternatif: `MAIN_BOT_TOKEN`, `TELEGRAM_BOT_TOKEN`) | nilai hardcoded |
| `BRAND_NAME`, `BRAND_VERSION` | Nama panel | `Rev Hosting Bot`, `v1.0` |
| `SUPPORT_USERNAME` | Kontak bantuan | `@azurethena` (ganti) |
| `ANNOUNCE_CHANNEL` | Channel pengumuman | kosong |
| `PORT` | Port keep-alive Flask | `10460` |
| `GITHUB_TOKEN`, `GITHUB_REPO`, `GITHUB_BRANCH` | Backup GitHub | kosong, kosong, `main` |
| `GITHUB_KEY_REPO` | Repo kunci enkripsi | mengikuti `GITHUB_REPO` |
| `GITHUB_AUTO_INTERVAL_MIN` | Interval backup otomatis | `360` |
| `AI_INTEGRATIONS_OPENROUTER_BASE_URL`, `..._API_KEY` | Pemindaian AI (opsional; kode unggahan dikirim ke pihak ketiga) | kosong |

`README_SETUP.md` lama menyebut `UPDATE_CHANNEL` dan `PAY_*`; kode tidak membacanya.

## Paket

| Paket | Maks. bot | RAM | Auto-restart | Harga | Durasi |
|---|---|---|---|---|---|
| Free | 2 | 128 MB | tidak | Rp 0 | - |
| Starter | 4 | 256 MB | ya | Rp 15.000 | 30 hari |
| Basic | 6 | 512 MB | ya | Rp 30.000 | 30 hari |
| Pro | 8 | 2 GB | ya | Rp 75.000 | 30 hari |
| Enterprise | 10 | 4 GB | ya | Rp 150.000 | 30 hari |
| Lifetime | 15 | 8 GB | ya | Rp 300.000 | 36500 hari |

Ubah di `PLAN_LIMITS`. Angka RAM adalah nilai paket; jangan anggap sebagai batas yang dipaksakan sistem.

QRIS: kirim gambar lewat `/setqris`, atau taruh `qris.png`/`qris.jpg` di folder bot.

Link referral masih `https://t.me/your_bot?start=`; ganti `your_bot` di `bot.py`.

## Perintah
`/start`, `/menu`, `/help`, `/id`, `/cancel`, `/setqris`, `/admin`. Fitur lain lewat tombol menu.

Saat pertama masuk, pengguna melewati captcha dan, bila diatur, wajib bergabung ke grup.

## Mengunggah bot
- File tunggal atau ZIP, maks. 75 MB di kode. Bot API resmi membatasi unduhan file oleh bot ke 20 MB.
- Nama file: huruf, angka, `.`, `_`, `-`.
- Entry point Python: `bot.py`, `main.py`, `app.py`, `run.py`. Node: `index.js`, `bot.js`, `main.js`, `app.js`.
- Dependensi dipasang otomatis saat bot dijalankan.
- Hasil pindai bisa lolos, ditolak, atau perlu tinjauan manual. Persetujuan admin aktif secara default.

## Peran admin

| Peran | Akses |
|---|---|
| owner | Semua |
| full-access | Semua kecuali mengelola admin |
| manage-users | Pengguna, paket, pembayaran, tiket |
| view-only | Melihat statistik dan pengguna |

## Data dan enkripsi

```
storage/data/panel_db.json         database
storage/data/panel_settings.json   pengaturan
storage/data/keycache/             kunci lokal terenkripsi
storage/encfiles/                  file unggahan terenkripsi (Fernet)
sandbox/                           folder kerja bot
```

- Tanpa GitHub, kunci dienkripsi dengan turunan `BOT_TOKEN|OWNER_ID`. **Mengganti token atau owner pada instalasi yang sudah berisi data membuat file lama tidak bisa dibuka.**
- Dengan GitHub, kunci disimpan di `keys/*.json` **tanpa enkripsi tambahan**. Pakai repo privat terpisah lewat `GITHUB_KEY_REPO`.
- File sumber di level teratas folder bot ditimpa sekitar 6 detik setelah start. Ini bukan isolasi, dan bisa merusak bot yang mengimpor modul belakangan.

## Fitur lain
- Tunnel publik lewat Cloudflare quick tunnel (binary diunduh otomatis).
- Jadwal restart dan backup per bot, broadcast terjadwal.
- Keep-alive HTTP (Flask) di `PORT`.

## Masalah yang diketahui
- `OWNER_ID` tidak terbaca (lihat di atas).
- **Backup ke channel Telegram tidak memuat database.** Ia mencari `storage/user_data.json` dan `storage/settings.json`, padahal file aslinya ada di `storage/data/`. Jangan mengandalkannya.
- `MAIN_BOT_TOKEN` dan `TELEGRAM_BOT_TOKEN` tidak disaring dari env bot pengguna. Proses `pip` juga menerima seluruh env, termasuk token. Pakai `BOT_TOKEN` saja, dan anggap rahasia tetap bisa terbaca.

## Troubleshooting

| Gejala | Solusi |
|---|---|
| `409 Conflict` | Instance lain memakai token yang sama |
| `Node.js tidak terpasang` | Pasang Node.js dan pastikan ada di PATH |
| `No entry file` | Sesuaikan nama entry point |
| `missing key` / `key mismatch` | Token/owner berubah, atau akses repo kunci gagal |

Folder `fonts/` dipakai untuk captcha; jangan dihapus.
