# JembatanUSB — Pembaruan

Repo ini hanya berisi berkas pembaruan aplikasi Android **JembatanUSB**
(internet komputer lewat HP via kabel USB), agar aplikasi bisa memperbarui
dirinya sendiri dari dalam aplikasi tanpa memindah berkas manual.

Isi repo:

- `update.json` — manifest versi terbaru (nomor versi, nama berkas,
  ukuran unduhan persis, SHA-256 APK, catatan rilis).
- `JembatanUSB-<versi>.apk.gz.b64` — APK utuh yang dikompresi gzip lalu
  di-Base64 menjadi berkas teks. Aplikasi mengunduhnya, memeriksa ukuran
  dan SHA-256, memeriksa tanda tangan sama dengan aplikasi terpasang,
  baru menawarkan pemasangan.

Tidak ada kode sumber, keystore, atau data pribadi di repo ini.
