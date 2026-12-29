# Product Requirements Document (PRD): Creadra — Interactive AI Scope & Proposal Builder

**Nama Produk:** Creadra (White-Label Agency Asset)

**Target Arsitektur:** Next.js 16 Modular Monolith

**Versi Dokumen:** 1.1 (MVP Production-Ready — Self-Hosted Stack)

**Bahasa Default UI:** Multi-language ready (Default: Indonesia & English toggle)

**Default Seed Workspace:** Creadib (`creadra.creadib.com` / `creadra.app`)

## 1. Ringkasan Eksekutif & Tujuan Produk

**Creadra** adalah aplikasi web interaktif yang menggantikan form *"Contact Us"* konvensional di website agency dengan mesin akuisisi prospek berbasis AI. Prospek mengisi kebutuhan proyek melalui alur terpandu (*guided discovery*), sistem menghasilkan pemetaan fitur, arsitektur awal, estimasi biaya & timeline secara transparan, lalu menyajikannya dalam **Interactive Proposal** yang bisa dikomentari, disesuaikan ruang lingkupnya, diekspor ke PDF, dan disetujui secara digital.

### Tujuan Strategis

1. **Aset Akuisisi Agency:** Mempercepat proses *pre-sales* dari hari menjadi menit, sekaligus menyaring prospek berkualitas lewat *automated lead scoring*.

2. **Portfolio High-Trust:** Membuktikan kapabilitas *AI engineering*, *structured LLM output*, arsitektur sistem bersih, dan UX B2B secara langsung sebelum rapat pertama dimulai.

3. **Fondasi Modul Reusable:** Menghasilkan 5 modul bisnis terisolasi (`agency-config`, `discovery-intake`, `ai-scope-engine`, `proposal-studio`, `crm-pipeline`) yang mudah dicabut-pasang ke proyek klien maupun dihubungkan ke **Client Portal (Fase 2)**.

### Target Pengguna (Personas)

* **Prospect / Calon Klien (Public User):** Founder, manajer produk, atau pemilik bisnis yang ingin mengetahui gambaran fitur, estimasi biaya, dan durasi pengerjaan aplikasi tanpa menunggu jadwal meeting berhari-hari.

* **Agency Admin / Owner (Authenticated):** Pemilik agency yang mengatur *white-label branding*, katalog layanan, *rate card*, meninjau draf AI, merevisi harga, dan mengirim proposal final.

* **Agency Sales / Account Manager (Authenticated):** Tim yang memantau pipeline prospek, membalas komentar negosiasi di proposal, dan memantau skor kualifikasi prospek.

## 2. Tech Stack & Standar Teknis

Stack ditetapkan secara eksplisit agar konsisten, *self-hosted friendly*, dan mudah di-maintain:

| Layer | Teknologi | Catatan Implementasi | 
| ----- | ----- | ----- | 
| **Framework** | Next.js 16 (App Router) + TypeScript (`strict: true`) | Server Components sebagai default; Server Actions / Route Handlers untuk mutasi & API publik; aktifkan `output: "standalone"` untuk build Docker yang ramping | 
| **UI & Styling** | Tailwind CSS + shadcn/ui + Lucide Icons + Recharts | Komponen UI responsif, mendukung tema warna primer dinamis dari `agency-config` | 
| **Database & ORM** | PostgreSQL (Local / Self-Hosted Server) + Prisma ORM | Koneksi via `DATABASE_URL` ke server PostgreSQL lokal (development) & self-hosted PostgreSQL (production). Gunakan integer/minor unit atau `Decimal` untuk seluruh kalkulasi uang (anti floating-point error) | 
| **Authentication** | Better Auth (PostgreSQL / Prisma Adapter) | Untuk akses `/dashboard/*` dengan RBAC (`OWNER`, `ADMIN`, `SALES`). Prospek menggunakan *signed/unguessable token* tanpa wajib login | 
| **AI Orchestration** | Vercel AI SDK (`ai`) + OpenAI-Compatible Provider | Model & endpoint **wajib configurable via ENV** (`AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL`) agar kompatibel dengan DeepSeek, OpenAI, OpenRouter, dll. Validasi output ketat memakai **Zod** | 
| **PDF Generator** | `@react-pdf/renderer` | Render PDF di sisi server tanpa dependensi headless Chromium agar ringan di container Docker maupun serverless | 
| **File Storage** | Pluggable Storage Adapter (Local Volume / S3-Compatible) | Mendukung local persistent volume (default self-hosted) atau S3-compatible (MinIO / Cloudflare R2 / AWS S3) via ENV untuk logo & aset agency | 
| **Email & Webhook** | Resend / SMTP (via interface adapter) + Outgoing Webhook | Notifikasi proposal siap, komentar baru, dan approval | 
| **Rate Limiting** | PostgreSQL-backed / Redis (opsional) rate limiter adapter | Wajib pada semua endpoint publik AI untuk mencegah penyalahgunaan kuota token | 
| **Deployment** | **Self-Hosted via Dockerfile (Coolify / Dokploy — Utama)** & Vercel (Opsional) | Multi-stage `Dockerfile` produksi dengan healthcheck endpoint (`/api/health`) agar siap deploy langsung di Coolify atau Dokploy | 

