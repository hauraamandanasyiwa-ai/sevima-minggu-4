# Laporan Pembuatan Sistem — Minggu 4

## State Machine PMB, Generator NIM Otomatis & Automated Testing (Pytest)

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul PMB Lanjutan & Pengujian — Minggu 4  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 4:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-4  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-4.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-4/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-4.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Pengembangan lanjutan Modul PMB mencakup alur persetujuan/penolakan (approve/reject state machine), generator NIM otomatis berbasis tabel counter, endpoint status dan statistik pendaftar, serta suite pengujian otomatis menggunakan Pytest dengan coverage 95%.

## 2. Komponen & Fitur Utama yang Dibangun

- Model NimCounter dan migrasi Alembic 0002_add_nim_counter.py dengan composite primary key untuk penomoran NIM yang konsisten dan aman.
- Layanan NIMGenerator untuk membentuk NIM otomatis berdasarkan tahun masuk, kode prodi, dan nomor urut.
- State machine persetujuan/penolakan calon mahasiswa (approve/reject) lengkap dengan endpoint cek status dan statistik PMB.
- Suite pengujian otomatis Pytest menggunakan fixture SQLite in-memory dan FastAPI dependency_overrides dengan cakupan pengujian mencapai 95%.
- Dokumentasi ADR-002, template Pull Request (.github/pull_request_template.md), dan pembaruan AI Usage Log dengan refleksi OPAR.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/models/nim_counter.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/app/models/nim_counter.py) | Model tabel counter penomoran NIM |
| [`alembic/versions/0002_add_nim_counter.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/alembic/versions/0002_add_nim_counter.py) | Migrasi penambahan tabel nim_counter |
| [`app/services/nim_generator.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/app/services/nim_generator.py) | Logika pembuatan NIM otomatis |
| [`app/services/pmb_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/app/services/pmb_service.py) | State machine approve/reject dan statistik PMB |
| [`tests/test_nim_generator.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/tests/test_nim_generator.py) | Unit & DB test generator NIM |
| [`tests/test_pmb_api.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/tests/test_pmb_api.py) | Integration test seluruh endpoint API PMB |

## 4. Pengujian, Validasi & Cara Menjalankan

Seluruh unit test dan integration test di tests/test_nim_generator.py dan tests/test_pmb_api.py lulus dengan coverage 95%.

```bash
pip install -r requirements.txt && pytest -v
```

## 5. Riwayat Commit GitHub (Minggu 4)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`68dfe44`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/68dfe44) | 2026-11-20 | docs: add ADR-002, PR template, Minggu 4 AI Usage Log with OPAR, and update README [AI-assisted] |
| [`819ff1c`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/819ff1c) | 2026-11-20 | test(pmb): add pytest suite with in-memory SQLite fixtures (95% coverage) [AI-assisted] |
| [`59d50c2`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/59d50c2) | 2026-11-20 | feat(api): implement approve/reject state machine, NIM generator, status, and stats endpoints [AI-assisted] |
| [`12232ab`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/12232ab) | 2026-11-20 | feat(db): add NimCounter model and Alembic migration 0002 [AI-assisted] |
| [`e029724`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/e029724) | 2026-11-20 | chore(minggu-3): bersihkan branch minggu-3 agar khusus berisi file Minggu 3 |
| [`acf0636`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/commit/acf0636) | 2026-11-20 | feat(minggu-3): tambahkan hasil implementasi tugas Minggu 3 |
