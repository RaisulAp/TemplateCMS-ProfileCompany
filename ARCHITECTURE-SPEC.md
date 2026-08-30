# ARCHITECTURE SPEC — Company Profile + CMS System

> **Jenis dokumen:** Master Template / System Blueprint (bukan dokumentasi satu project)
> **Cakupan:** Website Company Profile + Admin CMS + Backend API, untuk **perusahaan mana pun**
> **Versi template:** 2.0 · **Sifat:** Preskriptif — dokumen ini adalah *standar yang harus diikuti*, bukan catatan atas kode yang sudah ada
> **Dokumen pendamping:** [`PROJECT-DIRECTORY-STRUCTURE.md`](PROJECT-DIRECTORY-STRUCTURE.md) — struktur folder, standar kode, dan panduan provisioning project baru

---

## Cara Memakai Dokumen Ini

Dokumen ini adalah **blueprint arsitektur yang dapat direplikasi**. Ia mendefinisikan satu stack, satu pola, dan satu kontrak komunikasi yang dipakai ulang untuk setiap client company — sehingga developer yang mengerjakan project baru tidak perlu mengambil keputusan arsitektur dari nol.

**Alur pemakaian:**

```
1. Baca dokumen ini      → pahami stack, pola, dan kontrak yang mengikat
2. Baca PROJECT-DIRECTORY-STRUCTURE.md §5  → provisioning project client baru
3. Ganti seluruh placeholder di bawah dengan identitas client
4. Aktifkan/nonaktifkan modul konten opsional (§4.6) sesuai kebutuhan client
5. Implementasikan mengikuti kontrak di §3 dan §5 — jangan menyimpang diam-diam
```

### Daftar Placeholder

Setiap token di bawah **wajib diganti** saat provisioning. Selama masih ada `{...}` yang tersisa di kode atau konfigurasi, project belum siap dijalankan.

| Placeholder | Arti | Contoh nilai |
|---|---|---|
| `{COMPANY_NAME}` | Nama lengkap/legal perusahaan client | `PT Acme Solusi Digital` |
| `{COMPANY_SHORT}` | Nama pendek untuk UI & judul | `Acme` |
| `{COMPANY_CODE}` | Slug lowercase — dipakai untuk nama DB, user DB, nama paket | `acme` |
| `{SITE_DOMAIN}` | Domain situs publik | `acme.co.id` |
| `{API_DOMAIN}` | Domain API (bila dipisah dari situs) | `api.acme.co.id` |
| `{ADMIN_ROUTE}` | Segmen path Admin CMS — **wajib diacak per client** | `panel-acme` |
| `{ADMIN_EMAIL}` | Email superadmin awal | `admin@acme.co.id` |
| `{API_TITLE}` | Judul OpenAPI | `Acme API` |
| `{PRIMARY_COLOR}` | Warna brand utama | `#1E4DD8` |
| `{ACCENT_COLOR}` | Warna aksen brand | `#F0A500` |

> 🔒 **`{ADMIN_ROUTE}` bukan keamanan, tapi tetap wajib diacak.** Path admin yang seragam di semua client (`/admin`) menjadikan seluruh portofolio project satu target scan yang sama. Keamanan sesungguhnya tetap dari autentikasi + RBAC (§5.3).

---

## Daftar Isi