## 3. Arsitektur: Next.js Modular Monolith

Aplikasi **wajib** dibangun sebagai **Modular Monolith** dengan pemisahan batas domain (*bounded contexts*) yang ketat agar setiap modul dapat diekstrak atau dipakai ulang di proyek lain.

### Struktur Direktori Wajib

```
src/
├── app/                          # Next.js 16 App Router (Thin routing & composition layer ONLY)
│   ├── (public)/                 # Landing intake (/), resumable session (/scope/[sessionToken]), proposal (/p/[proposalToken])
│   ├── (dashboard)/              # Admin workspace (/dashboard/leads, /proposals, /catalog, /settings)
│   └── api/                      # Route handlers (Better Auth [...all], AI streaming, PDF download, webhooks, /api/health)
├── core/                         # Shared infrastructure & cross-cutting concerns (NO business logic)
│   ├── db/                       # Prisma client singleton & transaction helper (PostgreSQL)
│   ├── auth/                     # Better Auth instance, session resolver & RBAC guard
│   ├── ai/                       # OpenAI-compatible AI client factory, retry & token usage tracker
│   ├── event-bus/                # Typed in-process domain event bus (sync/async listener registry)
│   ├── storage/                  # File upload/URL adapter (Local Volume / S3-Compatible)
│   ├── notifications/            # Email (Resend/SMTP) & outgoing webhook dispatcher
│   ├── rate-limit/               # Public endpoint abuse guard
│   └── errors/                   # Typed AppError hierarchy
└── modules/                      # Isolated Business Domains
    ├── agency-config/
    ├── discovery-intake/
    ├── ai-scope-engine/
    ├── proposal-studio/
    └── crm-pipeline/
```

### Struktur Internal Setiap Modul (`src/modules/<module-name>/`)

```
<module-name>/
├── domain/                       # Entities, value objects, Zod schemas, pure business rules (e.g., pricing math)
├── application/                  # Use-cases / service orchestration
├── infrastructure/               # Prisma repositories & external adapters milik modul ini
├── presentation/                 # UI components & Server Actions khusus modul ini
└── index.ts                      # PUBLIC API: satu-satunya file yang boleh di-import modul lain atau src/app
```

### Aturan Batas Modul (Strict Boundary Rules)

1. **No Deep Cross-Module Imports:** Modul A dilarang keras meng-import langsung dari `modules/B/domain`, `modules/B/application`, atau `modules/B/infrastructure`. Komunikasi sinkron hanya melalui `modules/B/index.ts`.

2. **Event-Driven Decoupling:** Reaksi lintas domain (misal: saat intake selesai $\rightarrow$ buat lead di CRM & picu AI engine; saat proposal disetujui $\rightarrow$ update status CRM & kirim webhook) menggunakan `core/event-bus` dengan payload bertipe ketat.

3. **Database Ownership:** Setiap modul hanya melakukan query ke tabel miliknya sendiri. Relasi antar-modul disimpan sebagai *foreign reference ID* tanpa melakukan *join* lintas-repository secara langsung; agregasi data dilakukan di *application/composition layer*.

4. **Thin App Router:** File di `src/app/**` hanya bertugas validasi sesi, memanggil use-case/komponen dari `modules/*/index.ts`, dan me-render layout. Tidak ada query Prisma langsung di `src/app/**`.

## 4. Spesifikasi Fungsional Per Modul

### Modul 1: `agency-config` (White-Label, Katalog Layanan & Rate Card)

