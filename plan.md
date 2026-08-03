# Rencana Implementasi: OpenCode + workout-gate + Agent Installer + graphify

Tujuan akhir: satu instalasi OpenCode lokal yang (1) bisa dipasangi agent-agent kustom secara modular, (2) punya gate workout via webcam, dan (3) punya knowledge graph codebase dari graphify — semuanya jalan lokal.

Prinsip urutan kerja: **mulai dari yang paling mudah divalidasi, baru ke yang paling berisiko.** graphify dan agent installer relatif "plug and play" karena memang dirancang generik. workout-gate paling berisiko karena API hook aslinya bukan untuk OpenCode.

---

## Fase 0 — Persiapan environment (0.5–1 hari)

- [ ] Install OpenCode (`curl -fsSL https://opencode.ai/install | bash` atau lewat package manager)
- [ ] Pastikan Bun terpasang (runtime yang dipakai plugin OpenCode)
- [ ] Siapkan Python 3.10+ terpisah (dibutuhkan nanti oleh workout-gate)
- [ ] Buat repo Git sendiri untuk menyimpan semua plugin/konfigurasi kustom — jangan modifikasi source OpenCode langsung
- [ ] Baca `AGENTS.md` dan dokumentasi plugin resmi di opencode.ai/docs/plugins

**Output fase ini:** OpenCode versi vanilla jalan normal di mesin lokal, sudah bisa dipakai untuk coding biasa.

---

## Fase 1 — Kenalan dengan plugin API OpenCode (1–2 hari)

Sebelum menyambungkan tiga sistem eksternal, buat satu plugin percobaan yang sangat sederhana untuk memastikan format hook/tool/agent dipahami dengan benar.

- [ ] Buat `.opencode/plugins/hello-plugin.ts` yang cuma mencetak log tiap sesi dimulai (`event` hook)
- [ ] Coba tambahkan satu custom tool sederhana (pakai Zod schema)
- [ ] Coba definisikan satu agent kustom lewat `config: { agents: {...} }` dan pastikan muncul saat `Tab` di UI
- [ ] Dokumentasikan sendiri "peta" hook yang tersedia (`tool.execute.before/after`, `experimental.session.compacting`, dll) — ini jadi referensi untuk fase berikutnya

**Output fase ini:** pemahaman kerja plugin OpenCode dari pengalaman langsung, bukan cuma dari dokumentasi.

---

## Fase 2 — Integrasi graphify (2–3 hari, risiko rendah)

Paling gampang karena graphify memang dibangun cross-tool via CLI + skill registration, bukan API khusus vendor.

- [ ] `uv tool install graphifyy` (atau `pipx install graphifyy`)
- [ ] Jalankan `graphify install` dan cek apakah OpenCode otomatis terdeteksi sebagai target skill
- [ ] Kalau tidak otomatis: baca `graphify install --help` dan cek apakah ada opsi manual untuk mendaftarkan skill ke direktori `.opencode/` (kemungkinan mirip cara Claude Code/Cursor didaftarkan)
- [ ] Kalau graphify hanya expose sebagai CLI biasa (bukan skill terdaftar), bungkus jadi **plugin tool** OpenCode sendiri: tool yang menjalankan `graphify query ...` sebagai subprocess dan mengembalikan hasilnya ke agent
- [ ] Uji coba: `/graphify .` pada satu proyek kecil, pastikan `graph.json` dan `graph.html` terbentuk, lalu coba query dari dalam sesi OpenCode

**Output fase ini:** agent OpenCode bisa query knowledge graph codebase tanpa keluar dari sesi.

---

## Fase 3 — Sistem instalasi agent kustom (2–4 hari, risiko rendah-menengah)

OpenCode sudah punya konsep agent primer/subagen bawaan (`build`, `plan`, `general`). Tugas di sini adalah membuat **lapisan manajemen** di atasnya supaya agent baru bisa "diinstal" tanpa edit config manual tiap kali.

