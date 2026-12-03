# Town Hall PIM 2026 — Layout 3D (PWA)

Visualisasi 3D interaktif layout **Opsi B** untuk Town Hall & End Year Closing 2026 PT Pupuk Iskandar Muda: 510 kursi karyawan, 10 sofa VIP, VIP Lounge 72 pax, 2 jalur prasmanan karyawan, panggung 12 × 5 m dengan LED 8 × 4.5 m.

Dibuat dengan [three.js](https://threejs.org) r160 (disertakan di `vendor/`, lisensi MIT). Aplikasi bisa dipasang (PWA) dan berjalan offline setelah dibuka sekali.

## Cara publish di GitHub Pages

1. Buat repository baru di GitHub, misalnya `townhall-pim-2026`.
2. Ekstrak zip ini, lalu upload **isi** foldernya (bukan foldernya) ke root repository: *Add file → Upload files*, seret semua file dan folder, lalu *Commit changes*.
3. Buka *Settings → Pages*. Di *Build and deployment*, pilih *Source: Deploy from a branch*, branch `main`, folder `/ (root)`, lalu *Save*.
4. Tunggu 1–2 menit. Aplikasi tersedia di `https://<username>.github.io/townhall-pim-2026/`.
5. Untuk memasang: buka link di Chrome/Edge lalu klik tombol **Pasang aplikasi** di panel (atau ikon install di address bar). Di iPhone/iPad: Safari → Share → *Add to Home Screen*.

## Memperbarui aplikasi

Setelah mengubah file apa pun, naikkan `VERSION` di `sw.js` (misalnya `townhall3d-v2`) supaya perangkat yang sudah memasang aplikasi mengambil versi terbaru.

## Struktur

| File | Fungsi |
|---|---|
| `index.html` | Aplikasi 3D (scene, kontrol, sudut pandang) |
| `manifest.webmanifest` | Nama, ikon dan warna aplikasi untuk instalasi |
| `sw.js` | Service worker untuk mode offline |
| `icons/` | Ikon aplikasi (192, 512, maskable, Apple) |
| `vendor/three/` | Library three.js lokal |
| `.nojekyll` | Mencegah GitHub Pages memproses file dengan Jekyll |