Bertanggung jawab atas konfigurasi identitas agency dan parameter kalkulasi harga agar sistem 100% *white-label* dan estimasi AI selalu berpijak pada harga asli agency.

* **Workspace & Branding Settings:**

  * Nama agency, tagline, logo (upload via `core/storage`), warna aksen primer, alamat email kontak, tautan booking kalender (misal Cal.com/Calendly), mata uang default (`IDR` / `USD`), persentase pajak (misal PPN 11% opsional), serta template *Terms & Conditions* default.

* **Role Rate Cards:**

  * Daftar peran standar beserta tarif per *man-day* (contoh: UI/UX Designer, Frontend/Next.js Engineer, Backend/AI Engineer, QA/PM).

* **Service & Feature Catalog (Grounding Data untuk AI):**

  * Daftar modul/fitur referensi yang biasa dikerjakan agency (contoh: Auth & RBAC, Multi-tenancy, Payment Gateway, AI RAG Pipeline, Admin Dashboard, WhatsApp Notification, PDF Reporting) lengkap dengan baseline *man-days*, tingkat kompleksitas (`LOW`, `MEDIUM`, `HIGH`), dan deskripsi singkat.

* **Pricing Policy:**

  * Persentase *risk buffer* default (misal 15%), rentang estimasi harga (misal `-10%` s/d `+20%`), dan template termin pembayaran default (misal: 40% DP, 40% UAT, 20% Go-Live).

### Modul 2: `discovery-intake` (Guided Interactive Scoping Flow)

Antarmuka publik yang mengubah pengunjung website menjadi data kebutuhan terstruktur tanpa terasa seperti formulir kaku.

* **Multi-Step Guided Wizard (Public, Tanpa Login):**

  1. **Step 1 — Kategori & Industri:** Pilihan kartu visual tipe proyek (*SaaS Web App*, *AI Agent / Automation*, *Internal ERP / Dashboard*, *Client Portal*, *E-Commerce / Marketplace*, *Custom*) + input industri bisnis.

  2. **Step 2 — Masalah & Tujuan Bisnis:** Deskripsi bebas kebutuhan aplikasi (minimal 30 karakter), target pengguna utama, dan sistem/tools yang sudah dipakai saat ini.

  3. **Step 3 — Adaptive AI Follow-Up Questions:** Setelah Step 2, sistem memanggil `ai-scope-engine` untuk menghasilkan **3–5 pertanyaan klarifikasi dinamis** yang kontekstual (masing-masing punya pilihan cepat/chip + opsi jawaban bebas). Prospek dapat melewati maksimal 2 pertanyaan jika belum yakin.

  4. **Step 4 — Batasan Proyek:** Rentang budget indikatif (pilihan tier sesuai mata uang agency), target waktu rilis, serta *priority trade-off* (Cepat Rilis vs. Hemat Biaya vs. Fitur Lengkap).

  5. **Step 5 — Identitas Prospek:** Nama lengkap, email bisnis, nama perusahaan, dan nomor WhatsApp (opsional/konfigurabel).

* **Resumable Draft:** Progres otomatis tersimpan ke `localStorage` dan dibuatkan `sessionToken` saat masuk Step 3 sehingga prospek bisa melanjutkan jika halaman tertutup.

* **Anti-Abuse Guard:** Rate limit per IP/session pada endpoint pemanggilan pertanyaan adaptif dan generasi scope.

### Modul 3: `ai-scope-engine` (Structured Scope & Deterministic Pricing Engine)

Otak pemrosesan kebutuhan menjadi arsitektur fitur dan perhitungan investasi yang akurat secara matematis.

* **Grounded Structured Generation:**

  * Input prompt menyertakan: jawaban lengkap `discovery-intake` + daftar `Service & Feature Catalog` + `Role Rate Cards` dari `agency-config`.

  * Output AI **wajib** divalidasi skema **Zod** yang mencakup:

    * `executiveSummary`: Ringkasan masalah, solusi yang diusulkan, dan dampak bisnis.

    * `recommendedArchitecture`: Rekomendasi modul inti, integrasi pihak ketiga, dan asumsi teknis.

    * `featureModules[]`: Daftar modul & fitur, masing-masing memiliki:

      * `id`, `name`, `description`

      * `phase`: `MVP` (Phase 1) atau `ENHANCEMENT` (Phase 2)

      * `priority`: `MUST_HAVE` | `SHOULD_HAVE` | `NICE_TO_HAVE`

      * `isOptional`: boolean (dapat di-toggle prospek di proposal interaktif)

      * `estimatedManDaysByRole`: breakdown hari kerja per peran (terikat batas min-max wajar)

    * `timelinePhases[]`: Tahapan pengerjaan (Discovery, Design, Core Build, QA & Launch) beserta durasi minggu dan *deliverables*.

    * `assumptionsAndRisks[]`: Daftar asumsi eksplisit dan hal di luar cakupan (*out-of-scope*).

