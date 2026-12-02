# Hasil uji keamanan dan catatan perubahan

Diperbarui 2026-12-02 (produksi `v1.1` di commit `261fac3`; `main` dan `v1.0_dev` memuat commit itu). Bagian A dijalankan ulang pada
2026-12-02, bagian C pada 2026-11-26, bagian B dan D pada 2026-11-19 (B dicek ulang sebagian pada 2026-12-02). Bagian E
diambil dari audit lama dan TIDAK dijalankan ulang.

## A. Uji otomatis

| Pemeriksaan | Hasil |
|---|---|
| Backend lengkap (`pytest -q`) | 136 lulus |
| Backend terkait keamanan (16 file, perintah di bawah) | 85 lulus |
| Frontend lengkap (`ng test --no-watch`, zona waktu UTC) | 142 lulus, 36 file |
| Lint backend (`ruff check --select F,E9`) | bersih |
| Build produksi (`ng build`) | berhasil |

```bash
cd backend && python -m pytest -q tests/test_auth_session.py tests/test_crash_defence_login.py \
  tests/test_crash_defence_data.py tests/test_hostile_input.py tests/test_revoke_session.py tests/test_staff.py \
  tests/test_staff_rules.py tests/test_config.py tests/test_google_callback.py tests/test_google_credentials.py \
  tests/test_google_oauth.py tests/test_verify_safety.py tests/test_self_overlap.py tests/test_closure_overlap.py \
  tests/test_booking_rules.py tests/test_lead_rule.py
```

Yang dibuktikan (nama test ada di `backend/tests/`):

- Login: domain email diperiksa persis; hanya identitas yang diminta; kegagalan mengarahkan ulang tanpa detail mentah.
- Sesi: refresh memutar token; ditolak sepekan setelah login (batas 7 hari, lihat temuan 1); logout mencabut sesi.
- CSRF dan input jahat: header non-ASCII 403/401; bypass hanya untuk GET callback; dokumentasi API mati; jawaban tidak
  di-cache; input ekstrem ditolak (422); error tak terduga dijawab 500 generik.
- Konfigurasi: secret minimal 32 karakter dan berbeda; kunci service account rusak tidak pernah ditampilkan.
- Staf: hanya staf lolos; override yang gagal tidak membatalkan siapa pun.
- Integritas: booking di ruangan tertutup ditolak; satu orang satu ruangan per jam; penutupan tumpang tindih ditolak.

Pipeline GitHub Actions (`.github/workflows/ci.yml`) menjalankan test dan build pada setiap push; deploy hanya jika semua
lulus. Run pertama gagal dan deploy dilewati: https://github.com/santos-gif/room-booking/actions/runs/45749441084
(gambar: `screenshots/p11-01-red-run-deploy-skipped.png`).

## B. Pemeriksaan database (hanya baca, produksi)

- `authenticated` tidak punya hak UPDATE pada `users.role`; hanya `nim` dan `major`.
- Dicek ulang 2026-12-02: belum ada migrasi baru yang diterapkan. Policy `appointments_update_own` dan hak `UPDATE(status)` masih
  ada, tabel `google_refresh_tokens` masih ada, constraint `room_closures_no_overlap` belum ada (tidak ada data penutupan).
- Semua fungsi `SECURITY DEFINER` mengunci `search_path`; RLS aktif pada 6 tabel.
- Fungsi yang bisa dipanggil `anon` memeriksa secret backend atau identitas pemanggil.
- SQL repo diputar ulang pada Postgres kosong (Docker): `supabase/main.sql` dan 18 migrasi lulus. Hasilnya lebih ketat
  daripada produksi pada beberapa policy dan hak kolom (temuan 5).

## C. Audit dependensi (`npm audit --omit=dev`)

Sebelum perbaikan (2026-11-19): 10 temuan, 3 tinggi. Setelah `npm audit fix` tanpa `--force` (2026-12-02): 5 temuan, 1 tinggi,
3 sedang, 1 rendah, 0 kritis. Sisanya hanya alat build: `vite` (tinggi; celah ada di server dev dan `launch-editor`, tidak ikut
ke produksi), `@ngx-env/builder`, `glob`, `minimatch` (sedang) dan `@angular/build` (rendah). Memperbaikinya butuh mengganti
versi mayor `@ngx-env/builder`, tidak diambil. Test dan build lulus setelah perbaikan (142 test, dijalankan per kelompok karena
satu kali jalan penuh kehabisan memori di laptop ini).

