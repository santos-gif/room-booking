# Checklist MVP — Discussion Room Booking

Terakhir dijalankan: 2026-12-02 (produksi `v1.1` di commit `261fac3`; `main` dan `v1.0_dev` memuat commit itu, `main` kini cabang pengembangan).

## Ringkasan pengujian

| Pemeriksaan | Hasil |
|---|---|
| Unit test backend (`pytest`, 28 file) | PASSED 136/136 |
| Unit test frontend (`ng test`, 36 file, zona waktu UTC) | PASSED 142/142 |
| Lint backend (`ruff check --select F,E9`) dan aturan ukuran file (150 baris/kolom) | Bersih |
| Build produksi (`ng build`) | OK |
| Pipeline GitHub Actions (test, build, deploy) | Hijau pada `main`, `v1.0_dev`, `v1.1` |
| Deploy produksi (`v1.1`, commit `261fac3`) | READY di Vercel |
| Uji asap situs produksi (tanpa login) | Beranda 200, API terlindungi 401, POST callback tanpa CSRF 403 |
| SQL repo diputar ulang pada Postgres kosong (Docker) | `main.sql` + 16 migrasi pertama lulus; 2 migrasi terbaru belum diuji |
| Booking nyata ke Supabase dan Google Calendar | Dilakukan pemilik di produksi (booking staff terkonfirmasi, event ada) |

Bukti pipeline: `docs/screenshots/` (run merah, run hijau, produksi). Hasil keamanan: `docs/security-test-results.md`.

## Migrasi Supabase

