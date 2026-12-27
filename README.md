# JembatanUSB — Pembaruan

Repo ini hanya berisi berkas pembaruan aplikasi **JembatanUSB**
(internet komputer lewat HP via kabel USB), agar kedua aplikasinya bisa
memperbarui diri dari dalam aplikasi tanpa memindah berkas manual.

Isi repo:

- `update.json` — manifest versi Android terbaru (nomor versi, nama
  berkas, ukuran unduhan persis, SHA-256 APK, catatan rilis).
- `JembatanUSB-<versi>.apk.gz.b64` — APK Android utuh yang dikompresi
  gzip lalu di-Base64 menjadi berkas teks. Aplikasi HP mengunduhnya,
  memeriksa ukuran, SHA-256, dan tanda tangan sama dengan aplikasi
  terpasang, baru menawarkan pemasangan.
- `update-linux.json` — manifest versi pendamping Linux Mint terbaru
  (versi, nama berkas, ukuran unduhan persis, SHA-256 .deb, catatan
  rilis). Terpisah dari manifest Android agar tidak saling mengganggu.
- `jembatanusb_<versi>_all.deb.gz.b64` — paket .deb pendamping Mint
  utuh yang dikompresi gzip lalu di-Base64 menjadi berkas teks.
  Aplikasi Mint mengunduhnya lewat menu **Periksa Pembaruan**,
  memeriksa ukuran, SHA-256, nama paket, dan versi di dalam .deb,
  baru memasangnya lewat dialog kata sandi (pkexec).

Tidak ada kode sumber, keystore, atau data pribadi di repo ini.
