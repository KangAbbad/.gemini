# AgentConfig (`.gemini`)

*Read in [English](README.md).*

Repositori ini menyimpan **Rules** dan **Skills** global Antigravity agar standar kerja, API, dan UI/UX tetap seragam di seluruh proyek tim.

## Isi Direktori

- `config/rules/`: Aturan global (`always_on` dan `model_decision`) yang mencakup alur kerja Git, standar backend dan data, desain REST API, migrasi SQL dan RLS, standar UI/UX, gaya bahasa, serta delegasi agen.
- `config/skills/`: Skill global yang dipanggil saat dibutuhkan, meliputi `api-test-collection`, `backend-feature-docs`, `frontend-feature-docs`, `strategy-handoff-breakdown`, dan `swarm` versi kustom.

## Cara Pasang di Komputer Lokal

1. Clone repositori ini ke folder lokal Anda (misalnya `~/Documents/MyProject/AgentConfig/.gemini`):

   ```bash
   git clone git@github.com:KangAbbad/.gemini.git ~/Documents/MyProject/AgentConfig/.gemini
   ```

2. Pastikan folder `~/.gemini/config` sudah tersedia. Jika sebelumnya sudah ada folder `rules` atau `skills`, sebaiknya simpan cadangannya terlebih dahulu:

   ```bash
   mkdir -p ~/.gemini/config
   ```

3. Buat symlink dari `config/rules` dan `config/skills` ke `~/.gemini/config/`:

   ```bash
   ln -sfn ~/Documents/MyProject/AgentConfig/.gemini/config/rules ~/.gemini/config/rules
   ln -sfn ~/Documents/MyProject/AgentConfig/.gemini/config/skills ~/.gemini/config/skills
   ```

4. Pastikan kedua symlink sudah mengarah ke folder repositori:

   ```bash
   ls -ld ~/.gemini/config/rules ~/.gemini/config/skills
   ```

## Pemasangan `antislop` (oleh miqdadbadjuber)

Plugin `antislop` ([miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)) dipasang terpisah di setiap komputer pada folder `~/.gemini/config/plugins/`.

1. Jalankan perintah instalasi resminya, lalu pilih **Antigravity** dengan cakupan global:

   ```bash
   npx antislop-ai
   ```

2. Atur mode bawaan `antislop` ke `during` agar aturan langsung diterapkan tanpa perlu konfirmasi ulang di setiap sesi:

   ```bash
   mkdir -p ~/.config/antislop
   echo '{"mode":"during"}' > ~/.config/antislop/settings.json
   ```

## Daftar Rules dan Skills

### Rules (`config/rules/`)

| File | Trigger | Cakupan |
| :--- | :--- | :--- |
| `engineering-workflow.md` | `always_on` | Alur kerja Git (`staging` ke `main` via PR), riset, CRUD staging langsung, quality gate |
| `human-writing-style.md` | `always_on` | Penulisan kalimat yang jelas, wajar, dan ringkas |
| `product-copy.md` | `always_on` | Standar teks antarmuka untuk pengguna produk |
| `reactive-delegation.md` | `always_on` | Pola koordinasi subagent dan swarm tanpa menunggu aktif |
| `backend-data-standards.md` | `model_decision` | RBAC/RLS, activity log, JWKS, Cloudflare R2 dan WebP, efisiensi query |
| `rest-api-design.md` | `model_decision` | Kontrak REST API, validasi Zod, DTO, prioritas identifier, idempotency |
| `sql-migrations.md` | `model_decision` | Migrasi SQL idempoten, index, soft delete, dan RLS multi-tenant |
| `ui-ux-standards.md` | `model_decision` | Design system, `antislop`, komponen library UI, Zero CLS, Web Vitals, WCAG |

### Skills (`config/skills/`)

- `api-test-collection`: Menyusun dan merawat koleksi uji API dengan Bruno dan Hoppscotch.
- `backend-feature-docs`: Mendokumentasikan implementasi fitur backend dari kode yang ada.
- `frontend-feature-docs`: Mendokumentasikan implementasi fitur frontend dari kode yang ada.
- `mvp-migrate`: Memigrasikan proyek lama secara aman ke arsitektur `fullstack-mvp-starter` dengan menjaga keutuhan data dan paritas fitur.
- `strategy-handoff-breakdown`: Memecah rencana teknis menjadi tugas kecil paralel di `docs/handoff/`.
- `swarm`: Menjalankan kerja paralel beberapa agen melalui papan pesan bersama.

## Sinkronisasi Perubahan

- **Mengambil pembaruan tim:** Jalankan `git pull` di folder repositori ini. Perubahan otomatis aktif melalui symlink.
- **Membagikan pembaruan:** Commit perubahan pada `config/rules/` atau `config/skills/`, lalu push ke `origin/main`. Hindari memasukkan file konfigurasi lokal atau rahasia (`config.json`, `mcp_config.json`) ke dalam repositori ini.
