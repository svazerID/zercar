# ARUNIKA — Skills Audit (upgrade RPG browser Three.js)

Tanggal: 2026-12-26. Target: ARUNIKA first-person RPG (Three.js, HUD/dialog/inventory/combat, HP landscape 2400×1080 CSS-px efektif jauh lebih kecil). File saat ini: `index.html` 546 baris, elemen nyata: `#hud #vitals #hpfill/#mpfill/#xpfill #compass #minimap #quest #hotbar #dialog/#dlgChoices #inventory/#invGrid #toast #prompt #joy/#stick #btnAtk/#btnAct/#btnInv/#btnPot #vig #dmg`.

**Tidak mengklaim memakai 3.950 skill.** Yang dilakukan: inventaris nama di semua root → shortlist relevan → baca SKILL.md shortlist → keputusan konkret di bawah. Sisanya tidak relevan (SEO, backend, marketing, Remotion video, Godot/Unity, dsb).

## 1. Metode + jumlah per root

| Root | Jumlah folder | Cara saring |
|---|---|---|
| `~/workspace/custom-skills` | 3.756 | Regex nama folder per kategori (di bawah), lalu shortlist manual |
| `~/.agents/skills` | 125 | List penuh dibaca namanya (mayoritas ap-*/firecrawl/hf-*/security) |
| `~/.claude/skills` | 10 | List penuh: antislop×7, codebase-memory, context7-mcp, impeccable |
| `/opt/muse/skills` (sistem) | 59 | List penuh: email/travel/shopping/dokumen — **nol relevan game/UI/motion**, tidak ada yang diambil |
| **Total** | **3.950** | |

Hitungan regex nama di custom-skills (tumpang tindih antar kategori, banyak false-positive mis. `inventory-planner`, `springboot-*`, `remotion-*`):
game 22 · threejs/3d 35 · motion/animation 67 · design/ui-ux 219 · graphics/shader 20 · audio 23 · performance 57 · testing/audit/review 220 · accessibility 12.
Tambahan grep: `ui-ux|superior-*|karpathy|verify|emil|impeccable|mobile|touch` → menemukan ui-ux-pro-max, ui-ux-designer, superior-ux/ui/responsive/performance/testing/accessibility, karpathy-guidelines, verify_delivered_result, emil-design-eng, mobile-design, antislop-layoutmobile.

Shortlist dibaca (head SKILL.md + grep angka kunci): **51 skill** — semua 23 nama wajib dari perintah user ditemukan ada, plus 28 tambahan. Hasil: **35 diambil** (tabel §2), **16 dibaca tapi tidak dipakai** (§3).

Catatan duplikat: `impeccable` ada di 3 root dengan isi berbeda (md5 beda) — pakai versi custom-skills saja, jangan campur. `ui-ux-pro-max-skill-ui-ux-pro-max` duplikat ui-ux-pro-max, abaikan.

## 2. Skill diambil → keputusan konkret untuk ARUNIKA

Root semua `custom` kecuali ditandai. Prioritas: ★ = wajib diterapkan builder lebih dulu.

### Orkestrasi & gameplay
| Skill | Keputusan konkret |
|---|---|
| ★ threejs-game-director | Entrypoint upgrade: playable loop dulu, baru visual/UI depth; lead pegang integrasi + verifikasi akhir; jangan berhenti di "slice pertama" kalau bar-nya premium. Routing ke 9 sibling threejs-* di bawah, bukan bikin sistem paralel. |
| ★ threejs-gameplay-systems (+`references/game-feel.md`, `genre-design.md`) | Combat feel: hitstop singkat saat hit kena, trauma-based screenshake (bukan shake acak), FOV punch saat sprint/serang, squash-stretch musuh kena hit. Deterministic update order; semua randomness lewat seeded RNG. Kamera first-person: acceleration/deceleration gerak + head-bob halus yang bisa dimatikan. |
| game-development | Budget frame 60fps = 16,67ms dibagi per sistem; input abstraction (touch joystick / keyboard / gamepad → intent yang sama: move/look/attack/interact); AI musuh pilih kompleksitas terendah yang cukup (state machine patrol→chase→attack→stagger). |
| game-designer | Loop ARUNIKA ditulis eksplisit: moment-to-moment 0–30 dtk (jalan→lihat musuh/NPC→serang/dialog), session 5–30 mnt (quest), long-term (level/gear). Balancing XP/potion/damage pakai tabel, bukan angka asal. |
| level-designer | Encounter placement: musuh/NPC ditempatkan untuk pacing + sightline landmark (kompas/minimap harus punya tujuan terbaca), bukan sebar acak; environmental storytelling di area quest. |
| reference-to-game | Kalau upgrade mengacu referensi visual: kunci style dari bukti nyata (screenshot referensi) sebelum expand dunia; verifikasi yang dikirim = yang playable, bukan mock. |

