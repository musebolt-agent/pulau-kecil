# Little Isle (Pulau Kecil) — prototipe game cozy

Dibangun 29 Des 2026 atas persetujuan Bayu. Game adventure santai:
pulau kartun, peta kotak tapi hidup, karakter mini imut, TANPA misi,
musuh, atau kalah. UI bahasa Inggris (pasar global).

## Cara main

- Gerak: WASD / panah / joystick sentuh
- Aksi: tombol E atau tombol kuning (Pick/Gather/Fish/Open)
- Naik kuda: tombol R atau tombol Ride di dekat kuda
- Petik apel 🍎, kumpul kayu 🪵, ketuk batu 🪨, mancing 🎣 di tepi air
- Jual semua di kiosk dermaga (selatan pulau) atau tombol Shop
- Harga jual: apel 5, kayu 3, batu 4, ikan 12, telur 8 koin
- Beli ayam 🐔 50 koin (bertelur berkala di kandang)
- Beli kuda 🐴 300 koin (naik = gerak ~2x lebih cepat)
- Siklus siang-malam 4 menit/hari, kunang-kunang + bintang malam hari
- Progres tersimpan otomatis di localStorage browser

## Teknis

- Satu file `index.html`, canvas 2D, semua aset digambar pakai kode
- Tanpa build step, tanpa aset eksternal, tanpa iklan (prototipe dulu)
- Teruji: node --check lolos, smoke test 3.900 frame + simulasi
  petik/jual/beli ayam/beli kuda/naik kuda/telur/save semua jalan

## Deploy

Target: Cloudflare Pages proyek sendiri (mis. `pulau-kecil.pages.dev`)
lewat repo GitHub musebolt-agent seperti situs Bolt lain. Sesi
pembangunan ini tidak punya akses token Cloudflare/GitHub, jadi file
siap deploy + zip diserahkan; deploy tinggal push/upload.

## Berikutnya (kalau Bayu suka rasanya)

1. Bungkus Android (Capacitor) + AdMob rewarded/interstitial sopan
2. Ternak lain: kambing, sapi; kebun benih; perahu + pulau kedua
3. Dekorasi rumah, musim, cuaca hujan, NPC tetangga
4. Musik lofi + suara alam