* **Aturan Kritis — Deterministic Pricing Calculator (Non-LLM Math):**

  * **LLM dilarang menghitung total harga akhir.** LLM hanya mengestimasi komponen fitur dan `manDays` per peran.

  * Pure function di `ai-scope-engine/domain/pricing-calculator.ts` menghitung:

    * Biaya per fitur = $\sum (\text{manDays}_{role} \times \text{rateCard}_{role})$

    * Subtotal aktif (hanya fitur yang terpilih/enabled)

    * Buffer risiko & rentang estimasi (`minEstimate`, `recommendedEstimate`, `maxEstimate`)

    * Pajak (jika aktif di `agency-config`)

    * Breakdown termin pembayaran sesuai persentase termin

    * Total estimasi durasi minggu (dengan memperhitungkan paralelisme peran)

* **Reliability & Fallback:**

  * Otomatis retry hingga 2x jika JSON schema validation gagal.

  * Menyimpan log penggunaan token (`promptTokens`, `completionTokens`, `modelName`, `latencyMs`) untuk pemantauan biaya AI agency.

### Modul 4: `proposal-studio` (Interactive Proposal, Revisi, Approval & PDF)

Halaman proposal interaktif kelas eksekutif yang dapat diakses prospek melalui tautan unik (`/p/[publicToken]`) dan dikelola penuh oleh tim agency di dashboard.

* **Tampilan Publik Prospek (`/p/[publicToken]`):**

  * Header *white-label* (logo, warna aksen, nama klien, kode proposal `CRD-YYYY-NNN`, tanggal berlaku, badge status).

  * **Interactive Scope Simulator:** Jika fitur `allowProspectToggle` diaktifkan agency, prospek dapat mencentang/menghapus fitur berstatus `isOptional` dan melihat **total estimasi harga, termin pembayaran, serta estimasi minggu berubah secara real-time**. Perubahan ini bisa disimpan sebagai *"Permintaan Penyesuaian Scope"*.

  * **Visualisasi Timeline & Investasi:** Diagram batang/milestone tahapan proyek serta rincian biaya per modul.

  * **Section-Level Comments:** Prospek dapat memberi komentar pada bagian tertentu (Ringkasan, Daftar Fitur, Timeline, atau Biaya) untuk diskusi terstruktur.

  * **Digital Approval (E-Sign Lite):** Tombol *"Setujui Proposal"* membuka modal konfirmasi (Nama Penanda Tangan, Jabatan, Nama Perusahaan, centang persetujuan T&C). Saat disetujui:

    * Proposal terkunci (*immutable*).

    * Sistem menyimpan **Approval Snapshot** (JSON lengkap proposal saat disetujui, timestamp UTC, IP address, user-agent, dan SHA-256 checksum).

    * Status berubah ke `APPROVED` dan memancarkan event `proposal.approved`.

  * **One-Click PDF Export:** Mengunduh versi PDF rapi (siap dicetak/diteruskan ke bagian finance/direksi klien) yang selalu sinkron dengan versi proposal aktif.

  * **Direct CTA:** Tombol *"Jadwalkan Discovery Call"* mengarah ke link kalender di `agency-config`.

* **Proposal Editor (Dashboard Agency):**

  * Mengedit seluruh teks hasil AI (*executive summary*, fitur, asumsi, T&C).

  * Menambah/menghapus item fitur, mengubah *man-days*, memberi diskon nominal/persen, atau mengunci harga final (*Fixed Price Mode* vs *Estimate Range Mode*).

  * **Versioning:** Setiap revisi signifikan dapat disimpan sebagai versi baru (`v1`, `v2`, `v3`) dengan histori perubahan yang bisa dilihat ulang.

  * **State Machine Status:** `DRAFT` $\rightarrow$ `INTERNAL_REVIEW` $\rightarrow$ `SENT` $\leftrightarrow$ `REVISION_REQUESTED` $\rightarrow$ `APPROVED` | `REJECTED` | `EXPIRED`.

  * **View Analytics:** Mencatat jumlah buka tautan, waktu terakhir dilihat, dan status komentar belum dibalas.