- [ ] Rancang skema `agents.json` atau direktori `agents/<nama-agent>/` berisi: prompt, model, tool permission, deskripsi
- [ ] Buat plugin loader yang membaca direktori ini saat startup dan mendaftarkan tiap entri sebagai agent OpenCode (lewat `config.agents`)
- [ ] Buat CLI kecil (`myagent install <path-atau-url>`, `myagent list`, `myagent remove <nama>`) — bisa berupa script Bun/Node terpisah yang memanipulasi direktori `agents/`
- [ ] (Opsional) dukung instal agent dari Git URL, mirip cara plugin OpenCode diinstal dari npm

**Output fase ini:** user bisa menambah/menghapus agent kustom lewat satu perintah, tanpa utak-atik file config inti.

---

## Fase 4 — Integrasi workout-gate (3–5 hari, risiko tertinggi)

Ini paling kompleks karena hook aslinya untuk Claude Code/Codex. Dua pendekatan, coba urut dari yang paling murah:

**4a. Cek compatibility layer dulu**
- [ ] Cari dan coba plugin komunitas "Opencode Hooks Plugin" (Claude Code-compatible hooks) — kalau ini menerima definisi hook gaya Claude Code langsung, workout-gate mungkin bisa dipasang nyaris tanpa modifikasi
- [ ] Kalau berhasil: cukup adaptasi path instalasi (`~/.workout-gate/` tetap dipakai sebagai runtime state, cuma cara hook-nya dipanggil yang beda)

**4b. Kalau compat layer tidak cukup — bangun bridge sendiri**
- [ ] Install workout-gate standalone (`curl -fsSL .../get.sh | bash`, mode non-plugin) supaya venv Python + MediaPipe/OpenCV + wizard onboarding tetap terpakai
- [ ] Buat plugin OpenCode dengan hook `tool.execute.before` (atau event sejenis yang paling dekat dengan "sebelum prompt diproses") yang men-spawn proses Python workout-gate (`workout status` / `workout check`) sebagai child process
- [ ] Plugin menunggu exit code dari proses tersebut sebelum meneruskan eksekusi ke agent — kalau debt push-up belum lunas, blok dan tampilkan instruksi ke user
- [ ] Uji edge case: sesi ditutup paksa di tengah gate, restart OpenCode, pastikan debt tersimpan di `~/.workout-gate/` dan konsisten

**Output fase ini:** prompt di OpenCode bisa digate oleh push-up, dengan state yang sama seperti dipakai workout-gate di Claude Code/Codex.

---

## Fase 5 — Integrasi & pengujian menyeluruh (2–3 hari)

- [ ] Jalankan ketiga plugin bersamaan, cek urutan hook tidak saling konflik (mis. graphify tool call ter-gate juga oleh workout-gate — putuskan apakah itu perilaku yang diinginkan)
- [ ] Uji skenario penuh: buka sesi baru → gate workout → pilih agent kustom → agent pakai graphify untuk query codebase
- [ ] Load-test ringan: pastikan spawn proses Python (workout-gate) dan proses graphify tidak bikin OpenCode lag

---

## Fase 6 — Packaging & maintenance (berkelanjutan)

- [ ] Bundle semua plugin kustom jadi satu paket npm privat atau repo Git yang bisa di-`clone` + symlink ke `.opencode/plugins/`
- [ ] Tulis `README.md` singkat untuk instalasi ulang di mesin lain
- [ ] Pantau rilis OpenCode, workout-gate, dan graphify — ketiganya masih aktif berubah cepat (pertengahan 2026), jadi breaking change di API hook/plugin cukup mungkin terjadi. Sisihkan waktu berkala untuk cek changelog.

---

## Ringkasan urutan & estimasi

| Fase | Fokus | Risiko | Estimasi |
|---|---|---|---|
| 0 | Setup environment | Rendah | 0.5–1 hari |
| 1 | Belajar plugin API | Rendah | 1–2 hari |
| 2 | graphify | Rendah | 2–3 hari |
| 3 | Agent installer | Rendah-menengah | 2–4 hari |
| 4 | workout-gate | Tinggi | 3–5 hari |
| 5 | Integrasi & testing | Menengah | 2–3 hari |
| 6 | Packaging | Berkelanjutan | — |

Total estimasi kerja aktif: **±2–3 minggu** kalau dikerjakan part-time, bisa lebih cepat kalau full-time dan tidak ada hambatan di Fase 4.
