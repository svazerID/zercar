# ZerCar

Game mengemudi 3D bertema Jepang yang berjalan penuh di browser — satu file
`index.html` mandiri (Three.js, aset prosedural, tanpa build step).

## Mode

- **Free Drive** — menjelajahi ZerCar Valley bebas tanpa timer/skor.
- **Time Trial** — 8 checkpoint berurutan, lap timer + best lap.
- **Drift** — 90 detik, skor dari sudut slip + combo.
- **Garage** — Hayate V12, 7 warna cat, 5 velg; pilihan terbawa ke gameplay.
- **Settings** — Graphics, Camera, Sound, Driving, Controls; semua kontrol
  yang ditampilkan berfungsi nyata.

## Kontrol

- Keyboard: WASD/panah menyetir, Space handbrake, Shift drift, N nitro,
  C kamera, R reset, L lampu, H klakson, Esc/P pause.
- Sentuh: tombol gas/rem/kiri/kanan/drift/nitro di layar (multi-touch).

## Jalankan

Buka `index.html` di browser, atau sajikan folder ini dengan server statis
apa pun, misalnya:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Catatan

Kode dan aset prosedural orisinal. Audit fitur menyeluruh (mode, garage,
settings, kontrol sentuh, HUD, audio) lolos dengan defect yang ditemukan
sudah diperbaiki.