### Modul 5: `crm-pipeline` (Lead Pipeline, Scoring & Ecosystem Handoff)

Pusat kendali prospek agency untuk memastikan setiap pengisi **Creadra** tertangani cepat dan siap disalurkan ke sistem *Client Portal* saat deal.

* **Pipeline Views:** Tampilan **Kanban Board** (drag-and-drop antar stage) dan **Table View** (pencarian, filter stage, filter skor, sort tanggal).

* **Pipeline Stages:** `NEW_LEAD` $\rightarrow$ `SCOPED` $\rightarrow$ `PROPOSAL_SENT` $\rightarrow$ `NEGOTIATING` $\rightarrow$ `WON` | `LOST`.

* **Automated Lead Qualification Score (0–100):**

  * Dihitung secara deterministik oleh sistem berdasarkan bobot:

    * Kecocokan budget prospek terhadap estimasi minimum proyek (0–35 poin)

    * Kelengkapan konteks bisnis & jawaban follow-up (0–25 poin)

    * Realisme timeline (0–15 poin)

    * Sinyal keterlibatan: membuka proposal >2x, men-download PDF, atau meninggalkan komentar (0–25 poin)

  * Badge klasifikasi: `HOT` ($\ge 75$), `WARM` (45–74), `COLD` ($< 45$).

* **Lead Activity Timeline:** Log kronologis otomatis dari domain events (intake selesai, proposal v1 dibuat, proposal dibuka klien, komentar baru, revisi dikirim, proposal disetujui).

* **Outgoing Webhook Handoff (`proposal.approved` & `lead.created`):**

  * Endpoint webhook dapat dikonfigurasi di `agency-config` (dengan header HMAC signature `X-Creadra-Signature`) untuk integrasi instan ke Slack, WhatsApp bot, n8n, atau **Client Portal (Fase 2)** agar proyek otomatis terbuat saat proposal disetujui.

## 5. Model Data Tingkat Tinggi (Per-Module Ownership)

Setiap modul mengelola entitas berikut di skema Prisma (gunakan prefix atau konvensi penamaan tabel yang jelas per modul; tabel autentikasi `User`, `Session`, `Account`, `Verification` dikelola oleh **Better Auth** di `core/auth`):

| Modul | Entitas / Tabel Utama | Field Kunci | 
| ----- | ----- | ----- | 
| `core/auth` (Better Auth) | `User`, `Session`, `Account`, `Verification` | `id`, `name`, `email`, `role` (`OWNER`/`ADMIN`/`SALES`), `sessionToken`, `expiresAt` |
| `agency-config` | `AgencyWorkspace`, `RoleRateCard`, `CatalogFeature` | `id`, `name`, `logoUrl`, `primaryColor`, `currency`, `taxRateBps`, `bufferPct`, `bookingUrl`, `webhookUrl`, `webhookSecret`, `defaultTerms`, `roleName`, `dailyRateMinor`, `baseManDays` | 
| `discovery-intake` | `IntakeSession`, `IntakeFollowUpQuestion` | `id`, `sessionToken`, `projectType`, `industry`, `problemStatement`, `answersJson`, `budgetTier`, `targetLaunch`, `priorityMode`, `prospectName`, `prospectEmail`, `companyName`, `whatsapp`, `status` | 
| `ai-scope-engine` | `ScopeGenerationJob`, `AiUsageLog` | `id`, `intakeSessionId`, `status` (`PENDING`/`PROCESSING`/`COMPLETED`/`FAILED`), `structuredOutputJson`, `pricingSummaryJson`, `errorMessage`, `modelName`, `promptTokens`, `completionTokens`, `latencyMs` | 
| `proposal-studio` | `Proposal`, `ProposalVersion`, `ProposalComment`, `ProposalApproval`, `ProposalViewEvent` | `id`, `leadId`, `publicToken`, `code` (e.g., `CRD-2026-001`), `status`, `pricingMode` (`RANGE`/`FIXED`), `allowProspectToggle`, `activeVersionId`, `expiresAt`, `snapshotJson`, `discountMinor`, `signerName`, `signerRole`, `snapshotHash`, `approvedAt` | 
| `crm-pipeline` | `Lead`, `LeadActivity`, `WebhookDeliveryLog` | `id`, `intakeSessionId`, `prospectName`, `prospectEmail`, `companyName`, `stage`, `qualificationScore`, `temperature` (`HOT`/`WARM`/`COLD`), `estimatedValueMinor`, `assignedUserId`, `eventType`, `payloadJson` | 