### Motion / animation (NPC, musuh, dialog, inventory, combat feedback)
| Skill | Keputusan konkret |
|---|---|
| ★ motion-system | Token motion tunggal di `:root`: `--dur-instant:50ms; --dur-fast:100ms; --dur-normal:200ms; --dur-moderate:300ms; --dur-slow:400ms`, easing `--ease-standard:cubic-bezier(.2,0,0,1)`, `--ease-decelerate:cubic-bezier(0,0,.2,1)`, `--ease-accelerate:cubic-bezier(.3,0,1,.3)`, `--ease-spring:cubic-bezier(.34,1.56,.64,1)`. Stagger 30–50ms, total sequence ≤500ms. Reduced-motion: override token di `:root` (bukan per komponen). |
| ★ animate + emil-design-eng | Aturan keras UI: **tidak pernah `ease-in` untuk UI, tidak pernah `scale(0)`** (mulai `scale(.95)`+opacity), UI <300ms, `transform-origin` di trigger untuk popover/menu (modal/dialog tetap center), `:active{transform:scale(.97)}` di semua tombol (`#btnAtk #btnAct #btnInv #btnPot #playBtn`). Kurva: `--ease-out:cubic-bezier(.23,1,.32,1)`, `--ease-in-out:cubic-bezier(.77,0,.175,1)`, `--ease-drawer:cubic-bezier(.32,.72,0,1)`. Durasi: press 100–160ms, tooltip/prompt 125–200ms, dropdown/hotbar 150–250ms, modal/dialog/inventory 200–500ms (target ~240ms di HP). |
| ★ motion-design | Archetype ARUNIKA = Premium/Energetic, bukan Playful: dialog/inventory 300–400ms→dipadatkan ke token moderate, card/slot enter 200–350ms, micro-feedback (damage number, toast) 80–120ms, button press 120–180ms, error shake 300–400ms 2–3 osilasi (mis. potion habis). Entrance=ease-out, exit=ease-in, on-screen=ease-in-out. Jarak skala durasi (panel geser jauh = lebih lama). |
| animation-principles | NPC/musuh: staging + follow-through — antisipasi sebelum serangan musuh (wind-up terbaca), follow-through senjata/ekor/jubah, idle breathing tidak sinkron antar NPC (offset fase). Dialog: teks typewriter dengan easing, pilihan `#dlgChoices` stagger masuk. |
| find-animation-opportunities | Audit tempat yang belum gerak tapi harus: `#prompt` interact muncul, quest update `#questProg`, XP bar fill, item masuk inventory, compass tick. Yang ditolak: animasi di aksi frekuensi tinggi (setiap langkah/serangan dasar jangan pakai animasi UI berat). |
| review-animations | Gate review sebelum klaim beres: flag `ease-in` UI, durasi UI >300ms tanpa alasan, `scale(0)`, `transition:all`, keyframes tak-interruptible untuk toast/toggle, hover tanpa `@media (hover:hover)`. Approval harus earned, default flag. |
| improve-animations | Audit motion code yang ada dulu (recon→audit→prioritize→plan) sebelum nambah animasi baru; jangan tumpuk di atas motion yang salah. |
| animation-vocabulary | Istilah presisi di brief/commit: stagger, pop-in, rubber-banding (joystick mentok), shared-element (item inventory→hotbar). Untuk penamaan, bukan implementasi. |
| gsap-performance | Kalau pakai GSAP/tween JS: hanya transform+opacity, batch reads/writes, `will-change` seperlunya dan dilepas, jangan animasi layout property (width HP bar → `transform:scaleX`). |

