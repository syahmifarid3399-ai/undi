# Undian Telegram — Jejaka Tampan & Perempuan Anggun

Sistem undian melalui bot Telegram dengan paparan keputusan langsung (untuk skrin besar / projektor).

- **Mengundi:** pelajar/guru buka bot Telegram (imbas QR pada skrin), tekan *Start*, pilih satu calon bagi setiap kategori.
- **Satu undi bagi setiap kategori bagi setiap akaun Telegram.**
- **Paparan langsung:** `https://<laman-anda>.netlify.app/` dikemas kini setiap 2 saat dan mempunyai kod QR ke bot.
- **Pentadbir:** `https://<laman-anda>.netlify.app/admin.html`

## Persediaan (sekali sahaja)

### 1. Cipta bot Telegram
1. Di Telegram, buka **@BotFather** dan hantar `/newbot`.
2. Beri nama (cth. *Undian SMK HARL*) dan username (cth. `HarlUndiBot`).
3. Salin **token** yang diberi (bentuk `123456789:AA...`).

### 2. Deploy ke Netlify
Muat naik folder ini ke GitHub dan sambungkan ke Netlify, atau guna `netlify deploy --prod` daripada folder ini.
Pakej `@netlify/blobs` dipasang secara automatik semasa build.

### 3. Tetapkan pemboleh ubah persekitaran
Di Netlify: **Site configuration → Environment variables**

| Nama | Nilai |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token daripada BotFather |
| `TELEGRAM_WEBHOOK_SECRET` | Rentetan rawak (huruf/nombor/`_`/`-` sahaja), cth. `harl_undi_8f3k29dk` |
| `ADMIN_KEY` | Kata laluan untuk halaman pentadbir |

Selepas menambah, **deploy semula** (Deploys → Trigger deploy).

### 4. Sambung webhook
Buka `/admin.html`, masukkan `ADMIN_KEY`, kemudian tekan **🔗 Sambung Webhook Bot**.
Bahagian *Sambungan Telegram* akan menunjukkan ✔ dan nama bot.

## Cara guna pada hari acara

1. Di `/admin.html`, isi **Tajuk** dan nama 5 calon untuk **Jejaka Tampan** dan **Perempuan Anggun**.
   Tekan bulatan 📷 di sebelah nama untuk muat naik gambar calon. Gambar dipotong segi empat sama dan dikecilkan secara automatik, jadi gambar dari telefon pun boleh. Klik kanan pada gambar untuk membuangnya.
   Tekan **Simpan**.
2. Buka `/` pada skrin besar (tekan F11 untuk skrin penuh).
3. Tekan **▶ Buka Undian**. Penonton imbas QR dan mengundi.
4. Tekan **⏹ Tutup Undian** bila tamat. Keputusan akhir kekal dipaparkan.
5. **⬇ Muat Turun Senarai Pengundi (CSV)** untuk rekod.

### Pilihan
- **Sorok kiraan sehingga undian ditutup:** buka `/?sembunyi=1` pada skrin besar. Nama calon dipaparkan tanpa nombor, kemudian keputusan didedahkan secara automatik bila anda tekan *Tutup Undian*.
- **Benarkan tukar undian:** tandakan dalam Tetapan.
- **Mengundi dalam kumpulan Telegram:** tambah bot ke kumpulan dan taip `/undi`. Setiap ahli tekan butang sendiri, dan undi tetap dikira satu bagi setiap orang.
- Setiap kategori disediakan 5 calon; boleh tambah atau buang (2–30 calon). Kategori boleh ditambah (sehingga 6). Nama dan gambar calon boleh disunting tanpa menghilangkan undi sedia ada.
- Tampal senarai nama (satu setiap baris) ke dalam kotak nama untuk isi beberapa calon sekali gus.

### Gambar calon
- Gambar dipaparkan dalam bulatan di sebelah nama pada skrin besar dan dalam halaman pentadbir.
- Dalam Telegram, bot hantar album gambar calon sebelum butang setiap kategori, supaya pengundi kenal calon.
- Calon tanpa gambar dipaparkan dengan huruf awal nama.
- Gunakan gambar yang wajahnya di tengah, kerana bahagian tengah gambar yang dipotong menjadi segi empat sama.

## Arahan bot
- `/start` atau `/undi`: papar kategori dan butang calon
- `/keputusan`: papar keputusan (selepas undian ditutup, atau bila-bila masa jika dibenarkan dalam Tetapan)

## Struktur
```
netlify/functions/telegram.mjs   webhook bot (POST /api/telegram)
netlify/functions/keputusan.mjs  API keputusan awam (GET /api/keputusan)
netlify/functions/admin.mjs      API pentadbir (POST /api/admin)
netlify/functions/gambar.mjs     hidang gambar calon (GET /api/gambar/:id)
netlify/lib/shared.mjs           storan Netlify Blobs + API Telegram
public/index.html                paparan langsung
public/admin.html                halaman pentadbir
public/qrcode.js                 penjana kod QR (qrcode-generator, MIT)
```

## Nota keselamatan
- Webhook hanya menerima permintaan daripada Telegram yang membawa `TELEGRAM_WEBHOOK_SECRET`.
- Satu undi diikat kepada ID akaun Telegram. Seseorang yang ada beberapa akaun Telegram masih boleh mengundi lebih sekali. Untuk acara sekolah, ini biasanya memadai.