## 6. Alur Pengguna Utama (End-to-End Flows)

### Flow A: Cold Prospect ke Interactive Proposal (< 3 Menit)

1. Prospek membuka halaman utama Creadra (`/`) dan menyelesaikan Step 1 & Step 2.

2. Sistem memanggil `ai-scope-engine` untuk mengembalikan 3–5 pertanyaan klarifikasi dinamis (Step 3) dalam < 5 detik dengan loading state informatif.

3. Prospek melengkapi Step 4 (budget/timeline) dan Step 5 (kontak), lalu klik **"Buat Estimasi & Proposal"**.

4. Sistem memancarkan event `intake.completed`:

   * `crm-pipeline` membuat `Lead` baru (`stage: NEW_LEAD`).

   * `ai-scope-engine` menjalankan generasi struktur scope + kalkulasi harga deterministik.

   * `proposal-studio` membuat `Proposal` versi 1 (`status: SENT` jika mode *Auto-Publish* aktif, atau `DRAFT` jika mode *Manual Review* aktif di `agency-config`).

5. Prospek diarahkan ke `/p/[publicToken]` (atau halaman terima kasih jika mode *Manual Review* aktif) dan menerima email berisi tautan proposal.

### Flow B: Review, Revisi & Negosiasi Proposal

1. Agency menerima notifikasi *Hot/Warm Lead* di `/dashboard/leads`.

2. Agency membuka Proposal Editor, menyesuaikan *man-days* atau memberi diskon, lalu klik **"Publish v2"** (otomatis memperbarui tautan publik & mengirim notifikasi email ke prospek).

3. Prospek men-toggle fitur opsional atau meninggalkan komentar di bagian *Feature List*.

4. Agency membalas komentar dari dashboard; aktivitas tercatat di `LeadActivity`.

### Flow C: Digital Approval & Ecosystem Handoff

1. Prospek klik **"Setujui Proposal"**, mengisi identitas penanda tangan, dan menyetujui T&C.

2. `proposal-studio` membuat `ProposalApproval` beserta SHA-256 hash snapshot, mengunci proposal, dan memancarkan `proposal.approved`.

3. `crm-pipeline` memindahkan `Lead` ke stage `WON`, mengirim email konfirmasi + lampiran/link PDF final ke kedua pihak, serta menembakkan outgoing webhook (`X-Creadra-Signature`) ke sistem hilir.

## 7. Kebutuhan Non-Fungsional, Keamanan & Deployment

* **Performa:** Halaman publik (`/`, `/p/[token]`) harus memiliki *First Contentful Paint* cepat; proses generasi AI yang memakan waktu 8–20 detik wajib menampilkan progress bertahap (*"Menganalisis kebutuhan bisnis..."* $\rightarrow$ *"Memetakan modul fitur..."* $\rightarrow$ *"Menghitung estimasi biaya & timeline..."*) via polling status job atau streaming agar UX terasa responsif.

* **Keamanan Token & Data:**

  * `publicToken` dan `sessionToken` wajib menggunakan minimal 21 karakter acak kriptografis (`crypto.randomBytes` / `nanoid`) agar tidak dapat ditebak.

  * Seluruh input teks prospek & komentar harus disanitasi (anti XSS) dan divalidasi dengan Zod di server.

  * Endpoint `/dashboard/*` dan seluruh Server Actions internal wajib memverifikasi sesi **Better Auth** dan role RBAC (`OWNER`, `ADMIN`, `SALES`).

* **Proteksi Kuota AI:**

  * Batasi maksimum 5 permintaan *adaptive questions* dan 2 permintaan *full scope generation* per IP per jam (configurable via ENV).

  * Gunakan *honeypot field* tersembunyi pada form publik untuk menahan bot sederhana.