### HUD / menu UI-UX
| Skill | Keputusan konkret |
|---|---|
| ★ threejs-game-ui-designer (+`references/ui-patterns.md`) | Inventaris state UI lengkap: gameplay, pause, settings, dialog, inventory, fail/retry, win/milestone, loading, touch controls. HUD zones: vitals kiri-bawah, compass atas-tengah, quest kanan-atas, hotbar bawah-tengah, joystick kiri, tombol aksi kanan — tidak menutupi musuh/keputusan berikutnya. Safe-area padding (`env(safe-area-inset-*)`), dimensi stabil (bar tidak geser saat angka berubah), state hover/pressed/focus/disabled, cek text-fit dengan nilai terpanjang (HP 9999/9999, nama quest panjang) di viewport HP landscape. Anti-pattern ditolak: dashboard stat-cards generik, panel dekoratif mengorbankan keterbacaan. |
| ★ ui-ux-pro-max | Design system dulu sebelum poles: token warna/tipografi/spacing satu sumber; prioritas aturan accessibility→touch→layout→tipografi→warna→motion. Kontras teks HUD di atas scene terang/gelap wajib lolos (tambah scrim/shadow, jangan andalkan warna). |
| ui-design-system | Token generation + dokumentasi komponen HUD (bar, slot, tombol, panel) supaya konsisten; satu definisi slot dipakai hotbar+inventory. |
| design-first-ui-prompting | Spec tertulis sebelum code UI: kunci satu sistem visual (palet senja ARUNIKA), iterasi varian, tipografi diperlakukan rapuh (ukuran minimum teks dialog di HP, line-height, jangan shrink-to-fit). |
| superior-ux | Journey pemain: tujuan→langkah→feedback→recovery. Dialog/inventory harus bisa keluar kapan pun (tombol close + tap luar + Esc), state tidak hilang saat panel ditutup; error (potion habis, inventory penuh) kasih jalan pulih, bukan dead-end. |
| superior-ui | Visual thesis tunggal dari dunia game (senja/nusantara), bukan template; kritik sebelum delivery pakai konten nyata (nama item/quest asli, bukan lorem). |
| superior-responsive + antislop-layoutmobile (custom + claude) | Landscape HP adalah target utama, portrait = tampilkan rotate-hint yang layak (bukan layout rusak). Hindari `100vh` mentah (pakai `dvh`), tap target ≥48px, tidak ada overflow horizontal, grid inventory collapse benar, teks tidak desktop-sized. |
| mobile-design | Thumb zone: joystick + tombol serangan di zona jempol bawah, aksi sekunder (inventory/potion) tetap terjangkau tanpa lepas joystick; Fitts' law untuk `#btnAtk` (paling besar, paling dekat jempol kanan). |
| impeccable (custom; duplikat di agents/claude diabaikan) | Pass critique/polish/harden UI: audit overlap, hierarki, empty state inventory, loading state; mode animate untuk micro-interaction. |
| design-taste-frontend | Anti AI-slop: jangan gradient ungu generik/glassmorphism asal; identitas visual dari tema senja ARUNIKA sendiri. |

