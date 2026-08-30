# Arsitektur/ — Master Boilerplate Blueprint & Agent Skill

> **Jenis folder:** Standar arsitektur immutable, vendor-agnostic
> **Fungsi:** Master blueprint untuk membangun sistem *Company Profile + Dynamic CMS* berbasis FastAPI (backend) dan React + TypeScript (frontend)
> **Audiens:** AI Agent dan developer manusia yang akan membangun, mereplikasi, atau memelihara project bertipe ini

---

## 1. Folder Overview & Purpose

Folder ini adalah **cetak biru arsitektur yang dapat direplikasi** untuk sistem Company Profile + CMS milik perusahaan mana pun. Ia mendefinisikan satu stack, satu pola desain, dan satu kontrak komunikasi BE↔FE yang dipakai ulang di setiap project turunan — sehingga siapa pun yang mengerjakan project baru tidak perlu mengambil keputusan arsitektur dari nol, dan setiap project turunan tetap konsisten satu sama lain.

Folder ini **bukan** dokumentasi satu client tertentu. Ia tidak pernah menyebut nama perusahaan, domain, atau kredensial nyata — hanya placeholder (`{COMPANY_NAME}`, `{COMPANY_CODE}`, dst). Catatan spesifik client selalu hidup di `README.md` milik **root project client tersebut**, bukan di sini.

### Isi Folder

| File | Deskripsi |
|---|---|
| [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) | Spesifikasi arsitektur teknis: tech stack baku, pola desain backend (Modular Layered Architecture), **Dynamic CMS Data Model** (branding, navigasi, komposisi halaman, guardrail konten), protokol komunikasi BE↔FE (format response, autentikasi JWT httpOnly cookie, RBAC, error handling, CORS, upload, rate limiting), diagram alur data (Mermaid), katalog endpoint standar, prinsip arsitektur yang mengikat, dan playbook menambah modul baru |
| [`PROJECT-DIRECTORY-STRUCTURE.md`](PROJECT-DIRECTORY-STRUCTURE.md) | Pohon direktori BE & FE secara presisi, tanggung jawab tiap file/folder, konvensi penamaan (tabel, model, schema, endpoint, migration, permission key), katalog modul inti vs opsional, prosedur *provisioning* project client baru langkah-demi-langkah, dan standar `.gitignore` |
| `README.md` | File ini — index, panduan pemakaian, dan instruksi kerja untuk agent/developer |

**Urutan baca yang disarankan:** `README.md` ini → `ARCHITECTURE-SPEC.md` (paham *apa* dan *kenapa*) → `PROJECT-DIRECTORY-STRUCTURE.md` (paham *di mana* dan *bagaimana provisioning*).

---

## 2. Panduan untuk AI Agent

Bagian ini adalah instruksi kerja langsung. Bila kamu adalah AI agent yang diminta membangun, memperluas, atau mereplikasi sistem Company Profile + CMS, patuhi tiga aturan berikut tanpa pengecualian.

### Rule 1 — Immutable Blueprint

File `ARCHITECTURE-SPEC.md` dan `PROJECT-DIRECTORY-STRUCTURE.md` adalah **dokumen standar generik, vendor-agnostic**. Keduanya:

- **TIDAK BOLEH** diedit untuk memasukkan nama perusahaan, domain, warna brand, kredensial, atau detail apa pun yang spesifik satu client.
- **TIDAK BOLEH** ditambahi catatan "untuk project X, lakukan Y" — pengecualian per-client bukan bagian dari standar.
- Setiap kali kamu membangun project client baru dari blueprint ini, **catatan spesifik client wajib ditulis di `README.md` milik root project client tersebut** (bukan di folder `Arsitektur/` manapun — baik yang jadi sumber maupun yang disalin ke project baru).
- Jika kamu menemukan kebutuhan yang tampak arsitektural tapi ternyata hanya berlaku untuk satu client, itu bukan alasan mengedit dokumen ini — itu tanda kebutuhan tersebut harus diselesaikan di lapisan konfigurasi/data (lihat Rule 4 di §4), bukan di kode atau di dokumen standar.

### Rule 2 — Code Generation Guide

Struktur folder dan kategori file yang kamu hasilkan **wajib 100% mengikuti** `PROJECT-DIRECTORY-STRUCTURE.md`:

- Backend: pola Modular Layered Architecture (`app/core/`, `app/db/`, `app/models/`, `app/modules/<domain>/`) — setiap modul domain berisi lima file baku (`__init__.py`, `schemas.py`, `service.py`, `repository.py`, `router*.py`).
- Frontend: pemisahan tegas `src/api/` (publik) vs `src/admin/api/` (admin), `components/sections/` yang terdaftar di `sectionRegistry.ts`, dan admin CMS yang lazy-loaded terpisah dari bundle publik.
- Konvensi penamaan (tabel `snake_case` jamak, model `PascalCase` tunggal, endpoint `kebab-case`, dst) mengikuti tabel di `PROJECT-DIRECTORY-STRUCTURE.md` §2.7 tanpa improvisasi.
- Modul konten mengikuti katalog inti vs opsional di `PROJECT-DIRECTORY-STRUCTURE.md` §4 — jangan menciptakan pola modul baru yang menyimpang dari kontrak lima-file tersebut.