* **Presisi Finansial:** Semua nilai nominal uang disimpan dalam satuan terkecil (misal Rupiah penuh sebagai `BigInt`/`Int` atau sen USD) dan diformat konsisten di UI memakai `Intl.NumberFormat`.

* **Self-Hosted Docker & CI/CD Readiness (Coolify / Dokploy):**

  * Sertakan multi-stage `Dockerfile` (builder + runner berbasis `node:22-alpine` dengan `output: "standalone"`), `.dockerignore`, dan `.env.example` lengkap.

  * Sediakan endpoint `GET /api/health` yang memverifikasi konektivitas PostgreSQL untuk healthcheck Coolify/Dokploy.

  * Migrasi database Prisma (`prisma migrate deploy`) dapat dijalankan otomatis saat *container startup* atau via *pre-deploy command* di Coolify/Dokploy.

## 8. Acceptance Criteria (Definition of Done — MVP)

Aplikasi dinyatakan selesai dan siap produksi jika seluruh kriteria berikut lolos pengujian otomatis & manual:

1. **Modular Boundary Integrity:** Tidak ada impor langsung lintas internal modul (`src/modules/A/*` ke `src/modules/B/domain|application|infrastructure`). Semua komunikasi antar-modul berjalan via `index.ts` atau `core/event-bus`.

2. **Auth & Agency Configuration:** Admin dapat login via **Better Auth**, mengubah nama/logo/warna agency, mengedit *Role Rate Card* dan *Catalog Feature*, dan perubahan langsung tercermin pada proposal yang baru dibuat.

3. **Guided Discovery & Adaptive AI:** Prospek dapat menyelesaikan 5 langkah intake tanpa login, menerima 3–5 pertanyaan klarifikasi kontekstual dari AI, dan data tersimpan aman jika halaman di-refresh di tengah jalan.

4. **Deterministic Pricing Accuracy:** Seluruh angka biaya per fitur, subtotal, buffer, pajak, diskon, dan termin pembayaran dihitung oleh unit-tested pure function (bukan oleh LLM) dan 100% cocok antara Web Proposal dan PDF Export.

5. **Interactive Proposal & Approval:** Prospek dapat membuka `/p/[token]`, men-toggle fitur opsional dengan recalculation real-time, menulis komentar, mengunduh PDF tanpa error layout, dan menyetujui proposal hingga menghasilkan `ProposalApproval` immutable dengan SHA-256 hash.

6. **CRM Pipeline & Lead Scoring:** Setiap intake otomatis muncul di Kanban/Table CRM dengan skor 0–100 yang ter-update saat prospek membuka proposal/berkomentar, dan berpindah otomatis ke `WON` saat proposal disetujui.

7. **Webhook & Fallback Resilience:** Jika endpoint LLM mengembalikan format tidak valid atau timeout, sistem melakukan retry dan menampilkan pesan error yang ramah tanpa kehilangan data input prospek. Event `proposal.approved` berhasil mengirim payload bertanda tangan HMAC (`X-Creadra-Signature`) ke URL webhook uji.

8. **Self-Hosted Docker & Seed Data Siap Demo:** `Dockerfile` dapat di-build dan dijalankan lokal maupun di Coolify/Dokploy dengan koneksi ke PostgreSQL lokal/self-hosted serta lolos `/api/health`. Tersedia skrip seed (`prisma/seed.ts`) yang mengisi 1 akun admin default, 1 workspace default **Creadib** lengkap dengan rate card, 12 fitur katalog standar, dan 3 sample lead/proposal agar aplikasi langsung siap didemokan sebagai portfolio segera setelah deploy.

## 9. Batasan Ruang Lingkup MVP (Out of Scope v1)

Untuk menjaga kecepatan rilis dan mencegah *over-engineering*, fitur berikut **sengaja tidak masuk v1**:

* Pemrosesan pembayaran DP langsung (Midtrans/Xendit/Stripe Checkout) — akan ditangani modul `invoicing` di Fase 2 (**Client Portal**).

* Manajemen task harian proyek setelah deal — akan ditangani Fase 2 (**Client Portal**).

* Multi-agency SaaS billing / self-serve tenant registration (struktur `AgencyWorkspace` sudah disiapkan agar mudah di-upgrade ke multi-tenant di v2, namun MVP fokus 1 agency workspace aktif terlebih dahulu).

* Konversi kurs mata uang otomatis *real-time* (cukup 1 mata uang aktif per workspace/proposal).