### Graphics / shader / VFX
| Skill | Keputusan konkret |
|---|---|
| ★ threejs-aaa-graphics-builder | Scorecard visual 10 kategori sebelum/sesudah dengan bukti screenshot; PBR material kit bersama, lighting+shadow terarah (matahari senja = key light), fog, tone mapping ACES, sky shader; LOD + instancing untuk pohon/batu/NPC jauh; render budget tertulis dan dicek dari renderer diagnostics. |
| ★ threejs-aaa-vfx-builder | Combat VFX 5-beat (anticipation→impact→sustain→decay), bentuk siluet terbaca tanpa bloom dulu; bloom selektif `HalfFloatType`, threshold ≥1.05, radius .22–.34, strength .25–.45; budget VFX mobile ≤20 draw call tambahan saat combat puncak (desktop ≤45); zero-alloc update, NaN-safe GLSL (`pow(max(.0001,x),p)`); depth-softened partikel di lantai/karakter, fallback mobile. |
| threejs-landscape | Terrain: heightfield noise, warna tanah dari slope/moisture (bukan tekstur asal), rumput instanced GPU wind di vertex shader, sky dome gradient, time-of-day = interpolasi (senja ARUNIKA bisa digeser). |
| threejs-weather | Opsional tahap lanjut: hujan di dalam frustum, petir+thunder terjadwal jarak, ambience loop tanpa seam. Hanya kalau budget perf lolos. |
| shader-dev | Referensi GLSL saat butuh efek spesifik (air, portal, dissolve musuh mati, rim light NPC quest-giver); routing teknik, bukan nulis shader dari nol membabi buta. |

### Audio
| Skill | Keputusan konkret |
|---|---|
| game-audio-engineer | Adaptive music: layer eksplorasi↔combat crossfade by state, spatial audio musuh/NPC (posisi relatif kamera), budget voice (batasi SFX bersamaan), ducking musik saat dialog. Konsep FMOD/Wwise diterjemahkan ke WebAudio, bukan install FMOD. |
| threejs-audio-generator | SFX/UI sound/ambience loop/stinger menang-kalah; sinkron SFX per fase VFX (wind-up, impact, aftermath). Catatan: skill ini berbasis ElevenLabs (butuh API key) — kalau tidak ada key, pakai sintesis WebAudio/prosedural dan nyatakan itu, jangan klaim hasil ElevenLabs. |

### Performance / testing / accessibility / proses
| Skill | Keputusan konkret |
|---|---|
| ★ threejs-perf + threejs-debug-profiler | Profil frame: fps, draw calls, triangles, texture MB per grup; pixelRatio cap di HP (≤2, turunkan adaptif kalau frame > budget); shader compile di-batch (`compileAsync`) supaya start tidak freeze; debug blank canvas/bloom NaN/resize/mobile input dari bukti, bukan tebak. |
| superior-performance | Ukur sebelum ubah, optimasi bottleneck pemiliknya, verifikasi perbaikan dengan angka sebelum/sesudah; tidak ada optimasi spekulatif. |
| ★ develop-web-game | Loop test: `window.render_game_to_text()` JSON state (posisi, HP, quest, dialog terbuka, inventory) + `window.advanceTime(ms)` deterministik; Playwright input burst pendek + screenshot + console error; uji rantai multi-langkah end-to-end (ambil quest→serang→loot→inventory→pakai potion). |
| ★ threejs-test + threejs-qa-release + threejs-visual-regression + threejs-screenshot | Check tersimpan dengan expected state, rerun dari fresh reload tiap edit; QA mobile/responsive, canvas-pixel inspection, visual regression baseline screenshot state×viewport; capture urutan gerak (bukan still saja) untuk animasi/VFX anticipation→impact→aftermath. Catatan: tiga skill terakhir mengandalkan harness paprika3d MCP — kalau MCP tidak terpasang, ganti Playwright screenshot setara dan nyatakan penggantinya. |
| superior-testing | Test di level tersempit yang kredibel: unit untuk damage/XP/inventory logic, e2e hanya untuk loop inti; test flaky diperbaiki, bukan di-retry membabi buta. |
| ★ superior-accessibility + frontend-a11y + web-accessibility | `prefers-reduced-motion` dihormati (gerakan dikurangi, opacity/warna tetap; head-bob/shake bisa mati), kontras HUD, fokus keyboard terlihat di menu/dialog, `aria-live` untuk toast/quest update, dialog/inventory pakai role+label benar, jangan andalkan warna saja untuk HP rendah (tambah ikon/pulse `#vig`). Target sentuh ≥48px. |
| ★ verify_delivered_result | Klaim hanya sejauh screenshot membuktikan: screenshot gate ukuran HP landscape untuk tiap state (HUD, dialog, inventory, combat, pause), baca ulang deliverable literal, versi terverifikasi = versi yang diserve; verdict akhir tetap HP user. |
| ★ karpathy-guidelines | Think before coding (asumsi ditulis), simplicity first (satu file tetap ramping, jangan framework baru), surgical changes (sentuh hanya yang perlu), goal-driven (kriteria verifikasi per langkah, loop sampai hijau). |

