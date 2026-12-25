# ZerCar

Game mengemudi 3D bertema Jepang yang berjalan penuh di browser — satu file
`index.html` mandiri (Three.js, aset prosedural, tanpa build step).

## Fitur dunia

- Lintasan sirkuit tertutup dengan valley, gunung, sakura, torii, dan danau.
- Trafik NPC dua arah (setir kiri) dengan tabrakan fisik, 8 mobil beragam.
- Burung yang berputar di lelangit, awan bergerak, asap drift, debu off-road,
  dan bekas ban di aspal.
- Fisika arcade dengan gearbox otomatis 6 percepatan, engine braking, grip
  berbeda di rumput, dan nitro.
- HUD: tachometer SVG, indikator gigi, speedometer km/h, bar nitro, minimap.
- Post-processing HDR: bloom, color grading sinematik, vignette (Quality High/Medium),
  plus audio mesin prosedural (3 osilator, angin, decit ban, rumble).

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

## Kredit model mobil

Car model: "BMW M3 E46" by BRIKKER, CC BY 4.0 —
https://sketchfab.com/3d-models/bmw-m3-e46-a0cc623fe4ec4b96bc0137b152279321
(modified: livery, wing, flares)
