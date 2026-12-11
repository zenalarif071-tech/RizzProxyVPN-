# Rizz Proxy VPN (WebView + VpnService + hev-socks5-tunnel)

## Build otomatis di GitHub
1. Upload seluruh isi folder ini ke repo GitHub (folder `.github` ikut).
2. Buka tab **Actions** → workflow **Build APK** → tunggu selesai (~5–10 menit).
3. Unduh APK dari bagian **Artifacts** (`RizzProxy-apk`).
4. Push tag `v1.0` dsb. untuk membuat GitHub Release berisi APK.

## Build lokal (Android Studio)
1. Jalankan `bash scripts/setup-hev.sh` (sekali saja, butuh git).
2. Buka folder ini di Android Studio, pasang NDK 26.3.11579264 jika diminta, lalu Run.

## Catatan
- `window.AndroidVPN.connect(protocol, host, port, user, pass)` dan `disconnect()` dipanggil otomatis oleh index.html.
- SOCKS5 = full tunnel (TCP+UDP) via hev-socks5-tunnel. Proxy harus mendukung UDP ASSOCIATE agar DNS/UDP jalan.
- HTTP/HTTPS = proxy HTTP sistem (Android 10+), hanya untuk aplikasi yang mengikuti setelan proxy, tanpa autentikasi.
- Aplikasi ini sendiri dikecualikan dari VPN (mencegah loop), jadi tab "Cek IP" di dalam aplikasi menampilkan IP asli.