### Rule 3 — Protocol Adherence

Alur autentikasi, penanganan error, dan integrasi API yang kamu implementasikan **wajib 100% mengikuti** `ARCHITECTURE-SPEC.md`:

- **Autentikasi:** JWT disimpan di **httpOnly cookie**, bukan `Authorization: Bearer` header, bukan `localStorage`. Refresh token dengan mekanisme single-flight. RBAC dua lapis (`require_roles` untuk aksi superadmin-only, `require_permission` untuk permission yang dapat dikonfigurasi lewat Roles page).
- **Format response:** sukses = payload langsung (empat bentuk baku: objek tunggal, `{total, items}`, array polos, `{message}`); error = selalu di bawah kunci `detail` (string untuk `HTTPException`, array untuk validasi Pydantic 422).
- **Guardrail konten:** batas panjang teks dan jumlah item ditegakkan di backend (Pydantic + service layer), dicerminkan di frontend sebagai kenyamanan UI — bukan sebaliknya.
- **Field snake_case** di seluruh payload API, tanpa transformasi ke camelCase di FE.
- Jangan mengganti pola-pola ini dengan preferensi pribadi (mis. Bearer token, envelope `{success, data}`, atau localStorage untuk token) — itu bukan pilihan gaya, melainkan keputusan keamanan dan konsistensi yang sudah ditetapkan.

Jika instruksi dari user tampak bertentangan dengan Rule 1–3, **tanyakan atau tandai konfliknya secara eksplisit** sebelum melanjutkan — jangan diam-diam menyimpang dari blueprint atau diam-diam mengedit dokumen standar untuk membenarkan penyimpangan.

---

## 3. Panduan Replikasi untuk Perusahaan Baru — Ringkasan 5 Langkah

Prosedur lengkap (dengan perintah siap-pakai) ada di `PROJECT-DIRECTORY-STRUCTURE.md` §5 ("How to Provision a New Company Project"). Ringkasannya:

| # | Langkah | Rujukan detail |
|---|---|---|
| 1 | **Definisikan placeholder perusahaan** — isi `{COMPANY_NAME}`, `{COMPANY_SHORT}`, `{COMPANY_CODE}`, `{ADMIN_ROUTE}` (wajib diacak, jangan `admin`), `{PRIMARY_COLOR}`, `{ACCENT_COLOR}`, `{ADMIN_EMAIL}`, dll sebelum menyentuh kode | `ARCHITECTURE-SPEC.md` — daftar placeholder di bagian pembuka; `PROJECT-DIRECTORY-STRUCTURE.md` §5.2 |
| 2 | **Setup direktori & salin template kode** — salin `BE/`, `FE/`, dan `Arsitektur/` dari boilerplate; jangan salin `venv/`, `node_modules/`, `dist/`, `.env`, atau file media upload | `PROJECT-DIRECTORY-STRUCTURE.md` §5.3, §1 |
| 3 | **Konfigurasi environment & keamanan** — isi `BE/.env` (khususnya `DATABASE_URL`, `JWT_SECRET` unik per client, `COOKIE_SECURE`) dan `FE/.env.development` / `.env.production` | `ARCHITECTURE-SPEC.md` §5.1, §5.7; `PROJECT-DIRECTORY-STRUCTURE.md` §5.6 |
| 4 | **Eksekusi migrasi & seeding** — `alembic upgrade head`, lalu `python seed_initial_data.py` (identitas: role + superadmin awal, idempoten); seed konten placeholder terpisah dan mudah dibuang | `ARCHITECTURE-SPEC.md` §3.4–3.5; `PROJECT-DIRECTORY-STRUCTURE.md` §5.7–5.9 |
| 5 | **Modulasi fitur** — 8 modul inti (`auth`, `users`, `roles`, `media`, `branding`, `company`, `pages`, `legal`) selalu aktif; pilih modul opsional yang relevan (`articles`, `portfolio`, `highlights`, `timeline`, `services`, `products`, `team`, `testimonials`, `faq`, `careers`, `contact_form`) dan **hapus tuntas** yang tidak dipakai — jangan dibiarkan menganggur | `ARCHITECTURE-SPEC.md` §4.6; `PROJECT-DIRECTORY-STRUCTURE.md` §4 |

Setelah kelima langkah selesai, jalankan checklist verifikasi end-to-end di `PROJECT-DIRECTORY-STRUCTURE.md` §5.12 sebelum menyatakan project baru siap, dan **buat `README.md` di root project client** berisi hasil pengisian placeholder di atas beserta catatan operasional (kredensial, cara menjalankan, environment variable) — mengikuti pemisahan tanggung jawab dokumen di §4 bawah ini.

