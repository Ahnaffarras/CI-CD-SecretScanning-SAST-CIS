# Panduan Security CI/CD dengan GitHub Actions

**Gitleaks (Secrets Scanning) → Semgrep (SAST) → Trivy (Container Image Scanning)**

Template ini bersifat **universal** — tidak bergantung pada bahasa atau framework tertentu (Node.js, Python, Go, Java, PHP, Rust, dll), karena ketiga tool yang dipakai bekerja di level repository/image, bukan level bahasa.

---

## Daftar Isi

1. [Gambaran Umum](#1-gambaran-umum)
2. [Struktur File](#2-struktur-file)
3. [Cara Instalasi ke Project](#3-cara-instalasi-ke-project)
4. [Konfigurasi Secrets di GitHub](#4-konfigurasi-secrets-di-github)
5. [Detail Tiap Job](#5-detail-tiap-job)
6. [Melihat Hasil Scan](#6-melihat-hasil-scan)
7. [Branch Protection — Wajibkan Scan Lolos Sebelum Merge](#7-branch-protection--wajibkan-scan-lolos-sebelum-merge)
8. [Kustomisasi per Jenis Project](#8-kustomisasi-per-jenis-project)
9. [Troubleshooting](#9-troubleshooting)
10. [Catatan Penting: Migrasi Node 20 → Node 24](#10-catatan-penting-migrasi-node-20--node-24)
11. [Referensi](#11-referensi)

---

## 1. Gambaran Umum

Pipeline ini berjalan otomatis setiap kali ada **push**, **pull request** ke branch `main`/`master`/`develop`, terjadwal **mingguan** (untuk menangkap CVE baru walau tidak ada perubahan kode), atau dipicu manual lewat tab **Actions**.

```mermaid
flowchart TD
    A[Push / Pull Request] --> B["Gitleaks\nSecrets Scanning"]
    A --> C["Semgrep\nSAST"]
    B --> D["Trivy\nContainer Image Scan"]
    C --> D
    D --> E["Security Gate\nSummary"]
    B -.findings.-> F[(GitHub Security Tab)]
    C -.SARIF.-> F
    D -.SARIF.-> F
```

| Tool | Kategori | Yang dideteksi |
|---|---|---|
| **Gitleaks** | Secrets Scanning | API key, password, token, private key, connection string yang ter-commit ke git (termasuk history lama) |
| **Semgrep** | SAST | Pola kode rentan: SQL injection, command injection, XSS, insecure deserialization, hardcoded crypto, dll — di 30+ bahasa |
| **Trivy** | Container Image Scanning | Vulnerability (CVE) pada OS package & library di dalam image Docker yang sudah di-build |

Semua tool ini **open source** dan **gratis** untuk dipakai dengan cara di bawah ini (lihat catatan lisensi masing-masing di [bagian 5](#5-detail-tiap-job)).

---

## 2. Struktur File

```
.
├── .github/
│   └── workflows/
│       └── security-scan.yml   # workflow utama
├── .gitleaks.toml               # config & allowlist Gitleaks (opsional)
├── .semgrepignore                # folder/file yang dilewati Semgrep (opsional)
└── .trivyignore                  # CVE yang sengaja diabaikan Trivy (opsional)
```

Tiga file `.gitleaks.toml`, `.semgrepignore`, `.trivyignore` **sifatnya opsional** — kalau dihapus, masing-masing tool tetap berjalan dengan konfigurasi default.

---

## 3. Cara Instalasi ke Project

1. Salin folder `.github/workflows/security-scan.yml` ke root repository project Anda (buat folder `.github/workflows/` kalau belum ada).
2. (Opsional) Salin juga `.gitleaks.toml`, `.semgrepignore`, dan `.trivyignore` ke root repository.
3. Commit & push ke branch `main`/`master`/`develop`, atau buka pull request — workflow akan otomatis terdeteksi dan berjalan di tab **Actions**.
4. Jika project Anda **tidak punya Dockerfile**, job Trivy akan otomatis terdeteksi dan di-skip dengan warning — dua job lainnya (Gitleaks & Semgrep) tetap berjalan normal.

Tidak ada instalasi tool tambahan di sisi developer — semua proses scanning berjalan di runner GitHub Actions (`ubuntu-latest`) saat workflow dieksekusi.

---

## 4. Konfigurasi Secrets di GitHub

Buka **Settings → Secrets and variables → Actions → New repository secret**.

| Nama Secret | Wajib? | Kegunaan |
|---|---|---|
| `GITHUB_TOKEN` | Otomatis tersedia | Disediakan GitHub secara otomatis, tidak perlu dibuat manual. Dipakai Gitleaks untuk komentar di PR. |
| `GITLEAKS_LICENSE` | **Wajib hanya jika repo milik Organization** (tidak wajib untuk akun personal) | Free license key, daftar di [gitleaks.io](https://gitleaks.io) |
| `SEMGREP_APP_TOKEN` | Opsional | Hanya jika ingin menghubungkan ke Semgrep AppSec Platform (dashboard web, komentar PR otomatis, rule tambahan). Tanpa ini, scan tetap jalan normal pakai ruleset publik. |

Tidak ada secret yang wajib dibuat manual untuk Trivy — scan image lokal (hasil `docker build` di runner) tidak butuh kredensial apa pun. Kredensial baru diperlukan jika Anda scan image dari **private registry** (lihat [bagian 5.3](#53-trivy--container-image-scanning)).

---

## 5. Detail Tiap Job

### 5.1 Gitleaks — Secrets Scanning

**Apa itu:** Gitleaks memindai setiap commit di repository (termasuk history lama, bukan hanya commit terbaru) untuk mencari pola yang menyerupai secret: AWS access key, GitHub token, Stripe key, Slack token, private key, JWT, password hardcoded, dan ratusan pola lain.

**Kenapa `fetch-depth: 0`:** Secara default, `actions/checkout` hanya mengambil 1 commit terakhir (shallow clone). Gitleaks butuh seluruh history git untuk memindai commit-commit lama — jika tidak diset, secret yang pernah ter-commit lalu dihapus di commit berikutnya tidak akan terdeteksi.

**Mengabaikan false positive:**
- Per baris kode: tambahkan komentar `// gitleaks:allow` di baris yang bersangkutan.
- Per file/folder: tambahkan path-nya ke `[allowlist]` di `.gitleaks.toml`.

**Catatan penting:** Gitleaks-action **tidak** otomatis mengirim hasilnya ke tab Security (Code Scanning), dan ini memang disengaja oleh tim Gitleaks — karena jika secret yang sama dihapus di commit berikutnya, alert di Security tab bisa terlihat "resolved" padahal secret tersebut **tetap ada selamanya di git history** dan tetap harus dirotasi. Gitleaks-action sudah cukup sebagai gate CI lewat exit code, ditambah komentar otomatis di PR.

**Jika ditemukan secret asli (bukan false positive):** Rotasi/ganti credential tersebut **segera**, baru bersihkan history git (misal dengan `git filter-repo` atau BFG Repo-Cleaner). Mengubah/menghapus baris kode saja tidak menghilangkan secret dari history.

> Biaya: gratis untuk repo milik akun personal. Untuk repo milik Organization, perlu free license key dari gitleaks.io (tetap gratis, hanya perlu registrasi).

### 5.2 Semgrep — SAST (Static Application Security Testing)

**Apa itu:** Semgrep membaca source code (tanpa menjalankannya) dan mencocokkan pola kode dengan ribuan rule yang sudah dikurasi untuk vulnerability umum: SQL injection, command injection, path traversal, XSS, insecure deserialization, hardcoded encryption key, dll.

**Ruleset yang dipakai di template ini:**
- `p/security-audit` — rule keamanan umum lintas bahasa
- `p/secrets` — deteksi tambahan untuk hardcoded secret di source code
- `p/owasp-top-ten` — mapping ke OWASP Top 10
- `p/ci` — rule yang dioptimalkan khusus untuk CI (low false-positive)

Semua ruleset di atas **publik dan gratis**, tidak perlu login/akun. Lihat katalog lengkap di [semgrep.dev/r](https://semgrep.dev/explore) untuk menambah/mengganti ruleset sesuai stack Anda — misalnya tambahkan `p/javascript`, `p/python`, `p/golang`, dll untuk rule yang lebih spesifik per bahasa.

**Mengubah severity gate:** Flag `--error` membuat job gagal jika ada temuan apa pun. Untuk hanya menggagalkan job pada severity tertentu, ganti dengan `--severity ERROR` (sesuaikan dengan skala severity Semgrep: `INFO`, `WARNING`, `ERROR`).

**Custom rules sendiri:** Buat folder `.semgrep/` di root repo berisi file `.yml`/`.yaml` rule custom, lalu tambahkan `--config .semgrep/` ke command di workflow.

**Mengabaikan false positive:**
- Per baris: tambahkan komentar `// nosemgrep` (atau `// nosemgrep: rule-id` untuk spesifik satu rule) di baris kode yang dimaksud.
- Per file/folder: tambahkan ke `.semgrepignore`.

> Biaya: Semgrep Community Edition (yang dipakai template ini) 100% gratis & open source selamanya. Semgrep AppSec Platform (opsional, lewat `SEMGREP_APP_TOKEN`) punya free tier untuk tim kecil dan menambahkan dashboard, PR comment otomatis, serta rule proprietary tambahan.

### 5.3 Trivy — Container Image Scanning

**Apa itu:** Trivy membongkar layer-layer image Docker dan mencocokkan setiap OS package & dependency library terhadap database vulnerability (CVE) yang terus diupdate.

**Cara kerja job ini:**
1. Mengecek apakah ada `Dockerfile` di root repo.
2. Jika ada → `docker build` image tersebut, lalu Trivy scan image hasil build itu.
3. Jika tidak ada → job di-skip otomatis (cocok untuk project yang bukan aplikasi container, seperti library atau CLI tool).

**Parameter penting yang bisa disesuaikan:**

| Parameter | Default di template | Keterangan |
|---|---|---|
| `severity` | `CRITICAL,HIGH` | Level minimum yang dianggap "masalah". Tambahkan `MEDIUM,LOW` jika ingin lebih strict. |
| `ignore-unfixed` | `true` | Mengabaikan CVE yang belum ada fix dari upstream (supaya tidak stuck di vulnerability yang memang belum bisa diperbaiki). |
| `vuln-type` | `os,library` | Scan vulnerability di level OS package dan library/dependency. |
| `exit-code` | `1` | Job gagal jika ditemukan vulnerability sesuai filter `severity` di atas. |

**Mengabaikan CVE tertentu:** Tambahkan CVE ID ke file `.trivyignore` (lihat contoh komentar di file tersebut). Sertakan alasan + tanggal review supaya mudah diaudit ulang.

**Jika image dasar (base image) Anda butuh kredensial private registry**, scan image dari registry langsung (tanpa build lokal) bisa pakai environment variable `TRIVY_USERNAME` / `TRIVY_PASSWORD` (Docker Hub), atau `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` (ECR), dst — lihat dokumentasi resmi di [bagian referensi](#11-referensi) untuk daftar lengkap registry yang didukung.

> Biaya: Trivy 100% open source & gratis, tidak ada tier berbayar untuk fitur dasar ini.

---

## 6. Melihat Hasil Scan

- **Semgrep & Trivy**: hasilnya otomatis muncul di **tab Security → Code scanning alerts** pada repository (format SARIF), lengkap dengan severity, file, dan baris kode yang bermasalah. *(Catatan: fitur Code Scanning ini gratis untuk repo publik; untuk repo privat, organisasi perlu GitHub Advanced Security aktif — jika tidak tersedia, hasil tetap bisa dilihat di log job masing-masing di tab Actions.)*
- **Gitleaks**: hasilnya muncul sebagai **komentar otomatis di Pull Request** (menunjuk baris & commit yang bermasalah) dan **job summary** di tab Actions — secara sengaja tidak dikirim ke Code Scanning (lihat alasan di [bagian 5.1](#51-gitleaks--secrets-scanning)).
- **Security Gate Summary**: job terakhir menampilkan ringkasan status semua scan dalam satu log singkat, memudahkan triase cepat.

---

## 7. Branch Protection — Wajibkan Scan Lolos Sebelum Merge

Agar pull request **tidak bisa di-merge** kalau ada scan yang gagal:

1. Buka **Settings → Branches → Branch protection rules → Add rule**.
2. Isi branch pattern, misal `main`.
3. Centang **Require status checks to pass before merging**.
4. Cari dan pilih check **`Security Gate Summary`** (job gabungan di workflow ini).
5. Simpan.

Memilih job gabungan `security-gate` lebih praktis dibanding mendaftarkan 3 check satu-satu, karena tetap valid walau nama job individual berubah di kemudian hari.

---

## 8. Kustomisasi per Jenis Project

Karena template ini language-agnostic, tidak ada langkah tambahan wajib per bahasa. Tapi beberapa penyesuaian opsional yang umum dilakukan:

| Jenis Project | Penyesuaian opsional |
|---|---|
| **Node.js / TypeScript** | Tambahkan ruleset `p/javascript` atau `p/typescript` ke step Semgrep; tambahkan `node_modules/` ke `.semgrepignore` (sudah ada di contoh) |
| **Python** | Tambahkan ruleset `p/python`, `p/flask`/`p/django` sesuai framework |
| **Go** | Tambahkan ruleset `p/golang`; Trivy otomatis mendeteksi `go.sum` jika Anda menambahkan scan `fs` tambahan |
| **Java/Kotlin (Maven/Gradle)** | Tambahkan ruleset `p/java`; pertimbangkan `vuln-type: 'library'` di Trivy untuk fokus ke dependency Maven/Gradle di dalam image |
| **Monorepo / multi-service** | Duplikasi job `container-scan` per service dengan `image-ref` dan path Dockerfile berbeda, atau gunakan strategi `matrix:` |
| **Project tanpa Docker (library/CLI)** | Tidak perlu perubahan apa pun — job Trivy otomatis di-skip karena tidak ada `Dockerfile` |

---

## 9. Troubleshooting

| Masalah | Solusi |
|---|---|
| Job Gitleaks gagal dengan pesan soal license | Repo ini milik Organization → buat free license key di gitleaks.io, simpan sebagai secret `GITLEAKS_LICENSE` |
| Upload SARIF gagal dengan error `403` / `resource not accessible by integration` | Pastikan `permissions: security-events: write` ada di job tersebut, dan di **Settings → Actions → General → Workflow permissions**, pilih **Read and write permissions** |
| Hasil Code Scanning tidak muncul di repo privat | Code Scanning untuk repo privat butuh **GitHub Advanced Security** aktif di level organisasi. Jika tidak tersedia, hasil tetap ada di log job & artifact SARIF |
| Job `container-scan` selalu di-skip | Pastikan ada file bernama tepat `Dockerfile` (huruf besar D) di root repo, atau sesuaikan path-nya di step "Detect Dockerfile" |
| Semgrep gagal dengan error terkait `dependabot` | Memang disengaja — workflow ini melewati run yang dipicu oleh Dependabot untuk menghindari error permission. Hapus baris `if: (github.actor != 'dependabot[bot]')` jika ingin tetap scan PR dari Dependabot |
| Ingin scan lebih cepat tanpa menunggu Gitleaks/Semgrep selesai dulu | Hapus baris `needs: [secrets-scan, sast-scan]` di job `container-scan` agar ketiga job berjalan paralel |

---

## 10. Catatan Penting: Migrasi Node 20 → Node 24

GitHub mulai menjalankan JavaScript Actions di atas **Node 24** secara default sejak pertengahan Juni 2026, dan akan **menghapus dukungan Node 20 sepenuhnya pada September 2026**. Semua versi action di template ini (`actions/checkout@v6`, `gitleaks/gitleaks-action@v3`, `github/codeql-action/upload-sarif@v4`, `aquasecurity/trivy-action@v0.36.0`) sudah kompatibel dengan Node 24.

Jika di masa depan Anda menambah action lain ke workflow ini, pastikan menggunakan versi terbaru — versi lama yang masih berjalan di Node 20 akan mulai gagal tanpa peringatan tambahan setelah Node 20 benar-benar dihapus dari runner.

---

## 11. Referensi

- Gitleaks: [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) · [github.com/gitleaks/gitleaks-action](https://github.com/gitleaks/gitleaks-action)
- Semgrep: [semgrep.dev/docs](https://semgrep.dev/docs/) · [katalog ruleset publik](https://semgrep.dev/explore)
- Trivy: [trivy.dev](https://trivy.dev/) · [github.com/aquasecurity/trivy-action](https://github.com/aquasecurity/trivy-action)
- GitHub Code Scanning (SARIF): [docs.github.com — Uploading a SARIF file](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github)