`pip-audit` untuk backend (2026-12-02): pada instalasi baru dari `pyproject.toml`, seperti CI dan Vercel, tidak ada paket aplikasi
yang rentan; hanya `pip` sebagai alat pemasang. Venv lokal yang lama punya 6 temuan di `oauthlib`, `opentelemetry-api`, `pyasn1`
(sudah diperbaiki di versi baru; tidak ada file kunci, jadi instalasi baru langsung mendapat versi itu).

Linter keamanan Supabase (2026-12-02): `btree_gist` di schema `public`; fungsi `SECURITY DEFINER` yang bisa dipanggil `anon` atau
`authenticated` lewat `/rest/v1/rpc/` (yang memakai `backend_secret` memeriksa secret itu); proteksi kata sandi bocor mati, tidak
relevan karena login Email sudah dimatikan. Belum ditinjau satu per satu.

Vercel Firewall (2026-12-02): satu aturan rate limit aktif, 600 permintaan per menit per IP untuk semua jalur `/api/`; aturan
OWASP inti (`gen`, `rce`, `sqli`, `xss`) aktif tetapi hanya mencatat (`log`), tidak memblokir.

## D. Temuan tinjauan kode (metode skill `security-audit` Cloudflare, sebagian)

Tinjauan sumber oleh satu agen, tanpa verifikator independen, tanpa menjalankan kode proyek.

| # | Temuan | Tingkat | Status |
|---|---|---|---|
| 1 | Batas sesi 7 hari mungkin tidak pernah berlaku (cara membaca klaim `amr`) | perlu validasi | bukan bug: `amr` tidak bertambah saat refresh (diuji di produksi), #1 ditutup |
| 2 | Token Google lama masih tersimpan di database | rendah | migrasi diterapkan 2026-12-02, #2 ditutup |
| 3 | Pemeriksaan CSRF dilewati untuk semua metode di path callback OAuth | informasi | diperbaiki, dirilis di v1.1, #3 ditutup |
| 4 | CSP mengizinkan inline style (`style-src 'unsafe-inline'`) | informasi | risiko diterima, #4 ditutup (catatan di bawah tabel) |
| 5 | Produksi lebih longgar dari SQL repo (mahasiswa dapat mengubah `status` bookingnya; repo kurang hak INSERT) | sedang | migrasi diterapkan 2026-12-02, #20 ditutup |

Catatan #4: `style-src 'unsafe-inline'` tetap dipakai karena Angular Material dan CDK menulis atribut `style` saat runtime
(overlay, dialog, datepicker). Nonce butuh nilai baru di tiap respons HTML, padahal ini SPA statis di Vercel; hash tidak
mencakup atribut `style` tanpa `'unsafe-hashes'`. Risikonya terbatas: inline style tidak bisa menjalankan skrip, dan
`script-src 'self'` tetap ketat (tanpa inline script atau `unsafe-eval`). Aplikasi juga tidak menampilkan HTML dari pengguna.

## E. Audit manual sebelumnya (dari `checklist_mvp.md`, tidak dijalankan ulang)

Review kode, fuzzing 4.500+ request, dan pengujian dari luar terhadap situs produksi. Daftar risiko ada di
`checklist_mvp.md`, bagian "Risiko keamanan yang diketahui" (sebagian sudah usang, misalnya lama sesi 30 hari).

## F. Catatan perubahan yang relevan dengan keamanan

| Perubahan | Dampak | Status |
|---|---|---|
| Satu service account menulis ke kalender | Mahasiswa tidak lagi memberi akses Calendar | aktif |
| Peran `staff` hanya lewat SQL admin | Mahasiswa tidak bisa menaikkan peran | diterapkan |
| Penutupan, override, notifikasi (RLS), log audit staf | Tindakan staf tercatat | diterapkan |
| Satu orang satu ruangan per jam | Menutup booking dua ruangan di jam sama | diterapkan |
| Batas sesi 7 hari | Lihat temuan 1 | terbukti di produksi |
| CSRF bypass hanya untuk GET | Rute POST baru tidak bisa melewati CSRF | dirilis di `v1.1` |
| Penutupan tidak boleh tumpang tindih | Ditolak form dan backend; constraint database | diterapkan 2026-12-02 (#15) |
| Deploy hanya setelah test lulus; auto-deploy Vercel mati | Kode gagal test tidak tayang | dirilis di `v1.1` |
| `AuthService.me()` memperbarui sesi satu kali sebelum menolak | Muat ulang setelah cookie akses habis tidak mengeluarkan mahasiswa | dirilis di `v1.1`, diuji di produksi |

## G. Belum diuji

Pemindai exploit otomatis, `pip-audit`, uji beban, sesi staf asli terhadap produksi, batas 7 hari dengan token asli,
dan aturan rate limit di dashboard Vercel.