---

## 4. Aturan Pemeliharaan & Contributor Rules

### 4.1 Kapan Folder Ini Boleh Diperbarui

Folder `Arsitektur/` **hanya boleh diubah** ketika ditemukan peningkatan standar yang bersifat **global dan generik** — berlaku untuk *setiap* project turunan, bukan hanya satu client. Contoh yang sah:

- Pola keamanan baru yang seharusnya diadopsi semua project (mis. penyempurnaan alur refresh token, penambahan security header baku).
- Modul inti baru yang ternyata dibutuhkan hampir semua company profile (mis. modul `careers` naik status dari opsional menjadi inti).
- Perbaikan konvensi penamaan atau struktur folder yang menyederhanakan replikasi.
- Koreksi terhadap ketidakkonsistenan atau kesalahan di dalam dokumen itu sendiri.

**Bukan alasan yang sah** untuk mengubah folder ini:

- Kebutuhan fitur yang hanya diminta satu client tertentu.
- Preferensi gaya kode dari satu developer/agent, tanpa dampak arsitektural.
- Penyesuaian branding, warna, atau teks — itu selalu masuk ke lapisan data (§4.2) atau `README.md` project client, tidak pernah ke `Arsitektur/`.

Setiap perubahan pada folder ini berdampak ke **seluruh project turunan di masa depan** — perlakukan sebagai perubahan pada kontrak bersama, bukan patch lokal.

### 4.2 Dua Lapis Konfigurasi — Jangan Tertukar

Blueprint ini sengaja memisahkan dua mekanisme "kustomisasi tampilan" yang sering disalahpahami sebagai satu hal:

| | **Build-time Theme Tokens** | **Runtime Dynamic CMS Settings** |
|---|---|---|
| **Contoh** | `FE/src/styles/tokens.css` — skala spacing, radius, tipografi, palet netral, breakpoint | `branding_settings` di database — nama perusahaan, logo, favicon, warna brand, metadata SEO; `navigation_items` — menu |
| **Siapa yang mengubah** | **Developer**, saat provisioning project (§3 langkah 1–2) | **Client**, kapan saja lewat Admin CMS |
| **Kapan berlaku** | Saat `npm run build` — statis sampai di-build ulang | Saat request — dibaca dari DB tiap kali, langsung terlihat tanpa deploy |
| **Mendefinisikan** | *Sistem desain*: struktur visual yang mengunci layout tetap rapi | *Identitas brand*: warna, aset, dan teks yang mengisi sistem desain tersebut |
| **Analogi** | Kerangka & aturan tata letak | Cat dan label yang ditempel di atas kerangka |

**Aturan pemakaian:** komponen React tidak boleh menulis nilai warna literal — selalu `var(--brand-primary)`, dst. Nilai `--brand-primary` di `tokens.css` hanyalah fallback sebelum branding termuat; nilai sebenarnya disuntikkan runtime dari `branding_settings` lewat `BrandingContext`. Detail kontrak dan contoh kode lengkap ada di `ARCHITECTURE-SPEC.md` §4.3 dan `PROJECT-DIRECTORY-STRUCTURE.md` §3.3–3.5.

Tertukarnya dua lapis ini adalah kesalahan paling umum saat re-theme: menulis warna brand langsung ke `tokens.css` alih-alih ke `branding_settings` membuat client kehilangan kontrol — mereka harus menghubungi developer untuk mengubah warna, padahal itu seharusnya bisa mereka lakukan sendiri lewat CMS (melanggar prinsip *"setiap Save harus berdampak"*, `ARCHITECTURE-SPEC.md` §8).

### 4.3 Pemisahan Tanggung Jawab Dokumentasi

| Jenis catatan | Ditulis di |
|---|---|
| Standar arsitektur, pola desain, kontrak API yang berlaku untuk semua project | `Arsitektur/ARCHITECTURE-SPEC.md` |
| Struktur folder, konvensi penamaan, katalog modul, prosedur provisioning generik | `Arsitektur/PROJECT-DIRECTORY-STRUCTURE.md` |
| Cara memakai kedua dokumen di atas | `Arsitektur/README.md` (file ini) |
| Nama perusahaan, kredensial, domain, modul aktif, gap implementasi — **khusus satu project client** | `README.md` di **root project client tersebut** |

Bila kamu (agent atau developer) sedang mengerjakan project client dan menemukan sesuatu yang perlu dicatat, tanyakan dulu: *"Apakah ini berlaku untuk semua project turunan blueprint ini, atau hanya untuk client ini?"* Jawabannya menentukan file mana yang diedit. Salah menaruh catatan membuat blueprint tidak lagi bisa dipercaya sebagai standar netral, atau membuat catatan penting client hilang saat blueprint disalin ulang ke project berikutnya.