## 3. Dibaca tapi tidak dipakai + alasan

| Skill | Root | Alasan |
|---|---|---|
| threejs-game (harness paprika3d) | custom | Isinya harness MCP paprika3d (`open/look/interact`); berguna hanya kalau MCP itu terpasang. Prinsipnya (seeded clock, `window.__game`) sudah tercakup develop-web-game + threejs-test. Cek dulu ketersediaan MCP sebelum mengandalkannya. |
| ui-ux-designer | custom | Generik research/wireframe, kalah spesifik dari ui-ux-pro-max + threejs-game-ui-designer. |
| motion-foundations | custom | Token/spring untuk React/Next `motion/react`; ARUNIKA vanilla Three.js — tokennya diambil lewat motion-system, library-nya tidak. |
| 2d-game, hd2d-game-workflow | custom | ARUNIKA 3D first-person, bukan 2D/HD-2D. |
| godot-gameplay-scripter, godot-shader-developer, godot-testing, unity-shader-graph-artist | custom | Engine lain; konsepnya sudah ada versi Three.js. |
| framer-motion-pro/ui, gsap-* (selain gsap-performance), remotion-* (13), motion-canvas | custom | React/video/scroll-storytelling; bukan runtime game. GSAP core boleh dipakai sebagai tween library, tapi skill-nya tidak menambah keputusan di luar motion-system/animate. |
| threejs-3d-generator, threejs-image-generator, threejs-towers, threejs-play, threejs-pro, threejs-scenes, build-threejs-scroll-worlds, 3d-web-experience(s) | custom | Generator/scroll/landing, bukan RPG; asset generation hanya bila user setujui + kredensial ada (lihat director). |
| frontend-design (agents + custom), frontend-ui-engineering, senior-frontend | agents/custom | Web umum; kalah spesifik dari impeccable + superior-ui + game-ui-designer untuk HUD. |
| antislop, antislop-ui, antislop-code/copywriting/human/pixel | claude (+custom antislop-layoutmobile diambil) | Layoutmobile-nya relevan; sisanya gaya copy/kode umum, bukan keputusan ARUNIKA. |
| code-review/code-reviewer, ap-* (30+), firecrawl-* (20+), hf-* (15+), security-* | agents | Orkestrasi agent/scraping/ML/security — tidak ada keputusan game/UI/motion. |
| Semua 59 skill sistem `/opt/muse/skills` | system | Email, travel, shopping, dokumen, dsb. Nol relevan. |
| inventory-planner, inventory-demand-planning, springboot-*, emotion-pro, promotion-* | custom | False-positive regex (supply chain / Java / emosi / promosi), bukan inventory game/spring animation. |

## 4. Urutan penerapan yang disarankan builder

1. **Fondasi rasa**: motion-system token + animate/emil aturan UI + threejs-gameplay-systems feel (hitstop/trauma/FOV) — ini yang paling terasa di HP.
2. **HUD/menu**: threejs-game-ui-designer state inventory + safe-area/tap target + ui-ux-pro-max token + superior-responsive landscape.
3. **Visual**: threejs-aaa-graphics-builder scorecard → lighting/material/LOD; lalu threejs-aaa-vfx-builder combat dalam budget mobile.
4. **Audio adaptif**: game-audio-engineer state machine + SFX sinkron fase.
5. **Bukti**: develop-web-game hooks + threejs-qa-release screenshot gate HP landscape + threejs-perf budget + review-animations + verify_delivered_result. Tanpa bukti ini jangan klaim beres/mirip.