| File | Status di produksi |
|---|---|
| `main.sql` dan `migrations/202610050001` sampai `202610300001` | Diterapkan |
| `202611050001_closure_no_overlap.sql` (isu #15) | Diterapkan 2026-12-02; constraint `room_closures_no_overlap` ada |
| `202611260001_align_appointment_grants.sql` (isu #20) | Diterapkan 2026-12-02; policy `appointments_update_own` dan hak UPDATE `status` hilang |
| `202611260002_drop_legacy_google_tokens.sql` (isu #2) | Diterapkan 2026-12-02; tabel dan fungsi token hilang |

Ketiganya lolos replay di Postgres kosong (Docker) dan diverifikasi di produksi (baca saja), lalu satu booking dan pembatalan
dicoba di situs hidup.

## Fitur inti

| # | Fitur | Unit test | Status |
|---|---|---|---|
| 1 | Login Google, hanya `@student.pradita.ac.id` / `@pradita.ac.id` | `test_google_email_domain_validation_is_exact`, `test_google_callback_*` | PASSED |
| 2 | Onboarding NIM + jurusan, ubah profil | `test_onboarding_rejects_unapproved_major_and_nonpositive_nim` | PASSED |
| 3 | Slot: hari kerja, 08:00–17:00 WIB, 1 jam, 2 ruangan; jam yang sudah lewat tidak ditawarkan | `test_availability_*`, `test_the_booking_page_offers_staff_no_hour_that_has_ended`, `slot-grid.spec.ts` | PASSED |
| 4 | Booking dan sinkron ke Google Calendar ruangan yang dipilih | `test_appointment_persists_and_syncs_calendar_event` | PASSED |
| 5 | Maksimal 3 booking aktif per mahasiswa (staf tanpa batas, label disembunyikan) | `test_availability_closes_every_slot_at_the_booking_limit`, `test_staff_*` | PASSED |
| 6 | Lihat dan batalkan booking sendiri; notifikasi bila staf membatalkan | `test_cancellation_*`, `my-bookings-page.spec.ts` | PASSED |
| 7 | Sesi: refresh token, batas 7 hari, logout | `test_refresh_*`, `test_logout_*` (batas 7 hari: diuji di produksi, isu #1 ditutup) | PASSED |
| 8 | Kalender gagal → booking dibatalkan, slot kembali bebas | `test_calendar_failure_removes_the_booking` | PASSED |
| 9 | Rekonsiliasi harian (cron) dilindungi secret | `test_reconciliation_requires_configured_bearer_secret` | PASSED |
| 10 | Staf: tutup ruangan (tanpa tumpang tindih), ambil slot, daftar penutupan | `test_staff*.py`, `test_closure_overlap.py`, `staff-page.spec.ts` | PASSED |
| 11 | Satu orang satu ruangan per jam | `test_self_overlap.py` | PASSED |
| 12 | Waktu tampil dalam WIB di perangkat mana pun | `slot-grid.spec.ts`, `booking-card.spec.ts` (diuji dalam UTC) | PASSED |

## Input tidak valid, data kosong, loading, kegagalan

| Kasus | Penanganan | Diperiksa |
|---|---|---|
| NIM kosong / jurusan belum dipilih | Pesan error di form | Unit test backend |
| Belum ada booking | Kartu "No upcoming bookings" | Tampilan (mock) |
| Memuat data / daftar penutupan | Skeleton, "Loading closures…" | Unit test, tampilan |
| Server tidak terjangkau / error 5xx | Dialog "An Error Occurred" | Tampilan (mock) |
| Slot sudah diambil / batas 3 / jam sudah lewat | Pesan 409/422 di dialog hasil | Unit test backend |
| Kalender ruangan tidak bisa ditulis service account | Pesan "room calendar is not available" (403) | Unit test; kejadian nyata, isu #5 |

## Keterbatasan yang diketahui

- Aturan 5 menit (slot tidak bisa dipesan kurang dari 5 menit sebelum mulai) dijaga di backend dan trigger booking-window;
  staf dikecualikan dan hanya boleh memesan jam yang belum berakhir lewat halaman Book a room.
- Judul event Calendar `Discussion Room {1/2}-{Nama} ({NIM})` berlaku untuk booking baru dan update; event hasil rekonsiliasi
  memakai judul tanpa nama/NIM.
- NIM unik dipaksa database; NIM tidak diverifikasi terhadap email dan mahasiswa dapat mengubah NIM-nya.
- Penghapusan event di Google Calendar terlihat dalam kira-kira 35 detik selama halaman My bookings terbuka, atau saat dimuat
  ulang, atau saat cron harian jalan. Notifikasi push Google Calendar belum dibuat.
- Daftar bookings disimpan di cache sesi browser (1 menit); dibuang setiap booking dibuat atau diubah.
- Preview (`main` dan `vX.Y_dev`) di Vercel dilindungi login Vercel, dan login Google selalu kembali ke alamat produksi, jadi penguji tidak
  bisa masuk lewat preview.
- Jalur rekonsiliasi (legacy, sync, replacement) belum punya unit test lengkap.
- Pipeline memakai action GitHub (`checkout@v4`, `setup-node@v4`, `setup-python@v5`) yang akan dipaksa ke Node 24; belum diperbarui.

## Risiko keamanan yang diketahui

Rinci di `docs/security-test-results.md`. Semua 22 isu GitHub sudah ditutup (2026-12-02).

- **Batas sesi 7 hari terbukti** dengan token asli (isu #1, ditutup): entri `amr` tidak bertambah saat refresh, hanya `iat`.
- **Policy dan hak kolom produksi disamakan dengan SQL repo** (isu #20, diterapkan): mahasiswa tidak lagi bisa mengubah `status`
  booking sendiri, dan hak INSERT untuk `google_calendar_id`/`google_event_id` tetap ada.
- **Token Google lama sudah dihapus dari database** (isu #2) dan `GOOGLE_TOKEN_ENCRYPTION_KEY` sudah dihapus dari Vercel
  (production dan preview, 2026-12-02). Risiko sisa yang diterima: izin Calendar lama masih tercatat di Akun Google
  mahasiswa itu (hanya dia yang bisa mencabutnya), tetapi tokennya tidak ada lagi di sistem dan kuncinya sudah dihapus.
- **Muat ulang halaman setelah cookie akses habis (1 jam)** dulu mengeluarkan mahasiswa; kini sesi diperbarui satu kali dulu.
- **Satu kredensial service account menulis ke kedua kalender.** Jika `GOOGLE_SERVICE_ACCOUNT_JSON` bocor, penyerang bisa mengubah
  event di kedua kalender itu (hanya itu). Putar kunci jika dicurigai bocor.
- **Rate limit** (dicek 2026-12-02): satu aturan aktif, 600 permintaan per menit per IP untuk semua jalur `/api/`. Aturan OWASP inti
  Vercel hanya mencatat, tidak memblokir.
- **Login Email di Supabase** sudah dimatikan (2026-12-02); hanya Google yang masuk. Proteksi kata sandi bocor ikut tidak relevan.
- **Email kampus yang dipakai ulang** bisa mewarisi akun lama; belum ada pengikatan ke `sub` Google.
- **Insert langsung ke Supabase** dengan kunci publik bisa menahan satu slot ekstra sampai cron harian membersihkannya.
- **Kalender ruangan harus dibagikan** ke service account dengan izin "Make changes to events", jika tidak booking gagal (403).
- Dependensi alat build punya 5 temuan `npm audit` (1 tinggi, hanya server dev Vite; sebelumnya 10); `pip-audit` bersih pada instalasi baru.
- CSP mengizinkan inline style (isu #4, ditutup sebagai risiko diterima): Angular Material menulis atribut `style` saat runtime.

Link video demo: https://drive.google.com/drive/folders/1w3qJziggvK4wHWlg2-z_DbvWK-4eC_5x?usp=drive_link
