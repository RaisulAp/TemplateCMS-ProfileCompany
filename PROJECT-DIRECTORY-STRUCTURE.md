# PROJECT DIRECTORY STRUCTURE — Company Profile + CMS Template

> **Jenis dokumen:** Reusable Template Guide (bukan dokumentasi satu project)
> **Cakupan:** Struktur folder, tanggung jawab file, standar kode, dan provisioning project client baru
> **Versi template:** 2.0 · **Sifat:** Preskriptif — struktur di bawah adalah *standar yang harus diikuti*
> **Dokumen pendamping:** [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) — arsitektur sistem & protokol komunikasi BE↔FE

---

## Cara Memakai Dokumen Ini

Dokumen ini adalah **peta struktur project yang direplikasi** untuk setiap client company. Ia menjawab tiga pertanyaan: *file apa yang harus ada*, *apa tanggung jawab masing-masing*, dan *bagaimana mengkloning seluruhnya untuk perusahaan baru*.

Placeholder yang dipakai di dokumen ini identik dengan [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md):

| Placeholder | Contoh nilai |
|---|---|
| `{COMPANY_NAME}` | `PT Acme Solusi Digital` |
| `{COMPANY_SHORT}` | `Acme` |
| `{COMPANY_CODE}` | `acme` — slug lowercase untuk nama DB, user DB, nama paket |
| `{SITE_DOMAIN}` / `{API_DOMAIN}` | `acme.co.id` / `api.acme.co.id` |
| `{ADMIN_ROUTE}` | `panel-acme` — **wajib diacak per client** |
| `{ADMIN_EMAIL}` | `admin@acme.co.id` |
| `{PRIMARY_COLOR}` / `{ACCENT_COLOR}` | `#1E4DD8` / `#F0A500` |

---

## Daftar Isi