1. [System Overview](#1-system-overview)
2. [Default Enterprise Boilerplate Stack](#2-default-enterprise-boilerplate-stack)
3. [Backend Architecture & Design Patterns](#3-backend-architecture--design-patterns)
4. [Dynamic CMS Data Model](#4-dynamic-cms-data-model)
5. [Frontend–Backend Communication Protocol](#5-frontendbackend-communication-protocol)
6. [Data Flow Sequence](#6-data-flow-sequence)
7. [Katalog Endpoint Standar](#7-katalog-endpoint-standar)
8. [Prinsip Arsitektur yang Mengikat](#8-prinsip-arsitektur-yang-mengikat)
9. [Extension Playbook](#9-extension-playbook--menambah-modul-konten-baru)
10. [Best Practice Guidelines](#10-best-practice-guidelines)

---

## 1. System Overview

### 1.1 Filosofi Sistem

Sistem ini adalah **Company Profile berbasis CMS** dengan filosofi inti:

> **"CMS-grade flexibility with fixed-layout safety."**

Tim marketing client (non-teknis) dapat mengelola seluruh konten, branding, dan susunan halaman — namun **tidak memiliki kemampuan teknis untuk merusak desain**. Layout, grid, dan CSS dikunci developer; batasan konten (panjang teks, jumlah item, format media) ditegakkan di **backend**, bukan sekadar disarankan di UI.

| Client **boleh** | Client **tidak boleh** |
|---|---|
| Mengedit seluruh teks, gambar, link, ikon (dari set tetap) | Membuat jenis seksi/komponen baru |
| Menambah/menghapus item koleksi dalam batas min–max | Membuat halaman baru dari nol |
| Mengurutkan item & seksi via drag-and-drop | Mengubah layout, grid, spacing, atau CSS |
| Menyembunyikan/menampilkan seksi | Memakai warna di luar palet brand |
| Mengatur branding (logo, palet, metadata SEO, favicon) | Melanggar batas panjang/jumlah/format media |
| Menyusun menu navigasi dari halaman yang tersedia | Menulis URL internal bebas |

### 1.2 Topologi Sistem

Tiga area logis dalam dua artefak deploy:

| Area Logis | Peran | Artefak |
|---|---|---|
| **Public Site** | Website company profile untuk pengunjung anonim | `FE/dist` (React SPA) |
| **Admin CMS** | Panel pengelolaan konten di route `/{ADMIN_ROUTE}/*` | Bundle yang sama, lazy-loaded terpisah |
| **Backend API** | REST API + penyaji SPA + meta injection + media | `BE/` (FastAPI/Uvicorn) |

**Keputusan deployment default: FE disajikan oleh FastAPI dalam satu proses.**

| Keuntungan | Penjelasan |
|---|---|
| Meta injection jadi trivial | Satu catch-all membaca `dist/index.html`, menyuntik meta dari DB — data sudah ada di proses yang sama |
| Satu origin | CORS praktis tidak diperlukan di produksi |
| Satu artefak deploy | Satu server, satu proses, satu konfigurasi — biaya operasional minimal per client |

**Trade-off yang diakui:** FastAPI kurang efisien dibanding Nginx/CDN untuk file statis. Untuk company profile dengan trafik rendah–menengah ini bukan masalah nyata. **Jalur peningkatan bila trafik tumbuh:** letakkan CDN/Nginx di depan untuk `/assets/*` (file ber-hash, cache selamanya), sementara **entry point HTML tetap dilayani FastAPI** agar meta injection tetap berfungsi.

```
                    ┌──────────────────────────────────────────────┐
   Pengunjung  ───► │            FastAPI (Uvicorn)                 │
   Publik           │                                              │
                    │  /api/v1/public/*   ← tanpa auth             │
   Admin CMS   ───► │  /api/v1/auth/*     ← login/refresh/logout   │
   /{ADMIN_ROUTE}   │  /api/v1/admin/*    ← cookie JWT + RBAC      │
                    │  /media/*           ← StaticFiles (upload)   │
   Crawler /   ───► │  /assets/*          ← Vite build, immutable  │
   Social bot       │  /robots.txt, /sitemap.xml                   │
                    │  /{full_path:path}  ← SPA + meta injection   │
                    └───────────────────┬──────────────────────────┘
                                        │  SQLAlchemy 2.x async
                                        ▼
                              ┌───────────────────┐
                              │  PostgreSQL 14+   │
                              │  (asyncpg driver) │
                              └───────────────────┘
```

Di **development**, FE dan BE berjalan terpisah (Vite `:5173` ↔ Uvicorn `:8000`) dan CORS aktif.

---

## 2. Default Enterprise Boilerplate Stack

Stack di bawah adalah **default yang ditetapkan** untuk seluruh project company profile. Menyimpang dari stack ini memerlukan justifikasi tertulis — bukan preferensi.

### 2.1 Backend Stack

| Lapisan | Teknologi | Alasan penetapan |
|---|---|---|
| Web framework | **FastAPI** (async) | OpenAPI otomatis, dependency injection untuk RBAC, validasi Pydantic terintegrasi |
| ASGI server | **Uvicorn** (`[standard]`) | Standar de-facto untuk FastAPI; produksi selalu di belakang reverse proxy TLS |
| ORM | **SQLAlchemy 2.x** (`[asyncio]`) | Typed query API modern; async penuh sejalan dengan FastAPI |
| DB driver | **asyncpg** | Driver async tercepat untuk PostgreSQL |
| Database | **PostgreSQL 14+** | Dibutuhkan: tipe `JSON`/`JSONB`, FK `RESTRICT`, index parsial |
| Migration | **Alembic** | Migrasi berversi, linear, reversibel — prasyarat replikasi antar client |
| Validasi & Settings | **Pydantic v2** + **pydantic-settings** | Satu mekanisme untuk validasi request *dan* konfigurasi env |
| JWT | **PyJWT** | Token HS256 disimpan di httpOnly cookie |
| Password hashing | **passlib[bcrypt]** + **bcrypt** | Standar industri, cost factor teruji |
| Upload multipart | **python-multipart** | Prasyarat `UploadFile`/`Form` |
| Validasi email | **email-validator** | Backing `EmailStr` |
| Image metadata | **Pillow** | Baca dimensi + EXIF transpose (mencegah CLS di FE) |
| Sanitasi HTML | **nh3** | Allowlist ketat untuk rich text tersimpan |
| Rate limiting | **slowapi** | Per-IP token bucket, override per-route |

**Runtime:** Python 3.10+.

> **Aturan versi:** `requirements.txt` **wajib mengunci versi eksak** (`fastapi==0.139.0`, bukan `fastapi>=0.139`). Project client yang di-provision enam bulan terpisah harus menghasilkan environment yang identik.

### 2.2 Frontend Stack

| Lapisan | Teknologi | Alasan penetapan |
|---|---|---|
| Build tool | **Vite** | Dev server cepat, output ber-hash konten (prasyarat cache `immutable`) |
| UI runtime | **React 19** | `Suspense` + `lazy` untuk memisahkan bundle publik dan admin |
| Bahasa | **TypeScript** | `tsc -b` sebelum build — ketidakcocokan dengan kontrak API gagal saat build, bukan saat runtime |
| Routing | **react-router-dom** | `BrowserRouter` + SPA fallback dari FastAPI |
| Styling | **Tailwind CSS v4** | Token brand via CSS variables — satu titik ganti tema per client |
| Rich text editor | **TipTap** (`starter-kit`, `link`, `underline`, `text-align`) | Output HTML-nya harus **persis** sepadan dengan allowlist sanitizer BE |
| Drag & drop | **@dnd-kit** | Reorder tanpa pernah menampilkan `sort_order` sebagai input angka |
| Toast | **sonner** | Feedback aksi CMS |
| Ikon | **lucide-react** | Closed-set icon picker, bukan input teks nama ikon |
| Linting | **ESLint** (flat config) + `typescript-eslint` + `react-hooks` | — |

**Karakteristik wajib FE:** satu build menghasilkan dua area. Public site di `/`, Admin CMS di `/{ADMIN_ROUTE}/*` dan **lazy-loaded per halaman** (import individual, bukan barrel `export *`) sehingga pengunjung publik tidak pernah mengunduh chunk Admin CMS.

---

## 3. Backend Architecture & Design Patterns

### 3.1 Pola Arsitektur: Modular Layered Architecture

Backend menerapkan **Layered Architecture yang dimodularisasi per domain** (*Modular Monolith* / *package-by-feature*) — **bukan** MVC, bukan Clean Architecture penuh.

Perbedaan kunci dari layout FastAPI konvensional: **tidak ada** folder global `crud/`, `services/`, atau `routers/` yang menampung semua domain. Sebagai gantinya, **setiap domain adalah satu paket mandiri**.

```
app/
├── core/        ← Cross-cutting concerns (config, security, RBAC, sanitasi, cache, SEO, rate limit)
├── db/          ← Declarative Base + engine/session factory + dependency get_db
├── models/      ← SQLAlchemy ORM models (dishare lintas modul)
└── modules/     ← Satu paket per domain bisnis, self-contained:
    └── <domain>/
        ├── __init__.py     ← Public surface modul
        ├── router*.py      ← HTTP: routing, auth dependency, mapping error
        ├── schemas.py      ← Kontrak I/O (Pydantic)
        ├── service.py      ← Business logic, sanitasi, aturan lintas-entitas
        └── repository.py   ← Data access: query, eager-loading, transaksi
```

**Aturan ketergantungan (searah, tidak boleh dibalik):**

```
router → service → repository → models → db
   ↘        ↘          ↘
    └──── core (config, security, sanitize, content_limits) ────┘
```

- `router` **tidak boleh** memanggil `repository` langsung, dan **tidak boleh** menulis query SQLAlchemy.
- `repository` **tidak boleh** meng-import `fastapi` (kecuali domain exception murni Python).
- Model ORM **dishare lintas modul**; `schemas.py` **tidak boleh** dishare antar modul.

**Kenapa modular, bukan folder global:** menambah modul konten baru untuk kebutuhan client tertentu = menambah **satu folder** + satu baris `include_router`. Menghapus modul yang tidak dipakai client = menghapus **satu folder** + satu baris. Inilah yang membuat arsitektur ini plug-and-play antar perusahaan.

### 3.2 Alur Data Internal

```
HTTP Request
    │
    ▼
[ Middleware Stack ]  (urutan registrasi wajib)
    │  1. RateLimitMiddleware      → per-IP (default global; login lebih ketat)
    │  2. CORSMiddleware           → allow_origins dari env, allow_credentials=True
    │  3. PublicApiCacheMiddleware → ETag + Cache-Control untuk GET /api/v1/public/*
    ▼
[ Router ]  app/modules/<domain>/router*.py
    │  • Depends(get_db)                     → inject AsyncSession
    │  • Depends(get_current_user_with_role) → identitas dari cookie JWT
    │  • Depends(require_permission("…"))    → RBAC gate
    │  • Pydantic request schema             → validasi + guardrail panjang teks
    ▼
[ Service ]  service.py
    │  • Business rules (sanitize_html sebelum simpan, batas min/max item)
    │  • Orkestrasi lintas repository
    ▼
[ Repository ]  repository.py
    │  • select()/insert/update via AsyncSession
    │  • selectinload() eager-loading (WAJIB)
    │  • commit() + re-fetch (bukan refresh()) bila ada server_default/onupdate
    ▼
[ SQLAlchemy ORM ]  →  asyncpg  →  PostgreSQL
    │
    ▼
[ Response ]  Pydantic response_model (from_attributes=True)  →  JSON
```

### 3.3 Empat Konvensi Implementasi yang Mengikat

Dilanggar = bug senyap yang mahal dilacak. Terapkan di setiap project client tanpa kecuali.

**1. Eager-loading wajib.**
Async engine SQLAlchemy tidak dapat lazy-load relationship saat serialisasi respons. Setiap repository yang mengekspos relationship harus memakai `selectinload(...)`, termasuk berantai:

```python
LOAD_OPTIONS = (
    selectinload(Article.images).selectinload(ArticleImage.media),
    selectinload(Article.category),
    selectinload(Article.tags),
)
```

**2. Re-fetch, bukan `refresh()`.**
Kolom dengan `server_default`/`onupdate` (mis. `updated_at`) dan relationship tidak ikut ter-refresh oleh `db.refresh()`. Setelah `commit()`, lakukan `return await self.get_by_id(obj.id)`.

**3. Sanitasi saat menulis, bukan saat merender.**
`sanitize_html()` dipanggil di **service layer** pada setiap penulisan field rich text. Sanitasi hanya saat render meninggalkan payload mentah di database untuk setiap jalur pembaca lain (export, feed, API pihak ketiga).

**4. Urutan registrasi route di `main.py` tidak boleh diubah.**
Catch-all SPA (`@app.get("/{full_path:path}")`) **wajib** terdaftar paling akhir — setelah seluruh API router dan mount `/media` + `/assets`. Catch-all yang terdaftar lebih awal akan menelan `/api/*` dan mematikan seluruh backend.

### 3.4 Strategi Database Migration

**Konfigurasi baku:**

- `alembic.ini` → `script_location = migrations`; `sqlalchemy.url` sengaja **dikosongkan**.
- `migrations/env.py` → URL diambil dari `settings.DATABASE_URL` (satu sumber kebenaran dengan aplikasi). Mode online memakai `create_async_engine` + `connection.run_sync(...)`. `target_metadata = Base.metadata`, dan `app/db/base.py` meng-import **seluruh** model agar `--autogenerate` melihat semuanya.

**Konvensi revisi (wajib):**

| Aspek | Aturan | Contoh |
|---|---|---|
| Nama file | `NNNN_<snake_case_deskriptif>.py`, 4 digit berurutan | `0012_create_portfolio_groups.py` |
| `revision` | String numerik stabil | `revision = '012'` |
| `down_revision` | Revisi tepat sebelumnya | `down_revision = '011'` |
| Topologi | **Linear, tanpa branch.** Selalu satu head | `001 → 002 → … → NNN` |
| `downgrade()` | **Wajib diisi** dan benar-benar reversibel | — |
| Docstring | Menjelaskan *kenapa*, bukan hanya *apa* — terutama migrasi data | — |

**Fase migrasi yang direkomendasikan untuk project baru** — memisahkan fase membuat urutan pembuatan tabel bebas dari urutan dependensi FK:

| Fase | Isi |
|---|---|
| **A. Tabel inti** | Identitas (`roles`, `users`, `refresh_tokens`), media (`media_assets`), konten (`articles`, dst), branding & navigasi |
| **B. Foreign key** | Seluruh FK ditambahkan terpisah setelah semua tabel ada |
| **C. Index** | Index pada kolom yang di-filter/di-sort (`slug`, `status`, `published_at`, `sort_order`) |
| **D. Seed struktural** | Baris `page_sections` per halaman, baris singleton default, permission awal |
| **E. Evolusi fitur** | Perubahan berikutnya sepanjang umur project |

**Perintah operasional:**

```bash
alembic upgrade head                                   # terapkan seluruh migrasi
alembic revision --autogenerate -m "add services"      # generate dari perubahan model
alembic revision -m "backfill slugs"                   # revisi kosong untuk migrasi data
alembic current                                        # posisi saat ini
alembic history                                        # riwayat
alembic downgrade -1                                   # rollback satu langkah
```

> ⚠️ `--autogenerate` **tidak** mendeteksi: perubahan nama kolom (terbaca drop+add), perubahan `server_default`, constraint `CHECK`, dan sebagian perubahan tipe. **Selalu baca file hasil generate sebelum menjalankannya.**

### 3.5 Strategi Database Seeding

`seed_initial_data.py` adalah **bootstrap sekali jalan** yang dieksekusi **setelah** `alembic upgrade head`.

**Kenapa harus di luar API layer:** setiap endpoint pembuatan admin mensyaratkan superadmin yang sudah ada untuk memanggilnya. Tidak ada jalur lain membuat akun pertama pada database kosong — masalah *chicken-and-egg* klasik.

**Pemisahan tanggung jawab seeding (penting untuk replikasi):**

| Jenis data | Di mana di-seed | Alasan |
|---|---|---|
| **Identitas** — role built-in + superadmin pertama | `seed_initial_data.py` | Bergantung pada kredensial env, berbeda tiap client |
| **Struktural** — baris `page_sections`, singleton kosong, permission catalog | **Migration** | Harus reprodusibel identik di setiap environment; tidak boleh dibuat lewat API |
| **Konten placeholder** — teks & gambar contoh perusahaan | `seed_company_content.py` (opsional, terpisah) | Berbeda total tiap client; harus mudah dibuang |

**Sifat wajib:** seluruh skrip seed harus **idempoten** — setiap entitas dicek `SELECT` sebelum dibuat, sehingga aman dijalankan ulang setelah migrasi baru.

```bash
python seed_initial_data.py
# → Roles created: superadmin, admin, editor
# → Superadmin created: {ADMIN_EMAIL}
# → Ganti password ini segera setelah login pertama.
```

---

## 4. Dynamic CMS Data Model

Bab ini adalah inti *"generik & dinamis"*: bagaimana satu skema database melayani perusahaan mana pun tanpa perubahan kode.

### 4.1 Keputusan Arsitektur: Typed Tables + Section Registry

> **DITOLAK:** Page builder berbasis JSON blocks.
> **DIPILIH:** Typed tables + Section Registry tipis.

**Alasan penolakan JSON block builder:** JSON blob tidak dapat di-query, validasi berpindah dari database ke aplikasi, migrasi skema block harus ditulis manual sebagai script rapuh, dan type-safety end-to-end (Pydantic → TypeScript) hilang.

Yang paling menentukan: **block builder justru merusak janji utama sistem ini.** Semakin generik struktur datanya, semakin lemah guardrail-nya. **Fleksibilitas dan pengamanan desain berbanding terbalik.**

Fleksibilitas antar-perusahaan dicapai lewat jalur lain: **modul konten yang plug-and-play** (§4.6) dan **registry seksi** (§4.5) — bukan lewat struktur data yang serba-bebas.

### 4.2 Model Lima Lapis

Setiap tabel dalam sistem masuk **tepat satu** kategori:

```
┌─────────────────────────────────────────────────────┐
│  LAPIS 0 — BRANDING & IDENTITY                      │
│  branding_settings, navigation_items                │
│  Identitas visual + navigasi, dikonfigurasi client  │
└─────────────────────────────────────────────────────┘
                        ↓ membungkus
┌─────────────────────────────────────────────────────┐
│  LAPIS 1 — KOMPOSISI                                │
│  page_sections  (urutan & visibilitas seksi)        │
└─────────────────────────────────────────────────────┘
                        ↓ merujuk section_key ke
┌─────────────────────────────────────────────────────┐
│  TIPE A — Singleton Section                         │
│  1 baris, field tetap, edit-only                    │
├─────────────────────────────────────────────────────┤
│  TIPE B — Ordered Collection                        │
│  N baris, sort_order, CRUD dengan batas min/max     │
├─────────────────────────────────────────────────────┤
│  TIPE C — Content Type                              │
│  Siklus hidup penuh: draft → published, SEO, relasi │
└─────────────────────────────────────────────────────┘
```

| Lapis/Tipe | Karakteristik | Operasi Admin | Contoh tabel |
|---|---|---|---|
| **Branding & Identity** | Konfigurasi visual & navigasi | Edit (branding), CRUD terbatas (navigasi) | `branding_settings`, `navigation_items` |
| **Komposisi** | Menyimpan **susunan**, bukan konten | `PATCH sort_order`, `PATCH is_visible` — **tanpa CREATE/DELETE** | `page_sections` |
| **Tipe A — Singleton** | Tepat 1 baris | Edit-only | `company_info`, `hero_section`, `highlights_section`, `timeline_section`, `contact_section`, `footer_section` |
| **Tipe B — Collection** | N baris ber-`sort_order` | CRUD + reorder, dibatasi min/max | `trust_strip_items`, `hero_stats`, `hero_features`, `timeline_items`, `highlight_items`, `portfolio_groups`, `portfolio_logos`, `contact_channels` |
| **Tipe C — Content Type** | Draft → published, SEO, relasi | CRUD + publish + media + kategori/tag | `articles`, `article_images`, `categories`, `tags`, `article_tags`, `legal_documents` |
| *(Pendukung)* | Identitas, media, audit | — | `users`, `roles`, `refresh_tokens`, `media_assets` |

### 4.3 Lapis Branding — Identitas Visual per Client

Tabel singleton `branding_settings` menjadikan identitas perusahaan **data**, bukan kode. Inilah yang memungkinkan satu codebase melayani banyak client tanpa fork.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `company_name` | string | `{COMPANY_NAME}` — dipakai di `<title>`, footer, JSON-LD `Organization` |
| `company_short_name` | string | `{COMPANY_SHORT}` — untuk ruang sempit (header mobile) |
| `tagline` | string, nullable | Slogan singkat |
| `logo_media_id` | FK → `media_assets` | Logo utama (mode terang) |
| `logo_dark_media_id` | FK → `media_assets`, nullable | Logo mode gelap |
| `favicon_media_id` | FK → `media_assets`, nullable | Favicon |
| `og_image_media_id` | FK → `media_assets`, nullable | Fallback gambar Open Graph |
| `primary_color` | string(7) | Hex `{PRIMARY_COLOR}` — **divalidasi terhadap format hex**, bukan input bebas |
| `accent_color` | string(7) | Hex `{ACCENT_COLOR}` |
| `theme_mode_default` | enum | `light` \| `dark` \| `system` |
| `meta_title_template` | string | mis. `"{page} — {COMPANY_SHORT}"` |
| `meta_description_default` | text | Deskripsi fallback untuk halaman tanpa deskripsi sendiri |
| `social_links` | JSON | Array `{platform, url}` — `platform` dari himpunan tertutup |
| `updated_by`, `updated_at` | FK, datetime | Jejak audit |

**Kontrak konsumsi warna di FE:** `primary_color`/`accent_color` **tidak** disuntikkan sebagai style inline di komponen. Keduanya di-set satu kali sebagai **CSS custom property** di elemen root:

```ts
document.documentElement.style.setProperty('--brand-primary', branding.primary_color);
document.documentElement.style.setProperty('--brand-accent', branding.accent_color);
```

Seluruh CSS/Tailwind kemudian merujuk `var(--brand-primary)`. Konsekuensinya: mengganti warna brand client adalah **satu perubahan data**, bukan perubahan kode.

> **Guardrail warna:** client memilih dari **palet brand yang disediakan**, bukan color picker hex bebas. Input bebas adalah lubang tempat desain bocor (Prinsip 3, §8). Bila client memang memerlukan hex bebas, validasi kontras (WCAG AA) wajib ditegakkan di backend.

### 4.4 Lapis Navigasi — Menu yang Dikonfigurasi Client

Tabel `navigation_items` (Tipe B) menggantikan menu hardcoded:

| Kolom | Keterangan |
|---|---|
| `id` | PK |
| `location` | Himpunan tertutup: `header`, `footer_primary`, `footer_secondary` |
| `label` | Teks tampil (dibatasi `NAV_LABEL_MAX`) |
| `target_type` | Himpunan tertutup: `page`, `section_anchor`, `external`, `document` |
| `target_value` | Slug halaman / `section_key` / URL / id dokumen legal |
| `sort_order` | Urutan (drag-and-drop) |
| `is_visible` | Toggle tampil |
| `parent_id` | FK self, nullable — mendukung dropdown satu tingkat |

> **Aturan closed-set:** `target_value` untuk `target_type='page'` **divalidasi terhadap daftar halaman yang benar-benar ada**, bukan diterima sebagai teks bebas. Menu yang menunjuk ke halaman tidak ada adalah 404 yang dibuat sendiri oleh CMS.

### 4.5 Lapis Komposisi — `page_sections` + Section Registry

Tabel `page_sections` menyimpan **susunan**, bukan konten.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | PK | |
| `page_slug` | string | Himpunan tertutup: `home`, `about`, `articles`, `legal`, … |
| `section_key` | string | Himpunan tertutup — **harus cocok dengan registry komponen di FE** |
| `sort_order` | int | Urutan tampil |
| `is_visible` | bool | Toggle tampil/sembunyi |
| `overrides` | JSON, nullable | Opsi presentasi minor dari daftar tertutup (mis. varian background) |
| `updated_by`, `updated_at` | | Jejak audit |

**Constraint wajib:** `UNIQUE (page_slug, section_key)` — satu seksi hanya boleh muncul sekali per halaman. Tanpa ini, layout dapat rusak akibat seksi ganda.

**Aturan penegakan paling penting di lapisan ini:**

> Baris `page_sections` **hanya dibuat lewat migration oleh Developer.**
> API Admin hanya menyediakan `PATCH sort_order` dan `PATCH is_visible`.
> **Tidak ada endpoint CREATE maupun DELETE untuk `page_sections`.**

**Section Registry (sisi FE)** adalah separuh lain dari kontrak ini: peta `section_key → komponen React`. Sebuah `section_key` yang tidak memiliki entri di registry akan **di-skip diam-diam** (fail-closed, bukan crash).

```ts
export const SECTION_REGISTRY: Record<string, ComponentType> = {
  hero:         HeroSection,
  trust_strip:  TrustStripSection,
  metrics:      MetricsSection,
  highlights:   HighlightsSection,     // "Why Us" / value proposition
  timeline:     TimelineSection,       // company journey / milestones
  services:     ServicesSection,       // opsional
  portfolio:    PortfolioSection,      // projects / clients
  articles:     ArticlesSection,       // blog / news
  testimonials: TestimonialsSection,   // opsional
  team:         TeamSection,           // opsional
  faq:          FaqSection,            // opsional
  contact:      ContactSection,
};
```

### 4.6 Modul Konten Plug-and-Play

Modul di bawah adalah **katalog standar**. Setiap project client mengaktifkan hanya yang relevan — sisanya **dihapus seluruh foldernya**, bukan dibiarkan mati.

#### Modul Inti (selalu aktif)

| Modul | Tabel | Endpoint publik | Kegunaan |
|---|---|---|---|
| `auth` | `users`, `roles`, `refresh_tokens` | — | Login, refresh, RBAC |
| `branding` | `branding_settings`, `navigation_items` | `/public/branding`, `/public/navigation` | Identitas visual & menu |
| `company` | `company_info`, `hero_section`, `hero_stats`, `hero_features`, `trust_strip_items`, `footer_section` | `/public/company-info`, `/public/hero`, `/public/footer` | Profil dasar & hero |
| `pages` | `page_sections` | `/public/pages/{page_slug}` | Komposisi halaman |
| `media` | `media_assets` | — (disajikan via `/media/*`) | Pustaka media terpusat |
| `legal` | `legal_documents` | `/public/legal/{document_slug}` | Privacy policy, ToS, disclaimer |

#### Modul Opsional (aktifkan sesuai kebutuhan client)

| Modul | Tabel | Endpoint publik | Cocok untuk |
|---|---|---|---|
| `highlights` | `highlights_section`, `highlight_items` | `/public/highlights` | Value proposition / "Why Us" / keunggulan |
| `timeline` | `timeline_section`, `timeline_items` | `/public/timeline` | Perjalanan perusahaan, milestone, sejarah |
| `portfolio` | `portfolio_groups`, `portfolio_logos` | `/public/portfolio` | Klien, proyek, studi kasus |
| `services` | `services_section`, `service_items` | `/public/services` | Daftar layanan/solusi |
| `products` | `product_categories`, `products` | `/public/products` | Katalog produk |
| `articles` | `articles`, `article_images`, `categories`, `tags` | `/public/articles` | Blog / berita / insight |
| `team` | `team_section`, `team_members` | `/public/team` | Profil manajemen & tim |
| `testimonials` | `testimonials` | `/public/testimonials` | Kutipan klien |
| `faq` | `faq_categories`, `faq_items` | `/public/faq` | Pertanyaan umum |
| `careers` | `job_openings` | `/public/careers` | Lowongan kerja |
| `certifications` | `certifications` | `/public/certifications` | Sertifikasi & penghargaan |
| `contact_form` | `contact_submissions` | `POST /public/contact-submissions` | Form kontak masuk |

> **Aturan aktivasi modul:** modul yang tidak dipakai client **wajib dihapus** — folder modul, model, migrasi tabelnya, komponen FE, dan entri registry. Modul yang dibiarkan ada tapi tak terpakai akan muncul di Swagger, di sidebar CMS, dan di scan keamanan sebagai permukaan serangan tanpa pemilik. Lihat §10.2.

### 4.7 Media sebagai Relasi, Bukan String URL

Setiap referensi gambar di sistem ini adalah **foreign key ke `media_assets`**, tidak pernah kolom string URL.

| Kolom `media_assets` | Keterangan |
|---|---|
| `id` | PK |
| `filename`, `mime`, `size_bytes` | Metadata dasar |
| `width`, `height` | Mencegah CLS di FE |
| `alt_text` | **Wajib diisi** — aksesibilitas + SEO |
| `variants` | JSON, nullable — varian ukuran untuk `srcset` |
| `uploaded_by`, `created_at` | Jejak audit |

Field `url`/`alt`/`width`/`height` pada entitas yang mereferensikan media adalah **property yang mem-proxy ke `MediaAsset`**, bukan kolom tersimpan.

**FK sengaja `RESTRICT`, bukan `CASCADE`:** menghapus aset yang masih dipakai **gagal keras** dengan pesan ramah (HTTP 400), bukan diam-diam merusak halaman lain. Manfaat langsung: sistem dapat menjawab *"gambar ini dipakai di mana"*.

### 4.8 Guardrail Konten

Setiap guardrail ditegakkan di **dua lapis**, dan urutannya tidak boleh dibalik:

| Lapis | Peran | Sifat |
|---|---|---|
| **Backend** (Pydantic + service) | Kontrak sesungguhnya | Wajib. Menolak request yang melanggar |
| **Frontend** (Admin CMS) | Kenyamanan & pencegahan dini | Counter, tombol disabled, pesan preventif |

> Frontend mencegah Admin *mencoba*. Backend memastikan Admin *tidak bisa*.

**Batas panjang teks** — konstanta terpusat di `app/core/content_limits.py`, dicerminkan di `FE/src/constants/contentLimits.ts`:

| Konstanta | Nilai awal | Untuk |
|---|---|---|
| `KICKER_MAX` | 32 | Eyebrow label (uppercase, letter-spaced) |
| `NAV_LABEL_MAX` | 24 | Item menu navigasi |
| `SHORT_LABEL_MAX` | 60 | Judul kartu, nama item koleksi |
| `CTA_LABEL_MAX` | 28 | Label tombol (tidak boleh wrap) |
| `SECTION_TITLE_MAX` | 80 | Judul seksi (h2) |
| `CARD_DESCRIPTION_MAX` | 160 | Deskripsi kartu dalam grid |
| `LEAD_MAX` | 300 | Paragraf intro |
| `ARTICLE_TITLE_MAX` | 120 | Judul artikel |
| `ARTICLE_EXCERPT_MAX` | 200 | Ringkasan artikel |
| `META_DESCRIPTION_MAX` | 160 | Batas potong mesin pencari |
| `ALT_TEXT_MAX` | 125 | Batas baca screen reader |

> ⚠️ **Angka di atas adalah titik awal dan WAJIB dikalibrasi ulang untuk setiap desain baru.** Metode: isi setiap field dengan teks sepanjang batas usulan, render di **breakpoint tersempit (360px)** — tempat teks panjang pertama kali merusak layout — lalu kunci angkanya. Batas karakter harus mencerminkan **kapasitas visual komponen**, bukan angka yang enak dilihat di database.

**Batas jumlah item** — guardrail yang paling menentukan apakah "fixed layout" bertahan:

- **CREATE ditolak** saat sudah mencapai maksimum → *"Seksi ini maksimal 6 kartu. Hapus salah satu terlebih dahulu."*
- **DELETE ditolak** saat sudah di minimum → *"Seksi ini memerlukan minimal 3 kartu agar tampilan tetap rapi."*
- Di CMS, tombol "Tambah" **disabled dengan tooltip** saat maksimum tercapai — jangan biarkan Admin mengisi form panjang lalu ditolak di akhir.

Jika grid dirancang untuk kelipatan 3 dan client memasukkan 7 kartu, baris terakhir menjadi satu kartu kesepian yang terlihat rusak — tanpa ada satu baris CSS pun yang salah.

**Nilai dari himpunan tertutup:**

| Elemen | Bukan | Melainkan |
|---|---|---|
| Ikon | Input teks nama ikon | Icon picker visual dari set terkurasi |
| Warna | Color picker hex bebas | Pilihan dari palet brand |
| Varian background | Input bebas | Dropdown opsi tertutup |
| URL internal | Ketik manual | Dropdown halaman yang tersedia |
| Target navigasi | Teks bebas | `target_type` + nilai tervalidasi |

---

## 5. Frontend–Backend Communication Protocol

### 5.1 Base URL & Environment Configuration

**Satu variabel environment saja** yang dibaca FE:

| File | Nilai | Kapan |
|---|---|---|
| `FE/.env.development` | `VITE_API_BASE_URL=http://localhost:8000` | `npm run dev` — cross-origin, CORS aktif |
| `FE/.env.production` | `VITE_API_BASE_URL=` **(kosong)** | `npm run build` — FE disajikan FastAPI, fetch jadi relatif/same-origin |
| `FE/.env.example` | template | Acuan environment baru |

```ts
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;
fetch(`${API_BASE_URL}/api/v1/public/articles`);   // dev  → http://localhost:8000/api/v1/...
                                                    // prod → /api/v1/... (same-origin)
```

> **Aturan:** nilai ini **ter-inline saat build**, bukan dibaca saat runtime. Mengubah `.env.production` mengharuskan `npm run build` ulang.

**Environment Backend** — `BE/.env`, dibaca `Settings(BaseSettings)`:

| Variabel | Default template | Keterangan |
|---|---|---|
| `APP_ENV` | `development` | Ditampilkan di `/health` |
| `DEBUG` | `true` | Mengaktifkan `echo` SQL; **wajib `false` di produksi** |
| `DATABASE_URL` | *(wajib)* | `postgresql+asyncpg://{COMPANY_CODE}:<pass>@host:5432/{COMPANY_CODE}_db` |
| `JWT_SECRET` | *(wajib)* | HS256 signing key — **unik per client** |
| `JWT_ALGORITHM` | `HS256` | |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Umur access token & cookie-nya |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Umur refresh token normal |
| `REMEMBER_ME_EXPIRE_DAYS` | `30` | Umur refresh token bila "Remember me" dicentang |
| `COOKIE_SECURE` | `false` | **Wajib `true` di produksi (HTTPS)** |
| `COOKIE_HTTPONLY` | `true` | |
| `COOKIE_SAMESITE` | `lax` | Cross-site butuh `none` + `secure=true` |
| `CORS_ORIGINS` | `http://localhost:5173,http://localhost:5174` | Comma-separated |
| `MEDIA_ROOT` | `app/static/media` | Root penyimpanan upload |
| `MEDIA_MAX_SIZE_MB` | `5` | Batas keras ukuran upload |
| `FRONTEND_DIST_DIR` | `../FE/dist` | Relatif terhadap CWD proses BE |
| `API_TITLE` | `{API_TITLE}` | Judul OpenAPI |
| `ADMIN_ROUTE` | `{ADMIN_ROUTE}` | Segmen path CMS (dipakai untuk canonical & robots) |
| `SEED_ADMIN_EMAIL` | `{ADMIN_EMAIL}` | Dipakai skrip seed |
| `SEED_ADMIN_PASSWORD` | *(wajib, kuat)* | **Wajib diganti setelah login pertama** |

### 5.2 Format Standar Response API

Sistem ini **tidak memakai envelope generik** (`{success, data, error}`). Kontraknya **FastAPI-native**: body sukses berisi payload langsung, body error selalu berisi kunci `detail`.

#### 5.2.1 Success Payload — empat bentuk baku

| Bentuk | Kapan | Contoh endpoint |
|---|---|---|
| **Objek tunggal** | GET/POST/PUT/PATCH satu entitas | `GET /api/v1/public/company-info` |
| **List berpaginasi** `{ total, items[] }` | Listing yang butuh paginasi | `GET /api/v1/public/articles` |
| **Array polos** | Koleksi kecil tanpa paginasi | `GET /api/v1/admin/timeline-items` |
| **Pesan aksi** `{ "message": "…" }` | DELETE dan aksi tanpa entitas balikan | `DELETE /api/v1/admin/media/{id}` |

```jsonc
// 1) Branding — GET /api/v1/public/branding
{
  "company_name": "{COMPANY_NAME}",
  "company_short_name": "{COMPANY_SHORT}",
  "tagline": "…",
  "logo_url": "/media/26/08/12/a1b2c3.png",
  "logo_dark_url": "/media/26/08/12/d4e5f6.png",
  "favicon_url": "/media/26/08/12/f0a1b2.png",
  "primary_color": "{PRIMARY_COLOR}",
  "accent_color": "{ACCENT_COLOR}",
  "theme_mode_default": "system",
  "social_links": [ { "platform": "linkedin", "url": "https://…" } ]
}

// 2) Komposisi halaman — GET /api/v1/public/pages/home
{
  "page_slug": "home",
  "sections": [
    { "key": "hero",       "sort_order": 1, "data": { "…": "…" } },
    { "key": "highlights", "sort_order": 2, "data": { "…": "…" } }
  ]
}

// 3) List berpaginasi — GET /api/v1/public/articles?skip=0&limit=10
{
  "total": 24,
  "items": [
    { "id": 12, "slug": "…", "title": "…", "excerpt": "…",
      "thumbnail_url": "/media/…", "thumbnail_alt": "…",
      "published_at": "2026-08-12T03:14:00Z",
      "category": { "id": 3, "name": "…", "slug": "…" },
      "tags": [ { "id": 7, "name": "…" } ] }
  ]
}

// 4) Pesan aksi — DELETE /api/v1/admin/media/{asset_id}
{ "message": "Media asset deleted" }
```

**Konvensi field yang mengikat:**

- **Penamaan `snake_case`** di seluruh payload. FE **tidak** melakukan konversi camelCase — interface TypeScript mengikuti bentuk API apa adanya, sehingga perubahan schema BE muncul sebagai type error saat build, bukan `undefined` senyap saat runtime.
- **URL media selalu relatif** (`/media/YY/MM/DD/xxx.png`), **tidak pernah** absolut. URL absolut membekukan origin saat upload dan rusak begitu domain berubah. FE menyelesaikannya dengan helper `resolveMediaUrl()`.
- **Timestamp ISO-8601 UTC** (`DateTime(timezone=True)` di ORM).
- **`sort_order` selalu dikirim**, tetapi **tidak pernah** ditampilkan sebagai input angka di UI — hanya drag-and-drop.

#### 5.2.2 Error Payload — dua bentuk

```jsonc
// A) HTTPException — string tunggal (400/401/403/404/413/415/429/500)
{ "detail": "Hapus dulu artikel yang memakai kategori ini." }

// B) Validasi Pydantic — array (422)
{
  "detail": [
    { "type": "string_too_long",
      "loc": ["body", "title"],
      "msg": "String should have at most 80 characters",
      "input": "…" }
  ]
}
```

FE menormalkan keduanya lewat `extractMessage()`: string dipakai apa adanya, array di-`map` ke `item.msg` lalu di-`join('; ')`. Hasilnya dibungkus `ApiError { status, message, body }` sehingga UI cukup menampilkan `error.message`.

> **Standar pesan error:** pesan menjelaskan **solusi**, bukan aturan teknis.
> ❌ `"Validation error: max_length exceeded"`
> ✅ `"Judul terlalu panjang (68/60 karakter). Persingkat agar tampilan kartu tetap rapi."`

### 5.3 Autentikasi & Otorisasi

#### 5.3.1 JWT di httpOnly Cookie (bukan Bearer header)

Ini standar keamanan yang **wajib dipertahankan** di setiap project client. **Tidak ada `Authorization: Bearer` di mana pun.**

| Aspek | Implementasi |
|---|---|
| Transport token | **Cookie httpOnly**, di-set server via `response.set_cookie()` |
| Nama cookie | `access_token`, `refresh_token` |
| Atribut | `httponly=True`, `secure=COOKIE_SECURE`, `samesite=COOKIE_SAMESITE`, `path="/"` |
| Algoritma | HS256, secret `JWT_SECRET` (**unik per client**) |
| Payload access token | `{ sub: "<user_id>", role: "<role_name>", exp, iat }` |
| Payload refresh token | `{ sub: "<user_id>", type: "refresh", exp, iat }` |
| Umur access token | 30 menit |
| Umur refresh token | 7 hari; **30 hari** bila `remember_me: true` |
| Persistensi cookie refresh | `max_age` di-set hanya saat `remember_me` — tanpa itu ia **session cookie** yang hilang saat browser ditutup |
| Sisi FE | `credentials: 'include'` pada **setiap** request; FE tidak pernah menyentuh isi token |

**Kenapa cookie httpOnly, bukan `localStorage`:** token di `localStorage` dapat dibaca JavaScript mana pun di halaman — satu XSS = pencurian sesi. Konten rich text dirender dengan `dangerouslySetInnerHTML`, jadi permukaan XSS selalu ada (walau sudah disanitasi). httpOnly menghapus vektor pencurian token sepenuhnya.

**Audit trail:** tabel `refresh_tokens` mencatat penerbitan refresh token (`user_id`, `expires_at`, `revoked`).

#### 5.3.2 Alur Token Refresh — Single-Flight

Wajib diimplementasikan di client API admin:

1. `apiFetch()` mengirim request dengan `credentials: 'include'`.
2. Jika **401** *dan* path bukan `/auth/refresh` maupun `/auth/login` (guard anti-rekursi):
   - Panggil `POST /api/v1/auth/refresh`.
   - **Single-flight:** semua request yang 401 bersamaan **berbagi satu promise refresh** — bukan masing-masing menembak `/refresh` sendiri.
3. Refresh berhasil → request asli **diulang satu kali**.
4. Refresh gagal → `onSessionExpired()` dipanggil, state auth jadi *unauthenticated*, router mengarahkan ke login, error dilempar dengan pesan stabil.

Client API publik **tidak** memakai wrapper ini — `fetch` polos tanpa kredensial.

#### 5.3.3 RBAC — Dua Mekanisme

| Mekanisme | Bentuk | Kapan dipakai |
|---|---|---|
| `require_roles("superadmin")` | Dependency, cek **nama role** | Aksi berisiko tertinggi yang **tidak boleh didelegasikan sama sekali** |
| `require_permission("<key>")` | Dependency, cek **array `roles.permissions`** | Mayoritas endpoint admin — dapat dicentang/dilepas lewat halaman Roles |
| `role_has_permission(role, key)` | Fungsi biasa (bukan `Depends`) | Ketika gating bergantung pada **isi request body** |

**`superadmin` selalu lolos** pada ketiganya, tanpa perlu terdaftar eksplisit di setiap router.

**Katalog permission standar** (`app/core/permissions.py`) — sesuaikan daftarnya dengan modul yang aktif di project client:

| Kunci | Cakupan |
|---|---|
| `manage_content` | Edit konten seksi & item koleksi |
| `manage_articles` | Buat/edit/hapus artikel (draft) |
| `publish_articles` | Menaikkan artikel ke status published |
| `manage_portfolio` | Kelola portfolio/projects |
| `manage_media` | Upload media |
| `delete_media` | Hapus permanen aset dari pustaka |
| `manage_branding` | Ubah logo, palet warna, metadata SEO |
| `manage_navigation` | Susun menu navigasi |
| `manage_legal` | Edit dokumen legal |
| `manage_users` | Lihat & edit akun admin |
| `view_submissions` | Lihat kiriman form kontak |

**Matriks hak akses baku:**

| Kemampuan | Editor | Admin | Superadmin | Penegakan |
|---|:---:|:---:|:---:|---|
| Edit konten seksi & koleksi | ✅ | ✅ | ✅ | `manage_content` |
| Tulis artikel (draft) | ✅ | ✅ | ✅ | `manage_articles` |
| Publish artikel | ❌ | ✅ | ✅ | `publish_articles` (dicek terhadap body) |
| Upload media | ✅ | ✅ | ✅ | `manage_media` |
| Hapus media | ❌ | ✅ | ✅ | `delete_media` |
| Ubah branding & navigasi | ❌ | ✅ | ✅ | `manage_branding`, `manage_navigation` |
| Kelola user (lihat/edit) | ❌ | ✅ | ✅ | `manage_users` |
| **Buat user baru** | ❌ | ❌ | ✅ | `require_roles("superadmin")` |
| **Urutkan / sembunyikan seksi** | ❌ | ❌ | ✅ | `require_roles("superadmin")` |
| **Kelola role & permission** | ❌ | ❌ | ✅ | `require_roles("superadmin")` |

Tiga baris terakhir **sengaja tidak** dijadikan checkbox permission. Menyusun ulang homepage publik dan mengubah role adalah aksi dengan blast radius terbesar — tidak boleh didelegasikan, termasuk oleh superadmin sendiri. Kunci untuk aksi tersebut **tidak boleh muncul** di `PERMISSION_CATALOG`; checkbox yang tidak memberi hak apa pun adalah UI yang berbohong.

**Sinkronisasi ke UI:** `GET /api/v1/auth/me` mengembalikan `{ id, email, full_name, role_name, permissions[], is_active }`. FE menggunakan array `permissions` yang sama untuk menyembunyikan/menonaktifkan tombol — **bukan** pengecekan `role_name === 'editor'` yang hardcoded dan pasti melenceng dari aturan sebenarnya. Untuk `superadmin`, endpoint ini mengembalikan seluruh kunci katalog agar UI mencerminkan bypass yang memang terjadi.

### 5.4 HTTP Status Codes

| Status | Kapan | Perilaku FE |
|---|---|---|
| **200 OK** | GET/PUT/PATCH sukses; DELETE dengan body `{message}` | Render data |
| **201 Created** | POST membuat entitas baru | Toast sukses + refetch list |
| **304 Not Modified** | GET `/api/v1/public/*` dengan `If-None-Match` cocok | Browser memakai cache |
| **400 Bad Request** | Pelanggaran aturan bisnis: hapus media yang masih dipakai, langgar batas min/max item | Tampilkan `detail` apa adanya |
| **401 Unauthorized** | Tidak ada cookie, token invalid/expired, user nonaktif, kredensial salah | Trigger refresh; gagal → redirect login |
| **403 Forbidden** | Terautentikasi tapi role/permission kurang | Toast error, tanpa redirect |
| **404 Not Found** | Entitas tidak ada; konten belum published; dokumen legal tidak aktif | Render not-found inline; **dokumen legal tidak aktif = state normal → `null`, bukan error** |
| **413 Payload Too Large** | Upload melebihi `MEDIA_MAX_SIZE_MB` | Toast dengan ukuran aktual + batas |
| **415 Unsupported Media Type** | MIME upload di luar allowlist | Toast dengan daftar format diterima |
| **422 Unprocessable Entity** | Validasi Pydantic gagal | `extractMessage()` menggabungkan seluruh `msg` |
| **429 Too Many Requests** | Rate limit terlampaui | Toast "coba lagi sebentar" |
| **500 Internal Server Error** | Exception tak tertangani | Toast generik; detail hanya di log server |

**Aturan SEO wajib:** catch-all SPA mengembalikan **status code HTTP yang sebenarnya**. Konten yang dihapus menghasilkan **404 asli**, bukan 200 dengan halaman "not found" hasil render klien — 200 pada halaman kosong akan diindeks sebagai *soft 404*.

### 5.5 CORS

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS_LIST,   # dari env, comma-separated
    allow_credentials=True,                     # WAJIB — cookie tidak terkirim tanpa ini
    allow_methods=["*"],
    allow_headers=["*"],
)
```

| Environment | Kondisi | Konfigurasi |
|---|---|---|
| **Development** | FE `:5173` ≠ BE `:8000` | `CORS_ORIGINS=http://localhost:5173,…`; `COOKIE_SAMESITE=lax`; `COOKIE_SECURE=false` |
| **Produksi (default)** | FE disajikan FastAPI → same-origin | CORS praktis tidak dipakai; `COOKIE_SECURE=true`; `COOKIE_SAMESITE=lax` |
| **Produksi split-domain** | `{SITE_DOMAIN}` ≠ `{API_DOMAIN}` | `CORS_ORIGINS` = origin FE persis (**bukan `*`**); `COOKIE_SAMESITE=none` **dan** `COOKIE_SECURE=true` |

> ⚠️ `allow_origins=["*"]` + `allow_credentials=True` ditolak browser. Pemindahan FE ke domain lain mengharuskan **tiga setting diubah bersamaan**: `CORS_ORIGINS`, `COOKIE_SAMESITE=none`, `COOKIE_SECURE=true`.

### 5.6 File Upload

**Endpoint:** `POST /api/v1/admin/media` — `multipart/form-data`, dilindungi `require_permission("manage_media")`.

| Aspek | Aturan |
|---|---|
| Field form | `file` (`UploadFile`) + `alt_text` (`Form(...)`, **wajib**) |
| Alt text | Wajib non-blank, maks. `ALT_TEXT_MAX`. **Tidak ada default server-side** — nama file bukan teks aksesibilitas |
| MIME diterima | `image/png`, `image/jpeg`, `image/webp`, `image/gif` (+ `image/svg+xml` khusus logo, **hanya bila disanitasi**) — selain itu **415** |
| Ukuran maksimum | `MEDIA_MAX_SIZE_MB` — melebihi ⇒ **413** dengan pesan berisi ukuran aktual |
| Path penyimpanan | `MEDIA_ROOT/YY/MM/DD/<uuid4-hex><ext>` — folder per tanggal, bukan satu folder datar |
| Nama file | Di-generate `uuid4().hex` + ekstensi asli; nama asli disimpan di kolom `filename` |
| Pemrosesan | Pillow **hanya membaca dimensi** (+ `exif_transpose`) di threadpool. File di disk byte-for-byte identik dengan yang diunggah |
| Hasil | Baris `media_assets` lengkap dengan metadata |
| Penyajian | `app.mount("/media", StaticFiles(directory=MEDIA_ROOT))` |
| Pemakaian | Aset di-*attach* via `media_id` (FK), **bukan** dengan menyalin URL |
| Penghapusan | Butuh `delete_media`. FK `RESTRICT` ⇒ aset yang masih dipakai gagal dihapus dengan **400** berpesan ramah |

> **Catatan Core Web Vitals:** tanpa batas ukuran yang ditegakkan server, seorang admin akan mengunggah foto kamera 8 MB dan menghancurkan LCP — dan **tidak ada satu baris kode frontend pun yang bisa menyelamatkannya**. Optimasi gambar adalah masalah backend.

### 5.7 Rate Limiting, Caching & Security Posture

**Rate limiting** — per-IP:

| Cakupan | Limit baku |
|---|---|
| Seluruh route (default global) | **60 / menit** |
| `POST /api/v1/auth/login` | **5 / menit** — memperlambat credential stuffing |
| `POST /api/v1/public/contact-submissions` (bila modul aktif) | **3 / menit** + honeypot field |

**HTTP caching** — `PublicApiCacheMiddleware`, hanya untuk `GET /api/v1/public/*` berstatus 200:

- `ETag` = SHA-256 dari body respons (dipotong 16 karakter), dihitung ulang setiap request.
- `Cache-Control: public, max-age=60, must-revalidate`.
- `If-None-Match` cocok ⇒ **304** tanpa body.

Desain ini **meng-invalidasi dirinya sendiri**: Save/Publish mengubah baris DB → mengubah body → mengubah hash. Tanpa pembukuan cache-bust terpisah. Trade-off yang diterima: DB tetap di-query setiap request — yang dihemat adalah **bandwidth**. `max-age` sengaja pendek agar prinsip *"setiap Save harus berdampak"* tetap terasa.

**Cache aset statis:**

| Path | Header | Alasan |
|---|---|---|
| `/assets/*` | `public, max-age=31536000, immutable` | Nama file ber-hash konten dari Vite |
| `index.html` (catch-all) | **Tidak** di-cache agresif | Meta tag yang baru disuntikkan harus selalu sampai ke crawler |
| `/media/*` | Default `StaticFiles` | Nama file UUID, praktis immutable |
| `/sitemap.xml` | `public, max-age=600` | |

**Security posture:**

| Kontrol | Implementasi |
|---|---|
| Sanitasi HTML tersimpan | Allowlist `nh3` yang **persis sepadan** dengan output editor; `link_rel="noopener noreferrer"`; `url_schemes={http, https, mailto}` |
| Password | bcrypt via passlib; hash tidak pernah keluar dari BE |
| Token | httpOnly cookie; `secure`/`samesite` dari env |
| Path traversal | Catch-all memverifikasi `DIST_DIR in candidate.parents` sebelum `FileResponse` |
| Enumerasi kredensial | Login mengembalikan pesan seragam untuk email salah maupun password salah |
| Admin route | Diacak per client via `{ADMIN_ROUTE}`; ditambahkan ke `robots.txt` sebagai `Disallow` |
| TLS & security header | **Diserahkan ke reverse proxy** (nginx/Caddy/IIS). Uvicorn tidak boleh diekspos langsung. HSTS, CSP, X-Frame-Options, X-Content-Type-Options di-set di proxy |

**Checklist keamanan minimum sebelum go-live** (per client):

```
[ ] JWT_SECRET unik, panjang, dan berbeda dari environment development
[ ] COOKIE_SECURE=true dan seluruh trafik lewat HTTPS
[ ] DEBUG=false  (echo=True membocorkan SQL ke log)
[ ] Password superadmin sudah diganti dari nilai seed
[ ] {ADMIN_ROUTE} diacak dan masuk Disallow di robots.txt
[ ] Uvicorn bind ke 127.0.0.1, hanya reverse proxy yang publik
[ ] Security header (HSTS/CSP/X-Frame-Options) aktif di reverse proxy
[ ] Rate limit login terverifikasi (uji 6× login gagal → 429)
[ ] Backup terjadwal: database DAN folder MEDIA_ROOT
[ ] .env tidak pernah masuk riwayat git (bila pernah → rotasi secret)
```

---

## 6. Data Flow Sequence

### 6.1 Skenario A — Public User Membaca Konten (wajib)

Branding dimuat lebih dulu (menentukan tampilan), lalu komposisi seksi (menentukan **apa** dan **urutan mana**), lalu tiap seksi menarik kontennya sendiri. Termasuk jalur crawler yang hanya membaca `<head>`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Pengunjung / Crawler
    participant SPA as React SPA
    participant MW as Middleware<br/>RateLimit → CORS → ETag
    participant R as Public Router
    participant S as Service
    participant Repo as Repository
    participant DB as PostgreSQL

    Note over U,DB: Fase 1 — Permintaan HTML awal (satu proses FastAPI)
    U->>MW: GET /articles/{slug}
    MW->>R: catch-all serve_frontend()
    R->>S: build_meta_for_path(path, db, base_url)
    S->>Repo: ambil branding + entitas untuk slug
    Repo->>DB: SELECT branding_settings; SELECT articles WHERE slug
    DB-->>Repo: rows
    Repo-->>S: Branding + Entity
    alt Konten published ditemukan
        S-->>R: MetaTags (title, OG, canonical, JSON-LD) + status 200
    else Tidak ada / masih draft
        S-->>R: meta default dari branding + status 404 (bukan soft-404)
    end
    R-->>U: index.html dengan head tersuntik
    Note right of U: Crawler WhatsApp/LinkedIn/FB<br/>berhenti di sini — cukup head

    Note over U,DB: Fase 2 — Hidrasi SPA (browser saja)
    U->>SPA: Eksekusi bundle JS
    par Boot paralel
        SPA->>MW: GET /api/v1/public/branding
        MW-->>SPA: warna, logo, favicon, meta default
        SPA->>SPA: Set CSS custom properties (--brand-primary, dst)
    and
        SPA->>MW: GET /api/v1/public/navigation
        MW-->>SPA: item menu terurut, visible-only
    and
        SPA->>MW: GET /api/v1/public/pages/home
        MW->>R: Page composition router
        R->>S: get_composite_page("home")
        S->>Repo: visible sections ORDER BY sort_order
        Repo->>DB: SELECT page_sections WHERE page_slug AND is_visible
        DB-->>Repo: rows
        S->>S: Resolve data tiap seksi<br/>seksi gagal di-skip, bukan menjatuhkan halaman
        S-->>MW: { page_slug, sections[] }
        MW->>MW: ETag = sha256(body)[:16]
        MW-->>SPA: 200 + ETag + Cache-Control max-age=60
    end

    Note over SPA,DB: Fase 3 — Tiap seksi menarik kontennya sendiri
    par Fetch per seksi
        SPA->>R: GET /api/v1/public/company-info
        R->>S: CompanyService
        S->>Repo: SELECT
        Repo-->>SPA: JSON
    and
        SPA->>R: GET /api/v1/public/articles?skip=0&limit=10
        R->>S: list_published()
        S->>Repo: WHERE status='published' + selectinload
        Repo-->>SPA: { total, items[] }
    end
    SPA->>SPA: Render via SECTION_REGISTRY[key]<br/>key tanpa entri di-skip (fail-closed)
    SPA-->>U: Halaman siap

    Note over U,MW: Kunjungan ulang dalam 60 detik
    U->>MW: GET /api/v1/public/pages/home (If-None-Match)
    MW-->>U: 304 Not Modified (tanpa body)
```

### 6.2 Skenario B — Admin Login & Update Konten via CMS (wajib)

Login berbasis cookie, gerbang RBAC, guardrail dua lapis, sanitasi saat simpan, dan efek langsung ke situs publik.

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin (browser)
    participant CMS as Admin CMS
    participant C as apiFetch client
    participant AR as Auth Router
    participant Sec as core.security (RBAC)
    participant AdR as Admin Router
    participant Svc as Service + sanitize_html
    participant Repo as Repository
    participant DB as PostgreSQL

    Note over A,DB: Fase 1 — Login
    A->>CMS: Isi email + password (± "Remember me")
    CMS->>C: login(email, password, rememberMe)
    C->>AR: POST /api/v1/auth/login<br/>credentials include · limit 5/menit
    AR->>DB: SELECT * FROM users WHERE email
    DB-->>AR: user row
    AR->>AR: bcrypt.verify(password, hashed_password)
    alt Kredensial salah
        AR-->>C: 401 detail pesan seragam
        C-->>A: Toast error (tidak membocorkan email mana yang valid)
    else User nonaktif
        AR-->>C: 403 detail "User is inactive"
    else Valid
        AR->>DB: SELECT role; INSERT refresh_tokens (audit trail)
        AR->>AR: create_access_token(30m) · create_refresh_token(7d atau 30d)
        AR-->>C: 200 { user } + Set-Cookie access_token, refresh_token<br/>httpOnly, secure, samesite
        C->>AR: GET /api/v1/auth/me
        AR->>Sec: get_current_user_with_role() ← decode cookie JWT
        Sec-->>AR: { user, role }
        AR-->>CMS: { role_name, permissions[] }
        CMS->>CMS: Gate tombol UI berdasarkan permissions[]<br/>bukan hardcode role_name
    end

    Note over A,DB: Fase 2 — Update konten (contoh: publish artikel)
    A->>CMS: Edit di rich text editor, klik "Publish"
    CMS->>CMS: Guardrail lapis-1: char counter,<br/>tombol disabled saat batas tercapai
    CMS->>C: apiFetch('/api/v1/admin/articles/{id}', PUT)
    C->>AdR: PUT + cookie access_token

    alt Access token expired (401)
        AdR-->>C: 401
        C->>AR: POST /api/v1/auth/refresh (single-flight)
        alt Refresh valid
            AR-->>C: 200 + Set-Cookie access_token baru
            C->>AdR: Ulangi PUT sekali
        else Refresh gagal
            AR-->>C: 401
            C->>CMS: onSessionExpired() → unauthenticated
            CMS-->>A: Redirect ke login
        end
    end

    AdR->>Sec: Depends(require_permission("manage_articles"))
    Sec->>Sec: superadmin lolos · selain itu cek roles.permissions
    alt Permission kurang
        Sec-->>C: 403 detail "Missing permission"
    else Lolos
        AdR->>Sec: role_has_permission(role, "publish_articles")<br/>dicek hanya bila body meminta published
        alt Editor mencoba publish
            Sec-->>C: 403 "Hanya Admin yang dapat publish — simpan sebagai draft."
        else Boleh publish
            AdR->>AdR: Guardrail lapis-2 (kontrak):<br/>Pydantic max_length dari content_limits
            AdR->>Svc: update(id, data)
            Svc->>Svc: sanitize_html(content) ← allowlist saat MENYIMPAN
            Svc->>Repo: update(...)
            Repo->>Repo: Tolak publish bila prasyarat kurang (mis. tanpa thumbnail) → 400
            Repo->>Repo: Set published_at saat status jadi published
            Repo->>DB: UPDATE ...; COMMIT
            Repo->>DB: SELECT ulang + selectinload (bukan refresh())
            DB-->>Repo: row lengkap
            Repo-->>Svc: Entity
            Svc-->>AdR: Entity
            AdR-->>C: 200 Response
            C-->>A: Toast "Tersimpan"
        end
    end

    Note over A,DB: Fase 3 — Dampak langsung di situs publik
    Note right of DB: Body respons publik berubah → hash ETag berubah →<br/>cache ter-invalidasi sendiri
    A->>AdR: Buka situs publik
    AdR->>DB: Meta injection membaca DB per-request
    AdR-->>A: Konten tayang seketika — tanpa build, tanpa antrean CI
```

### 6.3 Skenario C — Public Contact Form Submission (opsional)

Berlaku bila modul `contact_form` diaktifkan. Ini satu-satunya jalur **tulis** dari sisi publik, sehingga perlakuan keamanannya berbeda.

```mermaid
sequenceDiagram
    autonumber
    actor V as Pengunjung
    participant SPA as React SPA
    participant MW as RateLimit Middleware
    participant R as Public Router
    participant Svc as ContactService
    participant DB as PostgreSQL
    participant N as Notifier (email/webhook)

    V->>SPA: Isi form (nama, email, pesan)
    SPA->>SPA: Validasi klien + honeypot field tersembunyi
    SPA->>MW: POST /api/v1/public/contact-submissions
    MW->>MW: Rate limit per-IP (3/menit)
    alt Limit terlampaui
        MW-->>SPA: 429 Too Many Requests
    else Lolos
        MW->>R: Route handler
        R->>R: Pydantic validasi (EmailStr, batas panjang)
        alt Honeypot terisi (bot)
            R-->>SPA: 201 palsu — tidak ada baris dibuat
            Note right of R: Bot diberi respons sukses agar<br/>tidak mencoba variasi lain
        else Manusia
            R->>Svc: create_submission(payload)
            Svc->>Svc: sanitize_text() — simpan sebagai teks polos, BUKAN HTML
            Svc->>DB: INSERT contact_submissions (+ ip_hash, user_agent)
            DB-->>Svc: row
            Svc->>N: Kirim notifikasi (async, kegagalan tidak memblokir respons)
            Svc-->>R: Submission
            R-->>SPA: 201 { message }
            SPA-->>V: Konfirmasi terkirim
        end
    end
```

> **Aturan modul contact form:** kiriman disimpan sebagai **teks polos**, tidak pernah HTML, dan dirender di CMS sebagai teks — bukan `dangerouslySetInnerHTML`. Kiriman dari publik adalah input paling tidak tepercaya di seluruh sistem.

---

## 7. Katalog Endpoint Standar

Semua endpoint di bawah prefix `/api/v1`. Dokumentasi interaktif otomatis di `/docs` dan `/redoc`.

### 7.1 Publik (tanpa auth)

| Method | Endpoint | Response | Modul |
|---|---|---|---|
| GET | `/api/v1/public/branding` | Identitas visual + palet + meta default | Inti |
| GET | `/api/v1/public/navigation` | Item menu terurut, visible-only | Inti |
| GET | `/api/v1/public/pages/{page_slug}` | `{ page_slug, sections[] }` — komposit, terurut | Inti |
| GET | `/api/v1/public/company-info` | Profil dasar perusahaan | Inti |
| GET | `/api/v1/public/hero` | Hero + stats + features | Inti |
| GET | `/api/v1/public/footer` | Konten footer | Inti |
| GET | `/api/v1/public/legal/{document_slug}` | Dokumen legal aktif; 404 = state normal | Inti |
| GET | `/api/v1/public/highlights` | Value proposition / keunggulan | Opsional |
| GET | `/api/v1/public/timeline` | Perjalanan/milestone perusahaan | Opsional |
| GET | `/api/v1/public/portfolio` | Grup portfolio + logo | Opsional |
| GET | `/api/v1/public/services` | Daftar layanan | Opsional |
| GET | `/api/v1/public/products` | Katalog produk | Opsional |
| GET | `/api/v1/public/articles?skip&limit` | `{ total, items[] }` | Opsional |
| GET | `/api/v1/public/articles/{slug}` | Detail artikel (published saja) | Opsional |
| GET | `/api/v1/public/team` | Anggota tim | Opsional |
| GET | `/api/v1/public/testimonials` | Kutipan klien | Opsional |
| GET | `/api/v1/public/faq` | Kategori + pertanyaan | Opsional |
| GET | `/api/v1/public/careers` | Lowongan aktif | Opsional |
| POST | `/api/v1/public/contact-submissions` | Kiriman form kontak · rate-limited | Opsional |

### 7.2 Auth

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/api/v1/auth/login` | `{ email, password, remember_me }` → set 2 cookie · rate-limited |
| POST | `/api/v1/auth/refresh` | Perbarui `access_token` dari cookie `refresh_token` |
| POST | `/api/v1/auth/logout` | Hapus kedua cookie (`path="/"` harus cocok dengan saat set) |
| GET | `/api/v1/auth/me` | `{ id, email, full_name, role_name, permissions[], is_active }` |

### 7.3 Admin (wajib cookie JWT + RBAC)

| Prefix | Cakupan | Gate utama |
|---|---|---|
| `/api/v1/admin/branding` | Logo, palet, metadata SEO, social links | `manage_branding` |
| `/api/v1/admin/navigation` | CRUD + reorder item menu | `manage_navigation` |
| `/api/v1/admin/company` | Singleton profil, hero, footer + koleksinya | `manage_content` |
| `/api/v1/admin/<content-module>` | CRUD per modul konten aktif (+reorder) | `manage_content` / gate spesifik modul |
| `/api/v1/admin/articles` | CRUD artikel, status publish, gambar, kategori | `manage_articles`, `publish_articles` |
| `/api/v1/admin/legal` | Dokumen legal multi-versi (maks. 1 aktif per slug) | `manage_legal` |
| `/api/v1/admin/media` | Upload, koreksi alt text, hapus | `manage_media`, `delete_media` |
| `/api/v1/admin/submissions` | Lihat & tandai kiriman form kontak | `view_submissions` |
| `/api/v1/admin/users` | List/lihat/edit/hapus user, ganti password | `manage_users`; create → `superadmin` |
| `/api/v1/admin/roles` | CRUD role + katalog permission | `superadmin` |
| `/api/v1/admin/page-sections` | Toggle visibility + reorder seksi | `superadmin` |

### 7.4 Sistem & Aset

| Path | Keterangan |
|---|---|
| `GET /health` | `{ status, environment, version }` |
| `GET /docs`, `/redoc`, `/openapi.json` | Dokumentasi API otomatis |
| `GET /robots.txt` | Digenerate; menunjuk sitemap; `Disallow: /{ADMIN_ROUTE}` |
| `GET /sitemap.xml` | Digenerate dari konten published + halaman statis |
| `/media/*` | `StaticFiles` dari `MEDIA_ROOT` |
| `/assets/*` | Build Vite, `immutable` |
| `GET /{full_path:path}` | **Catch-all** — file statis dari `dist`, atau SPA + meta injection. **Wajib terdaftar terakhir** |

### 7.5 Pola Endpoint Baku per Modul

Setiap modul konten baru **wajib** mengikuti pola ini agar CMS dan client API tetap konsisten:

```
GET    /api/v1/public/<resource>              → data tayang, visible/published saja
GET    /api/v1/admin/<resource>               → list  → { total, items } atau array
POST   /api/v1/admin/<resource>               → create → 201 + entitas
GET    /api/v1/admin/<resource>/{id}          → detail → entitas
PUT    /api/v1/admin/<resource>/{id}          → replace → entitas
PATCH  /api/v1/admin/<resource>/{id}/<field>  → partial → entitas   (mis. /status, /visibility)
DELETE /api/v1/admin/<resource>/{id}          → hapus  → { message }
PUT    /api/v1/admin/<resource>/reorder       → urut   → { orders: { "<id>": <sort_order> } }
```

> Body reorder selalu `{ "orders": { "<id atau key>": <sort_order> } }`. Kunci JSON selalu string — **wajib di-cast ke int** sebelum dibandingkan dengan primary key integer.

---

## 8. Prinsip Arsitektur yang Mengikat

Lima prinsip berikut adalah dasar seluruh keputusan teknis di atas. Perubahan yang melanggarnya harus dibahas ulang, bukan diimplementasikan diam-diam.

1. **"Fixed layout" adalah properti backend, bukan frontend.**
   Komponen React serapi apa pun tidak melindungi apa-apa jika API menerima judul 400 karakter. Guardrail sejati hidup di lapisan validasi server.

2. **Setiap tombol Save harus berdampak.**
   Tidak boleh ada field di CMS yang efeknya tidak terlihat di situs publik. Field yang belum tersambung **wajib disembunyikan dari CMS**, bukan dibiarkan tampil. Sekali client menemukan Save yang tidak berdampak, seluruh CMS kehilangan kepercayaan dan mereka kembali menelepon developer untuk hal yang sebenarnya sudah bisa mereka kerjakan sendiri.

3. **Himpunan tertutup (closed set).**
   Jenis seksi, jenis halaman, ikon, warna, dan target navigasi berasal dari daftar yang ditentukan developer. Client **memilih**, tidak mengarang. Setiap input bebas adalah lubang tempat desain bocor.

4. **Validasi UI adalah kenyamanan; validasi server adalah kontrak.**
   Keduanya diperlukan, tetapi hanya yang kedua yang mengikat. Frontend mencegah client *mencoba*; backend memastikan client *tidak bisa*.

5. **Identitas perusahaan adalah data, bukan kode.**
   Nama, logo, palet warna, metadata, dan menu tinggal di database — bukan di file konstanta. Ini yang memungkinkan satu codebase melayani banyak client tanpa fork. Setiap kali sesuatu yang spesifik perusahaan ditulis ke dalam kode, template ini kehilangan sedikit kemampuan replikasinya.

**Dua keputusan arsitektur yang final:**

- **Typed tables + Section Registry tipis**, bukan JSON block page-builder. Fleksibilitas dan pengamanan desain berbanding terbalik.
- **Dynamic Meta Injection**, bukan rebuild-on-publish. Publish → konten langsung tayang, tanpa antrean build, tanpa risiko kegagalan CI memblokir penerbitan konten.

---

## 9. Extension Playbook — Menambah Modul Konten Baru

Urutan wajib saat client memerlukan jenis konten yang belum ada di katalog §4.6.

```
── BACKEND ────────────────────────────────────────────────────────────
1. Tentukan tipe data: Tipe A (singleton), Tipe B (koleksi), atau Tipe C (content type)
2. Buat model ORM di app/models/<domain>.py, daftarkan di app/models/__init__.py
3. Import model di app/db/base.py  ← tanpa ini, autogenerate tidak melihatnya
4. Buat migrasi: alembic revision --autogenerate -m "create <domain>"
   → REVIEW hasilnya; pastikan downgrade() benar
5. Buat folder app/modules/<domain>/ dengan 5 file baku
   (__init__.py, schemas.py, repository.py, service.py, router_public.py + router_admin.py)
6. Tambahkan konstanta batas panjang di app/core/content_limits.py
7. Tambahkan kunci permission di app/core/permissions.py (bila perlu gate tersendiri)
8. Daftarkan router di app/main.py — DI ATAS blok catch-all
9. Tambahkan resolver section_key di modul page composition (bila tampil sebagai seksi)
10. Migrasi baru: INSERT baris page_sections untuk seksi ini
    ← WAJIB lewat migrasi; tidak ada endpoint CREATE

── FRONTEND ───────────────────────────────────────────────────────────
11. Tambahkan fungsi fetch di src/api/<domain>.ts (publik) dan
    src/admin/api/<domain>.ts (admin)
12. Buat komponen di src/components/sections/, ekspor lewat sections/index.ts
13. Daftarkan di src/constants/sectionRegistry.ts
14. Cerminkan batas panjang di src/constants/contentLimits.ts
15. Buat form bespoke di src/admin/pages/<domain>/  ← JANGAN form generik
16. Tambahkan entri sidebar CMS, di-gate oleh permission yang sesuai

── VERIFIKASI ─────────────────────────────────────────────────────────
17. Save di CMS → efeknya terlihat di situs publik (Prinsip 2)
18. Uji batas: teks melebihi batas ditolak 422; item melebihi maksimum ditolak 400
19. Uji RBAC: role tanpa permission menerima 403, dan tombolnya tidak muncul di UI
20. npm run build → tsc -b lolos tanpa error
```

> **Godaan terbesar dalam membangun CMS adalah membuat satu form generik yang bisa mengedit apa saja.** Hasilnya selalu membingungkan, karena client dipaksa berpikir dalam istilah struktur database. Form bespoke per seksi lebih mahal dibangun tetapi jauh lebih murah dipakai — dan karena jumlah jenis seksi kita terbatas dan tertutup, biaya itu terbatas dan hanya dibayar sekali.

---

## 10. Best Practice Guidelines

### 10.1 Aturan UX Admin CMS

1. **Jangan pernah menampilkan `sort_order` sebagai input angka.** Selalu drag-and-drop.
2. **Label memakai bahasa bisnis**, bukan nama kolom database. "Perjalanan Kami", bukan `timeline_items`.
3. **Character counter** yang berubah warna saat mendekati batas.
4. **Tombol "Tambah" disabled dengan tooltip** saat batas maksimum tercapai.
5. **Image cropper dengan aspect ratio terkunci** untuk slot yang menuntut keseragaman grid.
6. **Preview** minimal berupa thumbnail per jenis seksi.
7. **Pesan error menjelaskan solusi**, bukan menyebut aturan teknis.
8. **Empty state yang mengarahkan** — penjelasan + tombol aksi, bukan halaman kosong.

### 10.2 Penyelarasan API BE ↔ Integrasi FE (Pruning)

Endpoint backend yang aktif tetapi tidak pernah dipanggil frontend adalah **utang teknis yang aktif merugikan**, bukan sekadar kode menganggur:

| Dampak | Penjelasan |
|---|---|
| **Melanggar Prinsip 2** | CMS menampilkan form yang Save-nya tidak berdampak di situs — kepercayaan client rusak |
| **Permukaan serangan tanpa pemilik** | Endpoint tanpa konsumen jarang diuji dan jarang di-review |
| **Membingungkan developer berikutnya** | Swagger menampilkan kontrak yang tidak mencerminkan sistem yang berjalan |
| **Beban maintenance** | Setiap refactor harus mempertimbangkan kode yang tidak menghasilkan nilai |

**Aturan yang wajib ditegakkan:**

1. **Setiap endpoint publik harus punya tepat satu konsumen FE.** Bila tidak ada, salah satu dari dua: sambungkan, atau hapus.
2. **Setiap field CMS harus punya jalur render di situs publik.** Field yang belum tersambung disembunyikan dari CMS sampai jalurnya ada.
3. **Lakukan audit keselarasan berkala** — minimal setiap akhir milestone. Formatnya cukup satu tabel:

   | Endpoint | Terdaftar di BE | Dipanggil FE | Status | Tindakan |
   |---|:---:|:---:|---|---|
   | `/public/<x>` | ✅ | ✅ | selaras | — |
   | `/public/<y>` | ✅ | ❌ | **utang** | Sambungkan atau hapus |
   | `/public/<z>` | ❌ | ✅ | **rusak** | Implementasikan segera |

4. **Hapus modul yang tidak dipakai client secara menyeluruh** — folder modul, model, komponen FE, entri registry, kunci permission, dan entri sidebar. Setengah-hapus lebih buruk daripada tidak dihapus, karena menyisakan kode yang tampak hidup.
5. **Fallback statis tidak boleh menyandera penghapusan.** Untuk seksi yang sudah CMS-managed, keadaan kosong wajib dirender sebagai **kosong** (atau skeleton saat loading) — bukan sebagai konten hardcoded lama yang menyamar jadi konten hidup. Bila FE menyemai state dari konstanta lalu menimpanya dengan data API, client tidak akan pernah bisa menghapus konten: hapus semua item → API mengembalikan array kosong → FE menganggapnya "gagal" → data lama muncul kembali.

### 10.3 Sinkronisasi Lintas-Lapis yang Wajib Dijaga

Empat pasangan berikut **wajib berubah bersamaan**. Melewatkan salah satunya menghasilkan bug yang sulit dilacak:

| Pasangan | Konsekuensi bila tidak sinkron |
|---|---|
| `BE/app/core/content_limits.py` ↔ `FE/src/constants/contentLimits.ts` | Client ditolak 422 setelah mengisi form panjang — UI mengizinkan apa yang server tolak |
| `PERMISSION_CATALOG` ↔ migrasi permission ↔ `ROLE_PERMISSIONS` di seed | Role hasil seed berbeda dari role hasil migrasi; permission hantu yang tidak memberi hak apa pun |
| `section_key` di `page_sections` ↔ `SECTION_REGISTRY` di FE | Seksi hilang dari halaman tanpa pesan error apa pun |
| Allowlist `sanitize.py` ↔ ekstensi rich text editor di FE | Formatting yang admin terapkan hilang senyap setelah Save |

### 10.4 Definition of Done per Modul

Sebuah modul dinyatakan selesai hanya bila seluruh baris berikut terpenuhi:

```
[ ] Model + migrasi (upgrade DAN downgrade teruji)
[ ] 5 file modul lengkap sesuai kontrak §3.1
[ ] Endpoint publik + admin mengikuti pola baku §7.5
[ ] Guardrail panjang teks & jumlah item ditegakkan di BE
[ ] Konstanta batas dicerminkan di FE
[ ] RBAC: permission terdaftar, router ter-gate, tombol UI ter-gate
[ ] Rich text (bila ada) disanitasi di service layer saat menyimpan
[ ] Komponen FE terdaftar di section registry
[ ] Form bespoke di CMS, bukan form generik
[ ] Empty state, loading state, dan error state ditangani
[ ] Save di CMS terbukti berdampak di situs publik
[ ] tsc -b lolos; lint lolos
```

---

*Untuk struktur folder, tanggung jawab per file, konvensi penamaan, dan panduan provisioning project client baru, lanjutkan ke [`PROJECT-DIRECTORY-STRUCTURE.md`](PROJECT-DIRECTORY-STRUCTURE.md).*