1. [Root Directory Tree](#1-root-directory-tree)
2. [Backend Deep-Dive Structure](#2-backend-deep-dive-structure)
3. [Frontend Structure & Theming](#3-frontend-structure--theming)
4. [Katalog Modul: Inti vs Opsional](#4-katalog-modul-inti-vs-opsional)
5. [How to Provision a New Company Project](#5-how-to-provision-a-new-company-project)
6. [Standar `.gitignore`](#6-standar-gitignore)
7. [Best Practice Guidelines](#7-best-practice-guidelines)

---

## 1. Root Directory Tree

### 1.1 Struktur Tingkat Atas

```
{COMPANY_CODE}-company-profile/
├── Arsitektur/                     # ★ Dokumen template ini (dibawa ke setiap project baru)
│   ├── ARCHITECTURE-SPEC.md
│   └── PROJECT-DIRECTORY-STRUCTURE.md
│
├── BE/                             # ★ Backend — FastAPI + PostgreSQL
├── FE/                             # ★ Frontend — Vite + React + TypeScript
│
├── .gitignore                      # Standar boilerplate (§6.2)
└── README.md                       # Ringkasan project + link ke Arsitektur/
```

> **Prinsip kebersihan root:** hanya `BE/`, `FE/`, dan `Arsitektur/` yang dibawa ke project baru. Folder referensi desain, arsip iterasi lama, atau prototipe HTML statis **tidak boleh** ikut disalin — mereka menjadi sumber kebingungan bagi developer/agent berikutnya yang tidak tahu mana yang runtime dan mana yang bukan. Bila referensi visual memang diperlukan, letakkan di luar repo atau di branch terpisah.

### 1.2 Backend — Pohon Direktori Lengkap

```
BE/
├── .env                            # ⛔ RAHASIA — jangan pernah di-commit
├── .env.example                    # ✅ Template env (tanpa nilai rahasia)
├── .gitignore                      # ✅ Wajib ada (§6.1)
├── alembic.ini                     # Konfigurasi Alembic
├── requirements.txt                # Dependensi Python — versi terkunci EKSAK
├── seed_initial_data.py            # Bootstrap roles + superadmin (idempoten)
├── seed_company_content.py         # Konten placeholder client (opsional, mudah dibuang)
├── run.sh / run.bat                # Helper menjalankan uvicorn dari venv
├── README.md                       # Panduan setup & deploy khusus project ini
│
├── venv/                           # ⛔ Virtual environment
│
├── migrations/                     # Alembic
│   ├── env.py                      # Runner async; target_metadata = Base.metadata
│   ├── script.py.mako              # Template revisi baru
│   └── versions/
│       ├── 0001_create_roles.py
│       ├── 0002_create_users.py
│       └── …                       # Linear, satu head, tanpa branch
│
└── app/                            # ★ Paket aplikasi
    ├── __init__.py
    ├── main.py                     # Entry: FastAPI app, middleware, mount, catch-all
    │
    ├── core/                       # Cross-cutting concerns (tanpa state domain)
    │   ├── __init__.py             # Re-export `settings`
    │   ├── config.py               # Settings(BaseSettings) — seluruh env var
    │   ├── security.py             # get_current_user, require_roles, require_permission
    │   ├── permissions.py          # PERMISSION_CATALOG + ALL_PERMISSION_KEYS
    │   ├── content_limits.py       # Konstanta batas panjang teks & jumlah item
    │   ├── sanitize.py             # sanitize_html() — allowlist rich text
    │   ├── limiter.py              # Rate limiter per-IP
    │   ├── http_cache.py           # PublicApiCacheMiddleware (ETag + Cache-Control)
    │   ├── seo.py                  # Dynamic Meta Injection, render_spa, DIST_DIR
    │   └── feeds.py                # build_robots_txt(), build_sitemap_xml()
    │
    ├── db/
    │   ├── __init__.py             # Re-export Base, engine, AsyncSessionLocal, get_db
    │   ├── base.py                 # declarative_base() + import SEMUA model
    │   └── session.py              # create_async_engine, async_sessionmaker, get_db()
    │
    ├── models/                     # SQLAlchemy ORM — dikelompokkan per grup domain
    │   ├── __init__.py             # Barrel export + __all__
    │   ├── role.py                 # roles
    │   ├── user.py                 # users
    │   ├── auth.py                 # refresh_tokens
    │   ├── media.py                # media_assets
    │   ├── branding.py             # branding_settings, navigation_items
    │   ├── page_section.py         # page_sections (layer komposisi)
    │   ├── company.py              # company_info, hero_section, footer_section + koleksinya
    │   ├── legal.py                # legal_documents
    │   ├── content.py              # articles, article_images, categories, tags   [opsional]
    │   └── collections.py          # tabel Tipe B modul opsional yang aktif
    │
    ├── modules/                    # ★ Satu paket per domain bisnis
    │   ├── __init__.py
    │   ├── MODULE_TEMPLATE.md      # ★ Kontrak wajib saat membuat modul baru
    │   │
    │   ├── auth/                   # ── INTI
    │   │   ├── __init__.py  router.py  schemas.py  service.py
    │   ├── users/                  # ── INTI
    │   │   ├── __init__.py  router.py  schemas.py  service.py  repository.py
    │   ├── roles/                  # ── INTI
    │   │   ├── __init__.py  router.py  schemas.py  service.py  repository.py
    │   ├── media/                  # ── INTI
    │   │   ├── __init__.py  router.py  schemas.py  service.py  repository.py
    │   ├── branding/               # ── INTI  (branding + navigation)
    │   │   ├── __init__.py  router_public.py  router_admin.py  schemas.py  service.py  repository.py
    │   ├── company/                # ── INTI  (company_info, hero, footer, trust strip)
    │   │   ├── __init__.py  router_public.py  router_admin.py  schemas.py  service.py  repository.py
    │   ├── pages/                  # ── INTI  (page_sections + composite endpoint)
    │   │   ├── __init__.py  router_public.py  router_admin.py  schemas.py  service.py  repository.py
    │   ├── legal/                  # ── INTI
    │   │   ├── __init__.py  router_public.py  router_admin.py  schemas.py  service.py  repository.py
    │   │
    │   ├── articles/               # ── OPSIONAL: blog / news
    │   ├── portfolio/              # ── OPSIONAL: projects / clients
    │   ├── highlights/             # ── OPSIONAL: value proposition / "why us"
    │   ├── timeline/               # ── OPSIONAL: perjalanan / milestone
    │   ├── services/               # ── OPSIONAL
    │   ├── products/               # ── OPSIONAL
    │   ├── team/                   # ── OPSIONAL
    │   ├── testimonials/           # ── OPSIONAL
    │   ├── faq/                    # ── OPSIONAL
    │   ├── careers/                # ── OPSIONAL
    │   └── contact_form/           # ── OPSIONAL: kiriman form kontak
    │
    └── static/
        └── media/                  # ⛔ Upload runtime
            ├── .gitkeep
            └── YY/MM/DD/<uuid>.ext #    Folder per tanggal upload
```

### 1.3 Frontend — Pohon Direktori Lengkap

```
FE/
├── .env.development                # VITE_API_BASE_URL=http://localhost:8000
├── .env.production                 # VITE_API_BASE_URL=  (kosong → same-origin)
├── .env.example
├── .gitignore
├── index.html                      # Shell SPA — head-nya dimodifikasi meta injection
├── package.json                    # "name": "{COMPANY_CODE}-web"
├── package-lock.json
├── vite.config.ts
├── eslint.config.js
├── tsconfig.json / tsconfig.app.json / tsconfig.node.json
├── README.md
│
├── node_modules/                   # ⛔
├── dist/                           # ⛔ output build — disajikan FastAPI di produksi
│
├── public/                         # Disalin verbatim ke dist/ (tanpa proses build)
│   ├── favicon.svg                 # Fallback; favicon sebenarnya dari branding CMS
│   └── assets/                     # Aset statis yang tidak dikelola CMS
│
└── src/
    ├── main.tsx                    # ★ Entry: BrowserRouter + route + lazy split
    ├── index.css                   # Import Tailwind + token brand (§3.4)
    ├── vite-env.d.ts
    │
    ├── assets/                     # Aset yang di-import kode (di-hash saat build)
    │
    ├── api/                        # ★ Client API PUBLIK (tanpa auth, fetch polos)
    │   ├── branding.ts             # + resolveMediaUrl()
    │   ├── navigation.ts
    │   ├── pages.ts                # Endpoint komposit /public/pages/{slug}
    │   ├── company.ts
    │   ├── legal.ts
    │   └── <modul-opsional>.ts     # articles.ts, portfolio.ts, services.ts, …
    │
    ├── components/
    │   ├── index.ts                # Barrel re-export
    │   ├── common/                 # Header, Footer, ThemeToggle, Skeleton, InlineNotFound, …
    │   ├── sections/               # ★ Satu komponen per section_key registry
    │   │   ├── HeroSection.tsx
    │   │   ├── TrustStripSection.tsx
    │   │   ├── MetricsSection.tsx
    │   │   ├── HighlightsSection.tsx
    │   │   ├── TimelineSection.tsx
    │   │   ├── PortfolioSection.tsx
    │   │   ├── ArticlesSection.tsx
    │   │   ├── ContactSection.tsx
    │   │   └── index.ts
    │   └── styles/                 # CSS per komponen
    │
    ├── pages/                      # Halaman publik
    │   ├── HomePage.tsx            # Merender seksi via SECTION_REGISTRY + usePageSections
    │   ├── ArticlesListPage.tsx  ArticleDetailPage.tsx     [bila modul articles aktif]
    │   ├── LegalDocumentPage.tsx
    │   └── NotFoundPage.tsx
    │
    ├── layouts/
    │   ├── RootLayout.tsx          # Header + <Outlet/> + Footer
    │   └── NotFoundLayout.tsx      # Sengaja TANPA Header (punya navigasi sendiri)
    │
    ├── context/
    │   ├── BrandingContext.tsx     # ★ Branding dari API → CSS custom properties
    │   ├── NavigationContext.tsx
    │   └── SiteContentContext.tsx
    │
    ├── hooks/
    │   ├── usePageSections.ts      # Urutan/visibilitas seksi
    │   ├── useTheme.ts  useIsDarkMode.ts
    │   └── …
    │
    ├── constants/
    │   ├── sectionRegistry.ts      # ★ SECTION_REGISTRY + DEFAULT_SECTION_KEYS
    │   ├── contentLimits.ts        # ★ Cermin BE app/core/content_limits.py
    │   └── index.ts
    │
    ├── styles/
    │   ├── tokens.css              # ★ CSS custom properties — titik ganti tema (§3.4)
    │   └── global.css
    │
    └── admin/                      # ★ ADMIN CMS — sub-aplikasi terisolasi
        ├── AdminApp.tsx            # Router admin, lazy per halaman
        ├── admin.css               # Style khusus admin
        ├── types.ts
        │
        ├── api/                    # ★ Client API ADMIN (cookie auth)
        │   ├── client.ts           # ★ apiFetch + ApiError + refresh single-flight
        │   ├── auth.ts  media.ts  branding.ts  navigation.ts
        │   ├── company.ts  pages.ts  legal.ts  roles.ts  users.ts
        │   └── <modul-opsional>.ts
        │
        ├── components/             # Design system Admin CMS
        │   ├── DataTable.tsx  Modal.tsx  ConfirmDialog.tsx  Pagination.tsx
        │   ├── FormField.tsx  Input.tsx  Select.tsx  Textarea.tsx  CharCount.tsx
        │   ├── RichTextEditor.tsx  FileDropzone.tsx  SortableList.tsx  MediaPicker.tsx
        │   ├── ColorPaletteField.tsx  IconPicker.tsx
        │   ├── Sidebar.tsx  Topbar.tsx  PageHeader.tsx  StatCard.tsx
        │   ├── EmptyState.tsx  LoadingState.tsx  TableSkeleton.tsx
        │   └── ui/                 # Button.tsx, Switch.tsx, Badge.tsx
        │
        ├── context/                # AdminAuthContext.tsx, SidebarContext.tsx
        ├── hooks/                  # useAsyncData.ts, useDebouncedValue.ts, useToast.ts
        ├── layouts/                # AdminDashboardLayout.tsx
        ├── routes/                 # ProtectedRoute.tsx, RequireRole.tsx
        └── pages/
            ├── Login.tsx  Dashboard.tsx  NotFound.tsx
            ├── PageComposerPage.tsx     # Reorder & toggle seksi (superadmin)
            ├── BrandingPage.tsx         # ★ Logo, palet, metadata SEO
            ├── NavigationPage.tsx       # ★ Susun menu
            ├── RolesPage.tsx
            ├── users/                   # UsersListPage, UserFormPage
            ├── legal/                   # LegalListPage, LegalFormPage
            └── <modul-opsional>/        # Form bespoke per modul aktif
```

---

## 2. Backend Deep-Dive Structure

### 2.1 `app/main.py` — Entry Point

Satu-satunya file yang merakit aplikasi. Tanggung jawabnya, **berurutan**:

| # | Blok | Keterangan |
|---|---|---|
| 1 | Import router | Urutan import bermakna: modul yang dipakai `core.security`/`core.seo` harus di-import lebih dulu agar tidak terjadi circular import yang setengah terinisialisasi |
| 2 | `lifespan` | Log startup; `await engine.dispose()` saat shutdown |
| 3 | `FastAPI(...)` | Title/version/description dari `settings`; `/docs`, `/redoc`, `/openapi.json` |
| 4 | Rate limiter | `app.state.limiter`, handler `RateLimitExceeded`, middleware |
| 5 | CORS | `allow_origins=settings.CORS_ORIGINS_LIST`, `allow_credentials=True` |
| 6 | `PublicApiCacheMiddleware` | ETag untuk `GET /api/v1/public/*` |
| 7 | `include_router(...)` | Seluruh router modul aktif |
| 8 | `mount("/media", StaticFiles)` | Direktori dibuat otomatis bila belum ada |
| 9 | `GET /health` | Health check |
| 10 | `mount("/assets", ImmutableStaticFiles)` | Build Vite, `max-age=31536000, immutable` |
| 11 | `/robots.txt`, `/sitemap.xml` | Digenerate dinamis |
| 12 | **`GET /{full_path:path}`** | **Catch-all — WAJIB TERAKHIR.** File statis dari `dist` (dengan guard path traversal), atau SPA + meta injection + status code asli |

> 🔴 **Aturan tidak bisa ditawar:** setiap route baru ditambahkan **di atas** blok catch-all. Catch-all yang terdaftar lebih awal akan menelan `/api/*` dan mematikan seluruh backend.

### 2.2 `app/core/` — Cross-Cutting Concerns

Berisi hal yang dipakai lintas domain dan **tidak memiliki state domain**. Boleh di-import siapa saja; sebaliknya `core` tidak boleh bergantung pada modul domain — kecuali `security.py` (butuh service auth) dan `seo.py`/`feeds.py` (butuh service konten), yang ditangani lewat urutan import di `main.py`.

| File | Tanggung jawab | Isi kunci |
|---|---|---|
| `config.py` | Satu-satunya sumber konfigurasi | `class Settings(BaseSettings)` + `settings = Settings()`; property `CORS_ORIGINS_LIST` |
| `security.py` | Autentikasi & otorisasi | `AuthException`, `PermissionException`, `get_current_user`, `get_current_user_with_role`, `require_roles(*names)`, `require_permission(key)`, `role_has_permission(role, key)` |
| `permissions.py` | Katalog permission | `PERMISSION_CATALOG` (list dict `key`/`label`/`description`), `ALL_PERMISSION_KEYS` |
| `content_limits.py` | Guardrail konten | Konstanta batas panjang teks + batas min/max item per koleksi. **Setiap angka disertai komentar alasan kalibrasinya** |
| `sanitize.py` | Keamanan konten | `sanitize_html()` — allowlist yang persis sepadan dengan output editor; `link_rel="noopener noreferrer"`; `url_schemes={http, https, mailto}` |
| `limiter.py` | Rate limiting | Limiter per-IP dengan default global |
| `http_cache.py` | Conditional GET | `PublicApiCacheMiddleware` — ETag SHA-256(body)[:16], `max-age=60, must-revalidate` |
| `seo.py` | Dynamic Meta Injection | `DIST_DIR`, `MetaTags`, `render_spa()`, `build_meta_for_path()` + builder per jenis halaman |
| `feeds.py` | Berkas SEO | `build_robots_txt(base_url)` (termasuk `Disallow: /{ADMIN_ROUTE}`), `build_sitemap_xml(db, base_url)` |

### 2.3 `app/db/` — Lapisan Database

| File | Tanggung jawab | Catatan |
|---|---|---|
| `session.py` | Engine & session factory | `create_async_engine(DATABASE_URL, echo=DEBUG, pool_pre_ping=True, pool_size=10, max_overflow=20)`; `async_sessionmaker(expire_on_commit=False, autoflush=False)`; dependency `get_db()` |
| `base.py` | Declarative Base + registry model | `Base = declarative_base()` lalu **import seluruh model**. Tanpa ini, `alembic --autogenerate` tidak melihat tabel yang belum di-import |
| `__init__.py` | Barrel | Re-export `Base`, `engine`, `AsyncSessionLocal`, `get_db` |

> ⚠️ `expire_on_commit=False` disengaja: setelah `commit()`, objek ORM tetap dapat dibaca untuk serialisasi respons tanpa memicu lazy-load — yang akan gagal di engine async.

### 2.4 `app/models/` — ORM Models

Model **dikelompokkan per grup domain dalam satu file**, bukan satu file per tabel. Tabel dalam satu grup selalu berubah bersama-sama.

**Konvensi kolom yang konsisten:**

```python
id          = Column(BigInteger, primary_key=True, autoincrement=True)
created_at  = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
updated_at  = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)
sort_order  = Column(Integer, default=0, nullable=False)          # tabel Tipe B
is_visible  = Column(Boolean, default=True, nullable=False)       # tabel Tipe B
status      = Column(String(20), default="draft", nullable=False, index=True)   # Tipe C
slug        = Column(String(255), unique=True, nullable=False, index=True)      # Tipe C
media_id    = Column(BigInteger, ForeignKey("media_assets.id"), nullable=True)  # relasi media
```

> Tabel referensi kecil yang jumlah barisnya terbatas secara alami (mis. `roles`) boleh memakai `Integer` untuk `id`.

**Aturan relasi media:** setiap referensi gambar adalah **FK ke `media_assets`**, tidak pernah kolom string URL. Field `url`/`alt`/`width`/`height` diekspos sebagai **property yang mem-proxy ke `MediaAsset`**:

```python
class SomeEntity(Base):
    media_id = Column(BigInteger, ForeignKey("media_assets.id"), nullable=True)
    media    = relationship("MediaAsset")

    @property
    def url(self) -> str | None:
        return self.media.url if self.media else None

    @property
    def alt(self) -> str | None:
        return self.media.alt_text if self.media else None
```

FK sengaja **`RESTRICT`**, bukan `CASCADE` — menghapus aset yang masih dipakai gagal keras dengan pesan ramah, bukan diam-diam merusak halaman lain.

### 2.5 `app/modules/` — Kontrak Struktur Modul

**Setiap modul WAJIB mengikuti kontrak file berikut.** Simpan referensinya di `app/modules/MODULE_TEMPLATE.md` agar dibaca setiap developer/agent yang menambah modul.

| File | Wajib? | Tanggung jawab | Larangan |
|---|:---:|---|---|
| `__init__.py` | ✅ | *Public surface* modul: `from .router import router`, `from .service import XService`, dst + `__all__` | Jangan `import *` |
| `schemas.py` | ✅ | Pydantic request & response. Guardrail panjang memakai konstanta `core.content_limits` | Jangan pakai schema modul lain |
| `service.py` | ✅ | Business logic, orkestrasi repository, sanitasi | Jangan tulis query SQLAlchemy langsung |
| `repository.py` | ⚠️ Sangat disarankan | Query & transaksi, eager-loading `selectinload`. Boleh define domain exception | Jangan import `fastapi` |
| `router.py` | ✅ salah satu | Endpoint untuk modul tanpa sisi publik (auth, users, roles, media) | Jangan panggil repository langsung |
| `router_public.py` + `router_admin.py` | ✅ salah satu | Modul dengan dua sisi | Sama seperti di atas |

**Pemisahan public vs admin bukan hanya soal prefix URL:**

| Aspek | `router_public.py` | `router_admin.py` |
|---|---|---|
| Prefix | `/api/v1/public/<resource>` | `/api/v1/admin/<resource>` |
| Auth | **Tidak ada** | `Depends(get_current_user_with_role)` / `require_permission(...)` |
| Filter data | Hanya konten tayang (`status='published'`, `is_visible`, dokumen aktif) | Seluruh data termasuk draft |
| Schema respons | `XPublicResponse` — payload minimal, **tanpa** field internal | `XResponse` — lengkap termasuk `status`, `created_at`, `updated_at` |
| Caching | Terkena `PublicApiCacheMiddleware` (ETag) | Tidak di-cache |
| Tag OpenAPI | `Public · <Domain>` | `Admin · <Domain>` |

**Kerangka modul referensi** (salin ini saat membuat modul baru):

```
<domain>/
├── __init__.py          → export public_router, admin_router, <Domain>Service,
│                          <Domain>Repository, seluruh schema
├── router_public.py     → GET ""            (list tayang)
│                          GET "/{slug}"     (detail; 404 bila belum tayang)
├── router_admin.py      → CRUD + PATCH status/visibility + PUT reorder
│                          Dependency alias: _can_view / _can_edit
│                          Helper gate berbasis body bila perlu
├── schemas.py           → <D>Create, <D>Update, <D>Response, <D>ListResponse,
│                          <D>PublicResponse, <D>PublicListResponse
├── service.py           → <Domain>Service: sanitasi, aturan min/max, delegasi repo
└── repository.py        → LOAD_OPTIONS (selectinload), <Domain>Repository,
                           domain exception bila ada
```

### 2.6 `migrations/` — Alembic

| Path | Tanggung jawab |
|---|---|
| `env.py` | Runner async; URL dari `settings.DATABASE_URL`; `target_metadata = Base.metadata` |
| `script.py.mako` | Template file revisi baru |
| `versions/NNNN_*.py` | Revisi individual — linear, satu head |

Konvensi revisi lengkap ada di [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §3.4.

### 2.7 Naming Conventions (Backend)

| Elemen | Aturan | ✅ Benar | ❌ Salah |
|---|---|---|---|
| **Nama tabel** | `snake_case`, **jamak** | `portfolio_logos`, `timeline_items` | `PortfolioLogo`, `portfolio_logo` |
| **Tabel singleton** | `snake_case` **tunggal** + suffix `_section`/`_settings`/`_info` | `hero_section`, `branding_settings`, `company_info` | `heros`, `hero` |
| **Association table** | Gabungan kedua tabel, jamak | `article_tags` | `tag_article_map` |
| **Kelas Model** | `PascalCase`, **tunggal** | `PortfolioLogo`, `TimelineItem` | `PortfolioLogos` |
| **File model** | `snake_case` per **grup domain** | `collections.py`, `branding.py` | `PortfolioLogo.py` |
| **Kolom** | `snake_case`; FK = `<tabel_tunggal>_id` | `category_id`, `media_id`, `sort_order` | `categoryId`, `fk_category` |
| **Nama modul** | `snake_case`, **jamak** (kecuali tak terhitung) | `articles/`, `page_sections/`, `media/` | `Article/`, `articleModule/` |
| **Kelas Service** | `<Domain>Service` (tunggal) | `ArticleService`, `MediaService` | `ArticlesService` |
| **Kelas Repository** | `<Entitas>Repository` (tunggal) | `TimelineItemRepository` | `TimelineRepo` |
| **Schema request** | `<Entitas><Aksi>Request` / `<Entitas><Aksi>` | `ArticleCreateRequest`, `CategoryUpdate` | `CreateArticle`, `ArticleIn` |
| **Schema response** | `<Entitas>Response` | `ArticleResponse`, `RoleResponse` | `ArticleOut`, `ArticleDTO` |
| **Schema publik** | `<Entitas>Public…Response` | `ArticlePublicDetailResponse` | `PublicArticle` |
| **Schema list** | `<Entitas>ListResponse` → `{ total, items }` | `ArticleListResponse` | `ArticlesResult` |
| **Prefix endpoint** | `/api/v1/{public\|admin}/<resource-kebab>` | `/api/v1/admin/page-sections` | `/api/v1/pageSections` |
| **Path segment** | `kebab-case` | `/legal/privacy-policy` | `/legal/privacyPolicy` |
| **Tag OpenAPI** | `Public · <Domain>` / `Admin · <Domain>` | `Admin · Articles` | `articles-admin` |
| **Nama fungsi endpoint** | `snake_case`, kata kerja | `list_articles`, `update_status` | `getArticles` |
| **File migrasi** | `NNNN_<snake_case>.py` | `0021_create_timeline_items.py` | `add_timeline.py` |
| **Revision id** | String numerik stabil | `revision = '021'` | `revision = 'a3f9c2'` |
| **Kunci permission** | `snake_case`, `<kata kerja>_<objek>` | `manage_articles`, `delete_media` | `articles.manage` |
| **`section_key`** | `snake_case`, tunggal & deskriptif | `hero`, `timeline`, `portfolio` | `TimelineSection`, `sec_3` |
| **Variabel environment** | `SCREAMING_SNAKE_CASE` | `ACCESS_TOKEN_EXPIRE_MINUTES` | `accessTokenExpire` |

---

## 3. Frontend Structure & Theming

### 3.1 Tiga Aturan yang Melindungi Integrasi API

Tujuan struktur FE ini: **tema/desain dapat diganti total tanpa menyentuh integrasi API.**

**Aturan 1 — Lapisan API terisolasi dan satu-satunya yang mengenal HTTP.**

```
src/api/*.ts          ← SATU-SATUNYA tempat URL & bentuk payload publik didefinisikan
src/admin/api/*.ts    ← SATU-SATUNYA tempat URL & bentuk payload admin didefinisikan
```

Tidak boleh ada `fetch()` di dalam komponen, halaman, atau layout. Mengganti tema = mengganti isi `components/` + `styles/`; `api/` tidak tersentuh.

**Aturan 2 — Tipe TypeScript mengikuti bentuk API apa adanya.**

Interface memakai `snake_case` persis seperti respons BE. Tidak ada lapisan transformasi camelCase. Konsekuensinya: perubahan schema BE langsung muncul sebagai type error saat `tsc -b`, bukan `undefined` senyap saat runtime.

**Aturan 3 — Public dan Admin tidak saling meng-import.**

Kode publik **tidak boleh** meng-import dari `src/admin/*`, dan sebaliknya. Ini menjaga code-splitting tetap efektif. Bila ada helper yang dibutuhkan keduanya, **duplikasi disengaja** lebih dipilih daripada coupling — contoh: `resolveMediaUrl()` ada terpisah di kedua sisi.

### 3.2 Peta Folder & Tanggung Jawab

| Folder | Tanggung jawab | Boleh diganti saat re-theme? |
|---|---|---|
| `main.tsx` | Entry: `BrowserRouter`, route, `React.lazy` per halaman | ⚠️ Hanya bila struktur route berubah |
| `api/` | **Kontrak API publik** | ❌ **Jangan sentuh** |
| `admin/api/` | **Kontrak API admin** (`apiFetch`, `ApiError`, refresh single-flight) | ❌ **Jangan sentuh** |
| `constants/sectionRegistry.ts` | Peta `section_key → komponen` | ⚠️ Perbarui bila nama komponen berubah |
| `constants/contentLimits.ts` | Cermin `BE/app/core/content_limits.py` | ❌ Sinkron dengan BE |
| `context/BrandingContext.tsx` | Branding API → CSS custom properties | ⚠️ Boleh direfaktor, kontrak tetap |
| `components/sections/` | Satu komponen per seksi | ✅ **Target utama re-theme** |
| `components/common/` | Header, Footer, Skeleton, dll | ✅ **Target utama re-theme** |
| `styles/tokens.css` | Token desain | ✅ **Titik ganti tema utama** |
| `components/styles/`, `styles/` | CSS lain | ✅ |
| `pages/`, `layouts/` | Komposisi halaman | ✅ Struktur boleh; sumber data jangan |
| `hooks/` | Logika reusable | ⚠️ |
| `assets/`, `public/` | Aset statis | ✅ |
| `admin/components/`, `admin/pages/` | UI Admin CMS | ✅ Boleh di-reskin terpisah dari situs publik |

### 3.3 Dua Lapis Theming — Statis dan Dinamis

Sistem ini punya **dua** mekanisme tema yang saling melengkapi. Memahami pembagiannya penting agar tidak saling menimpa.

| Lapis | Sumber | Siapa yang mengubah | Kapan berlaku |
|---|---|---|---|
| **Statis** — struktur desain | `src/styles/tokens.css` | **Developer**, saat provisioning | Build time |
| **Dinamis** — identitas brand | `branding_settings` di DB | **Client**, lewat CMS | Runtime, per request |

Lapis statis mendefinisikan *sistem desain*: skala spacing, radius, tipografi, bayangan, breakpoint. Lapis dinamis hanya mengisi *warna brand dan aset identitas* ke dalam sistem itu.

### 3.4 `styles/tokens.css` — Titik Ganti Tema Statis

```css
:root {
  /* ── Brand (nilai awal; ditimpa runtime oleh BrandingContext) ──────── */
  --brand-primary:        {PRIMARY_COLOR};
  --brand-primary-hover:  color-mix(in srgb, var(--brand-primary) 85%, black);
  --brand-accent:         {ACCENT_COLOR};
  --brand-on-primary:     #ffffff;

  /* ── Netral ────────────────────────────────────────────────────────── */
  --surface:              #ffffff;
  --surface-muted:        #f6f7f9;
  --border:               #e3e6ec;
  --text:                 #14181f;
  --text-muted:           #5b6472;

  /* ── Tipografi ─────────────────────────────────────────────────────── */
  --font-sans:            'Inter', system-ui, sans-serif;
  --font-heading:         var(--font-sans);

  /* ── Bentuk & ritme ────────────────────────────────────────────────── */
  --radius-sm: 6px;  --radius-md: 12px;  --radius-lg: 20px;
  --space-unit: 4px;
  --shadow-card: 0 1px 2px rgb(0 0 0 / 0.06), 0 8px 24px rgb(0 0 0 / 0.06);
}

:root[data-theme='dark'] {
  --surface:       #0f1319;
  --surface-muted: #161b23;
  --border:        #262d38;
  --text:          #e8ecf2;
  --text-muted:    #9aa4b2;
}
```

**Aturan pemakaian token:**

- Komponen **tidak boleh** menulis nilai warna literal. Selalu `var(--brand-primary)`, `var(--text-muted)`, dst.
- Nilai brand di `:root` hanyalah **fallback saat branding belum termuat** — nilai sebenarnya di-set runtime dari CMS.
- Menambah warna baru berarti menambah token, bukan menulis hex di komponen.

### 3.5 Injeksi Branding Runtime

`BrandingContext` mengambil `/api/v1/public/branding` satu kali saat boot, lalu menuliskannya ke elemen root:

```ts
useEffect(() => {
  if (!branding) return;
  const root = document.documentElement;
  root.style.setProperty('--brand-primary', branding.primary_color);
  root.style.setProperty('--brand-accent',  branding.accent_color);

  // Favicon dan judul dokumen juga berasal dari CMS
  if (branding.favicon_url) {
    const link = document.querySelector<HTMLLinkElement>("link[rel='icon']");
    if (link) link.href = resolveMediaUrl(branding.favicon_url);
  }
}, [branding]);
```

> **Catatan SEO:** injeksi ini hanya untuk pengalaman browser. Crawler tetap dilayani oleh **meta injection sisi server** (`app/core/seo.py`), yang membaca `branding_settings` langsung dari DB dan menyuntikkannya ke `<head>` sebelum HTML dikirim. Keduanya harus membaca sumber yang sama agar tidak berbeda.

### 3.6 Prosedur Re-Theme yang Aman

```
1. JANGAN sentuh src/api/, src/admin/api/, src/constants/contentLimits.ts
2. Ganti nilai di src/styles/tokens.css (warna netral, tipografi, radius, spacing)
3. Tulis ulang komponen di components/sections/ — markup & class saja;
   pengambilan data tetap lewat context/hook yang ada
4. Pertahankan nama ekspor komponen, atau perbarui constants/sectionRegistry.ts
   ← registry adalah kontrak dengan BE: section_key tanpa entri di-skip diam-diam
5. Kalibrasi ulang batas panjang teks terhadap desain baru (viewport 360px),
   lalu perbarui DUA file: BE/app/core/content_limits.py DAN
   FE/src/constants/contentLimits.ts
6. npm run build → tsc -b menangkap setiap ketidakcocokan dengan lapisan API
```

**Kontrak FE ↔ BE yang tidak boleh dilanggar saat re-theme:**

| Kontrak | Konsekuensi bila dilanggar |
|---|---|
| Kunci `SECTION_REGISTRY` = `section_key` di `page_sections` | Seksi hilang dari halaman tanpa error |
| Nilai `contentLimits.ts` = `content_limits.py` | Client ditolak 422 setelah mengisi form panjang |
| `resolveMediaUrl()` dipakai untuk **setiap** URL media | Gambar rusak di dev (URL relatif ke origin FE) |
| `credentials: 'include'` di semua request admin | Semua request admin 401 |
| Warna dibaca dari CSS variable, bukan hex literal | Branding CMS tidak berpengaruh — Save tanpa dampak |
| State kosong dirender kosong, bukan fallback statis | Client tidak akan pernah bisa menghapus konten |

---

## 4. Katalog Modul: Inti vs Opsional

### 4.1 Matriks Modul

| Modul | Status | BE folder | FE section | Aktifkan bila client butuh |
|---|---|---|---|---|
| `auth` | 🔒 Inti | `modules/auth/` | — | Selalu |
| `users` | 🔒 Inti | `modules/users/` | — | Selalu |
| `roles` | 🔒 Inti | `modules/roles/` | — | Selalu |
| `media` | 🔒 Inti | `modules/media/` | — | Selalu |
| `branding` | 🔒 Inti | `modules/branding/` | — | Selalu |
| `company` | 🔒 Inti | `modules/company/` | `hero`, `trust_strip` | Selalu |
| `pages` | 🔒 Inti | `modules/pages/` | — | Selalu |
| `legal` | 🔒 Inti | `modules/legal/` | — | Selalu |
| `highlights` | ⚪ Opsional | `modules/highlights/` | `highlights` | Ada value proposition / keunggulan |
| `timeline` | ⚪ Opsional | `modules/timeline/` | `timeline` | Ada sejarah/milestone perusahaan |
| `portfolio` | ⚪ Opsional | `modules/portfolio/` | `portfolio` | Ada klien/proyek yang ditampilkan |
| `services` | ⚪ Opsional | `modules/services/` | `services` | Perusahaan jasa |
| `products` | ⚪ Opsional | `modules/products/` | `products` | Perusahaan produk |
| `articles` | ⚪ Opsional | `modules/articles/` | `articles` | Ada blog/berita |
| `team` | ⚪ Opsional | `modules/team/` | `team` | Menampilkan profil tim |
| `testimonials` | ⚪ Opsional | `modules/testimonials/` | `testimonials` | Ada kutipan klien |
| `faq` | ⚪ Opsional | `modules/faq/` | `faq` | Banyak pertanyaan berulang |
| `careers` | ⚪ Opsional | `modules/careers/` | `careers` | Rutin membuka lowongan |
| `contact_form` | ⚪ Opsional | `modules/contact_form/` | — | Butuh form kontak (bukan hanya link) |

### 4.2 Cara Menghapus Modul Opsional (bersih, tanpa sisa)

Modul yang tidak dipakai **wajib dihapus seluruhnya**. Modul yang dibiarkan ada tapi tak terpakai muncul di Swagger, di sidebar CMS, dan di scan keamanan sebagai permukaan serangan tanpa pemilik.

```
── BACKEND ────────────────────────────────────────────────────────────
[ ] Hapus folder app/modules/<domain>/
[ ] Hapus model terkait dari app/models/<file>.py
[ ] Hapus entri dari app/models/__init__.py (import DAN __all__)
[ ] Hapus import di app/db/base.py
[ ] Hapus include_router() di app/main.py
[ ] Hapus kunci permission dari app/core/permissions.py
[ ] Hapus konstanta batas dari app/core/content_limits.py
[ ] Hapus resolver section_key di modul pages
[ ] Hapus migrasi tabelnya  ← hanya bila project BELUM pernah dideploy;
    bila sudah, buat migrasi baru yang men-drop tabelnya

── FRONTEND ───────────────────────────────────────────────────────────
[ ] Hapus src/api/<domain>.ts dan src/admin/api/<domain>.ts
[ ] Hapus komponen di src/components/sections/ + entri di sections/index.ts
[ ] Hapus entri dari src/constants/sectionRegistry.ts (REGISTRY dan DEFAULT_KEYS)
[ ] Hapus halaman admin di src/admin/pages/<domain>/
[ ] Hapus entri sidebar di src/admin/components/Sidebar.tsx
[ ] Hapus konstanta batas dari src/constants/contentLimits.ts

── VERIFIKASI ─────────────────────────────────────────────────────────
[ ] Cari sisa referensi: grep -ri "<domain>" BE/app FE/src
[ ] npm run build lolos
[ ] Buka /docs — endpoint modul sudah tidak ada
[ ] Buka CMS — menu sidebar sudah tidak ada
```

### 4.3 Cara Menambah Modul Baru

Prosedur lengkap 20 langkah ada di [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §9 (Extension Playbook).

---

## 5. How to Provision a New Company Project

Bab ini adalah **prosedur inti template**: mengubah boilerplate ini menjadi project untuk client baru.

### 5.1 Prasyarat

| Komponen | Versi minimum | Verifikasi |
|---|---|---|
| Python | 3.10+ | `python --version` |
| PostgreSQL | 14+ | `psql --version` |
| Node.js | 20+ | `node --version` |
| npm | 10+ | `npm --version` |

### 5.2 Langkah 1 — Kumpulkan Nilai Placeholder

Isi tabel ini **sebelum** menyentuh kode. Menebak di tengah jalan menghasilkan penggantian setengah-setengah yang sulit dilacak.

| Placeholder | Nilai untuk client ini |
|---|---|
| `{COMPANY_NAME}` | `______________________` |
| `{COMPANY_SHORT}` | `______________________` |
| `{COMPANY_CODE}` | `______________________` (lowercase, tanpa spasi) |
| `{SITE_DOMAIN}` | `______________________` |
| `{API_DOMAIN}` | `______________________` (kosongkan bila same-origin) |
| `{ADMIN_ROUTE}` | `______________________` (**acak, jangan `admin`**) |
| `{ADMIN_EMAIL}` | `______________________` |
| `{PRIMARY_COLOR}` | `#______` |
| `{ACCENT_COLOR}` | `#______` |
| Modul opsional aktif | `______________________` (lihat §4.1) |

### 5.3 Langkah 2 — Salin Kerangka Template

Salin **hanya** `BE/`, `FE/`, dan `Arsitektur/`, tanpa artefak runtime:

```
JANGAN disalin:
  BE/venv/    BE/.env    BE/__pycache__/    BE/.git/    BE/app/static/media/*
  FE/node_modules/       FE/dist/           FE/.git/
```

```bash
mkdir {COMPANY_CODE}-company-profile && cd {COMPANY_CODE}-company-profile

# macOS / Linux
rsync -a --exclude venv --exclude __pycache__ --exclude .git \
      --exclude '.env' --exclude 'app/static/media/*' \
      ../template/BE/ ./BE/
rsync -a --exclude node_modules --exclude dist --exclude .git \
      ../template/FE/ ./FE/
cp -r ../template/Arsitektur ./Arsitektur

# Windows PowerShell
robocopy ..\template\BE .\BE /E /XD venv __pycache__ .git media /XF .env
robocopy ..\template\FE .\FE /E /XD node_modules dist .git
robocopy ..\template\Arsitektur .\Arsitektur /E
```

Inisialisasi repo baru:

```bash
git init
# Pastikan .gitignore (§6) sudah ada SEBELUM commit pertama
git add . && git commit -m "chore: bootstrap {COMPANY_SHORT} company profile from template"
```

> 🔴 **Buat `.gitignore` sebelum commit pertama.** Bila `.env` sempat masuk riwayat, menambahkannya ke `.gitignore` kemudian **tidak** menghapusnya dari riwayat — `JWT_SECRET` dan kredensial database harus dirotasi, bukan sekadar dihapus dari commit terbaru.

### 5.4 Langkah 3 — Siapkan Database

```sql
-- psql -U postgres
CREATE DATABASE {COMPANY_CODE}_db;
CREATE USER {COMPANY_CODE} WITH ENCRYPTED PASSWORD '<password-kuat>';
GRANT ALL PRIVILEGES ON DATABASE {COMPANY_CODE}_db TO {COMPANY_CODE};
\c {COMPANY_CODE}_db
GRANT ALL PRIVILEGES ON SCHEMA public TO {COMPANY_CODE};
```

### 5.5 Langkah 4 — Setup Backend

```bash
cd BE
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux

python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5.6 Langkah 5 — Konfigurasi `.env`

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

Isi — **lima nilai wajib diubah**:

```ini
# ── Wajib diubah per client ────────────────────────────────
DATABASE_URL=postgresql+asyncpg://{COMPANY_CODE}:<password>@localhost:5432/{COMPANY_CODE}_db
JWT_SECRET=<python -c "import secrets; print(secrets.token_urlsafe(48))">
SEED_ADMIN_EMAIL={ADMIN_EMAIL}
SEED_ADMIN_PASSWORD=<password-kuat-sementara>
ADMIN_ROUTE={ADMIN_ROUTE}

# ── Identitas API ──────────────────────────────────────────
API_TITLE={COMPANY_SHORT} API
API_DESCRIPTION=CMS Backend for {COMPANY_NAME} Company Profile
API_VERSION=1.0.0

# ── Development ────────────────────────────────────────────
APP_ENV=development
DEBUG=true
COOKIE_SECURE=false
COOKIE_SAMESITE=lax
CORS_ORIGINS=http://localhost:5173,http://localhost:5174

# ── Media ──────────────────────────────────────────────────
MEDIA_ROOT=app/static/media
MEDIA_MAX_SIZE_MB=5
FRONTEND_DIST_DIR=../FE/dist
```

> `JWT_SECRET` **wajib unik per client**. Secret yang dipakai ulang lintas project berarti token dari satu client valid di client lain.

### 5.7 Langkah 6 — Sesuaikan Modul Aktif

Sebelum migrasi, tentukan modul opsional mana yang dipakai (§4.1) dan **hapus sisanya** mengikuti checklist §4.2. Menghapus modul **sebelum** migrasi pertama jauh lebih murah daripada sesudahnya — tidak perlu migrasi drop-table.

### 5.8 Langkah 7 — Migrasi Database

```bash
alembic upgrade head
alembic current          # verifikasi: menunjukkan head yang diharapkan
```

**Bila skema client berbeda signifikan** dan riwayat migrasi template tidak relevan:

```bash
rm -rf migrations/versions/*.py           # sisakan folder versions/
alembic revision --autogenerate -m "initial schema"
# REVIEW file hasil generate, lalu:
alembic upgrade head
```

> ⚠️ Memulai dari riwayat bersih **menghilangkan seluruh migrasi data** yang tertanam di revisi template (seed `page_sections`, permission awal, singleton default). Migrasi data tersebut **wajib ditulis ulang** bila menempuh jalur ini.

### 5.9 Langkah 8 — Seeding Data Awal

**8a. Identitas (wajib):**

```bash
python seed_initial_data.py
# → Roles: superadmin, admin, editor
# → Superadmin: {ADMIN_EMAIL}
```

**8b. Konten placeholder (opsional):**

`seed_company_content.py` mengisi data awal agar situs tidak kosong saat demo pertama ke client. Sesuaikan isinya dengan `{COMPANY_NAME}`:

```python
# seed_company_content.py — kerangka
BRANDING = {
    "company_name": "{COMPANY_NAME}",
    "company_short_name": "{COMPANY_SHORT}",
    "tagline": "…",
    "primary_color": "{PRIMARY_COLOR}",
    "accent_color": "{ACCENT_COLOR}",
    "meta_title_template": "{page} — {COMPANY_SHORT}",
    "meta_description_default": "…",
}

NAVIGATION = [
    {"location": "header", "label": "Beranda",  "target_type": "page",           "target_value": "home",       "sort_order": 1},
    {"location": "header", "label": "Tentang",  "target_type": "section_anchor", "target_value": "highlights", "sort_order": 2},
    {"location": "header", "label": "Kontak",   "target_type": "section_anchor", "target_value": "contact",    "sort_order": 3},
]

COMPANY_INFO = { "name": "{COMPANY_NAME}", "founded_year": 20XX, "description": "…" }
```

Jalankan:

```bash
python seed_company_content.py
```

> **Aturan:** skrip seed konten harus **idempoten** dan **mudah dibuang**. Setelah client mengisi konten aslinya lewat CMS, file ini boleh dihapus dari repo project tersebut.

### 5.10 Langkah 9 — Jalankan & Verifikasi Backend

```bash
uvicorn app.main:app --reload --port 8000
```

```bash
curl http://localhost:8000/health
# {"status":"healthy","environment":"development","version":"1.0.0"}
```

Buka `http://localhost:8000/docs` — pastikan **hanya** endpoint modul aktif yang muncul.

### 5.11 Langkah 10 — Setup & Kustomisasi Frontend

```bash
cd ../FE
npm install
cp .env.example .env.development     # VITE_API_BASE_URL=http://localhost:8000
# .env.production dibiarkan KOSONG bila FE disajikan FastAPI
npm run dev                          # http://localhost:5173
```

**Kustomisasi identitas — apa yang di kode, apa yang di CMS:**

| Item | Lokasi | Diubah oleh |
|---|---|---|
| Nama paket | `FE/package.json` → `"name": "{COMPANY_CODE}-web"` | Developer, sekali |
| Route Admin CMS | `FE/src/main.tsx` → `path="{ADMIN_ROUTE}/*"` | Developer, sekali |
| Token desain (spacing, radius, tipografi, netral) | `FE/src/styles/tokens.css` | Developer, saat provisioning |
| `<title>` & meta fallback di shell | `FE/index.html` | Developer, sekali |
| Favicon fallback | `FE/public/favicon.svg` | Developer, sekali |
| **Nama & tagline perusahaan** | `branding_settings` (DB) | **Client, lewat CMS** |
| **Logo (terang & gelap)** | `branding_settings` (DB) | **Client, lewat CMS** |
| **Warna brand** | `branding_settings` (DB) | **Client, lewat CMS** |
| **Favicon & OG image** | `branding_settings` (DB) | **Client, lewat CMS** |
| **Metadata SEO default** | `branding_settings` (DB) | **Client, lewat CMS** |
| **Menu navigasi** | `navigation_items` (DB) | **Client, lewat CMS** |
| **Seluruh isi konten** | Tabel modul masing-masing | **Client, lewat CMS** |

> Semakin banyak baris di kolom kanan bernilai "Client, lewat CMS", semakin sedikit permintaan perubahan yang kembali ke developer. Setiap kali sesuatu yang spesifik perusahaan ditulis ke dalam kode, template kehilangan sedikit kemampuan replikasinya (Prinsip 5).

### 5.12 Langkah 11 — Verifikasi End-to-End

```
[ ] GET /health                                    → 200
[ ] GET /api/v1/public/branding                    → warna & nama client benar
[ ] GET /api/v1/public/navigation                  → item menu sesuai seed
[ ] GET /api/v1/public/pages/home                  → sections[] tidak kosong
[ ] Login di /{ADMIN_ROUTE} dengan kredensial seed → berhasil, cookie ter-set
[ ] GET /api/v1/auth/me                            → permissions[] terisi
[ ] Ubah warna brand di CMS → reload situs         → warna berubah (tanpa rebuild)
[ ] Upload gambar dengan alt text                  → 201, file di app/static/media/YY/MM/DD/
[ ] Ubah konten seksi di CMS → reload situs        → perubahan terlihat (Prinsip 2)
[ ] Kosongkan sebuah koleksi                       → situs render kosong, BUKAN data lama
[ ] Upload file > MEDIA_MAX_SIZE_MB                → 413 dengan pesan ramah
[ ] Login salah 6× berturut-turut                  → 429
[ ] curl -I untuk slug yang tidak ada              → HTTP 404 (bukan 200)
[ ] Reorder seksi sebagai role non-superadmin      → 403, tombol tidak muncul di UI
[ ] npm run build                                  → tsc -b lolos tanpa error
```

### 5.13 Langkah 12 — Build & Deploy Produksi

```bash
# 1) Build FE
cd FE && npm run build          # tsc -b lalu vite build → FE/dist/

# 2) Konfigurasi BE produksi (BE/.env)
#    APP_ENV=production
#    DEBUG=false
#    COOKIE_SECURE=true
#    JWT_SECRET=<secret produksi, BERBEDA dari development>
#    FRONTEND_DIST_DIR=../FE/dist
#    CORS_ORIGINS=<origin FE; kosongkan bila same-origin>

# 3) Migrasi di server produksi
cd ../BE && alembic upgrade head && python seed_initial_data.py

# 4) Jalankan di belakang reverse proxy TLS
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Wajib diperiksa sebelum go-live:**

| Item | Kenapa |
|---|---|
| `JWT_SECRET` unik per client & berbeda dari dev | Secret bersama = token lintas-client valid |
| `COOKIE_SECURE=true` + seluruh trafik HTTPS | Cookie tidak boleh lewat HTTP polos |
| Password superadmin sudah diganti dari nilai seed | Nilai seed ada di dokumentasi |
| `DEBUG=false` | `echo=True` membocorkan SQL ke log |
| `{ADMIN_ROUTE}` diacak & masuk `Disallow` di robots.txt | Mengurangi scan otomatis |
| Uvicorn bind `127.0.0.1`, hanya proxy yang publik | — |
| Security header (HSTS/CSP/X-Frame-Options) aktif di proxy | Tidak di-set di level aplikasi |
| Backup terjadwal: **database DAN `MEDIA_ROOT`** | File upload tidak ada di database |
| SPA fallback benar | Reload di URL dalam harus tetap ke catch-all FastAPI |
| `seed_company_content.py` dihapus/di-disable | Mencegah menimpa konten asli client |

### 5.14 Ringkasan Perintah Provisioning

```bash
# ── PERSIAPAN ──────────────────────────────────────────────
mkdir {COMPANY_CODE}-company-profile && cd $_
# salin BE/, FE/, Arsitektur/ dari template (§5.3)
# buat .gitignore (§6) SEBELUM git init

# ── BACKEND ────────────────────────────────────────────────
cd BE
python -m venv venv && venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                      # isi 5 nilai wajib (§5.6)
# hapus modul opsional yang tidak dipakai (§4.2)
alembic upgrade head
python seed_initial_data.py
python seed_company_content.py            # opsional
uvicorn app.main:app --reload --port 8000

# ── FRONTEND ───────────────────────────────────────────────
cd ../FE
npm install
# sesuaikan package.json name, main.tsx admin route, styles/tokens.css
npm run dev                               # :5173
npm run build                             # produksi → FE/dist
```

---

## 6. Standar `.gitignore`

Kedua file berikut adalah bagian dari boilerplate — **buat sebelum commit pertama**.

### 6.1 `BE/.gitignore`

```gitignore
# ── Virtual environment ────────────────────────────────────
venv/
.venv/
env/
ENV/

# ── Python bytecode & cache ────────────────────────────────
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
dist/
*.egg-info/
.eggs/

# ── Secrets — KRITIS ───────────────────────────────────────
.env
.env.*
!.env.example

# ── Upload runtime (jangan versikan file yang diunggah user) ─
app/static/media/*
!app/static/media/.gitkeep

# ── Tooling & test ─────────────────────────────────────────
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
.tox/

# ── Editor / OS ────────────────────────────────────────────
.vscode/
.idea/
*.swp
.DS_Store
Thumbs.db

# ── Log & database lokal ───────────────────────────────────
*.log
*.sqlite3
*.db
```

> Sertakan `app/static/media/.gitkeep` agar folder tetap ada di clone baru.

### 6.2 `.gitignore` Root

```gitignore
# ── Dependensi & artefak build ─────────────────────────────
node_modules/
dist/
dist-ssr/
build/
venv/
.venv/
__pycache__/
*.py[cod]

# ── Secrets ────────────────────────────────────────────────
.env
.env.local
.env.*.local
*.pem
*.key

# ── Upload runtime ─────────────────────────────────────────
BE/app/static/media/*
!BE/app/static/media/.gitkeep

# ── Log ────────────────────────────────────────────────────
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# ── Editor / OS ────────────────────────────────────────────
.vscode/*
!.vscode/extensions.json
.idea/
.DS_Store
Thumbs.db
*.swp
*.suo
*.sln
```

### 6.3 `FE/.gitignore`

```gitignore
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

node_modules
dist
dist-ssr
*.local

.env.local
.env.*.local

.vscode/*
!.vscode/extensions.json
.idea
.DS_Store
*.sw?
```

### 6.4 Apa yang Di-commit dan Apa yang Tidak

| Wajib di-commit | Tidak boleh di-commit |
|---|---|
| `BE/.env.example` | `BE/.env` |
| `FE/.env.example`, `.env.development`, `.env.production` | `.env.local`, `.env.*.local` |
| `BE/requirements.txt` (versi terkunci) | `BE/venv/` |
| `FE/package.json`, `FE/package-lock.json` | `FE/node_modules/`, `FE/dist/` |
| `BE/migrations/versions/*.py` | `BE/app/static/media/*` (file upload) |
| `BE/seed_initial_data.py` | `__pycache__/`, `*.pyc` |
| `Arsitektur/*.md` | Log, cache, file editor/OS |
| Seluruh `app/` dan `src/` | |

---

## 7. Best Practice Guidelines

### 7.1 Penyelarasan API BE ↔ Integrasi FE

Endpoint backend yang aktif tetapi tidak pernah dipanggil frontend adalah **utang teknis yang aktif merugikan**, bukan sekadar kode menganggur:

| Dampak | Penjelasan |
|---|---|
| **Melanggar "setiap Save harus berdampak"** | CMS menampilkan form yang Save-nya tidak terlihat di situs — kepercayaan client rusak |
| **Permukaan serangan tanpa pemilik** | Endpoint tanpa konsumen jarang diuji dan jarang di-review |
| **Menyesatkan developer berikutnya** | Swagger menampilkan kontrak yang tidak mencerminkan sistem yang berjalan |
| **Beban maintenance** | Setiap refactor harus mempertimbangkan kode yang tidak menghasilkan nilai |

**Aturan yang ditegakkan:**

1. **Setiap endpoint publik harus punya tepat satu konsumen FE.** Bila tidak ada: sambungkan, atau hapus.
2. **Setiap field CMS harus punya jalur render di situs publik.** Field yang belum tersambung disembunyikan dari CMS sampai jalurnya ada.
3. **Audit keselarasan berkala** — minimal setiap akhir milestone:

   | Endpoint | Terdaftar di BE | Dipanggil FE | Status | Tindakan |
   |---|:---:|:---:|---|---|
   | `/public/<x>` | ✅ | ✅ | selaras | — |
   | `/public/<y>` | ✅ | ❌ | **utang** | Sambungkan atau hapus |
   | `/public/<z>` | ❌ | ✅ | **rusak** | Implementasikan segera |

4. **Modul yang tidak dipakai dihapus menyeluruh** (checklist §4.2). Setengah-hapus lebih buruk daripada tidak dihapus, karena menyisakan kode yang tampak hidup.
5. **Fallback statis tidak boleh menyandera penghapusan.** Untuk seksi yang sudah CMS-managed, keadaan kosong dirender **kosong** (atau skeleton saat loading) — bukan konten hardcoded lama yang menyamar jadi konten hidup. Bila FE menyemai state dari konstanta lalu menimpanya dengan data API, client tidak akan pernah bisa menghapus konten.

### 7.2 Sinkronisasi Lintas-Lapis yang Wajib Dijaga

Empat pasangan berikut **wajib berubah bersamaan**:

| Pasangan | Konsekuensi bila tidak sinkron |
|---|---|
| `BE/app/core/content_limits.py` ↔ `FE/src/constants/contentLimits.ts` | Client ditolak 422 setelah mengisi form panjang |
| `PERMISSION_CATALOG` ↔ migrasi permission ↔ `ROLE_PERMISSIONS` di seed | Role hasil seed berbeda dari hasil migrasi; permission hantu |
| `section_key` di `page_sections` ↔ `SECTION_REGISTRY` di FE | Seksi hilang dari halaman tanpa pesan error |
| Allowlist `sanitize.py` ↔ ekstensi rich text editor di FE | Formatting yang admin terapkan hilang senyap setelah Save |

### 7.3 Aturan Dokumentasi per Project Client

Setiap project hasil provisioning **wajib** membawa:

| Berkas | Isi |
|---|---|
| `Arsitektur/ARCHITECTURE-SPEC.md` | Template ini, apa adanya — jangan diedit per project |
| `Arsitektur/PROJECT-DIRECTORY-STRUCTURE.md` | Template ini, apa adanya |
| `README.md` (root) | **Spesifik project:** nilai placeholder yang dipakai, modul aktif, catatan deployment client ini |
| `BE/README.md` | Langkah setup & deploy untuk environment client ini |

> Pemisahan ini disengaja: dokumen di `Arsitektur/` adalah **standar bersama** yang identik di semua project dan dapat diperbarui terpusat. `README.md` adalah **catatan spesifik project** yang berbeda-beda. Mencampur keduanya membuat template tidak bisa lagi diperbarui tanpa merusak catatan project.

### 7.4 Definition of Done per Modul

```
[ ] Model + migrasi (upgrade DAN downgrade teruji)
[ ] 5 file modul lengkap sesuai kontrak §2.5
[ ] Endpoint publik + admin mengikuti pola baku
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

### 7.5 Referensi Silang Cepat

| Pertanyaan | Lokasi jawaban |
|---|---|
| Bagaimana BE & FE saling berbicara? | [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §5 |
| Bagaimana model data CMS dinamis dirancang? | [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §4 |
| Bagaimana menambah modul konten baru? | [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §9 |
| Bagaimana menghapus modul yang tidak dipakai? | Dokumen ini §4.2 |
| Bagaimana provisioning project client baru? | Dokumen ini §5 |
| Bagaimana mengganti tema tanpa merusak API? | Dokumen ini §3.6 |
| Konvensi penamaan model/schema/endpoint | Dokumen ini §2.7 |
| Checklist keamanan sebelum go-live | [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md) §5.7 + dokumen ini §5.13 |
| Seluruh endpoint beserta schema (runtime) | `http://localhost:8000/docs` |

---

*Untuk arsitektur sistem, model data CMS dinamis, protokol komunikasi BE↔FE, dan diagram alur data, lihat [`ARCHITECTURE-SPEC.md`](ARCHITECTURE-SPEC.md).*
