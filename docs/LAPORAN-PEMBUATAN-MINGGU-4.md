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

## 6. Lampiran Cuplikan Kode Utama (Minggu 4)

### `app/services/nim_generator.py` ([Lihat kode lengkap di GitHub (75 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/app/services/nim_generator.py))

````python
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.models.nim_counter import NimCounter

MAX_NIM_SEQUENCE = 9999


class InvalidNIMDataError(ValueError):
    """Dilempar ketika data pembentuk NIM (tahun/kode prodi/nomor urut) tidak valid."""


class NIMCapacityExceededError(OverflowError):
    """Dilempar ketika nomor urut NIM melampaui batas 4 digit (9999)."""


def format_nim(tahun: int, kode_prodi: str, nomor_urut: int) -> str:
    """Pure function untuk membentuk NIM 11 digit: YYYY + PPP + NNNN.

    Keputusan desain (lihat docs/ADR-002-pmb-approve-nim-testing.md):
    menggunakan 11 digit angka murni tanpa tanda strip agar mudah disimpan,
    diurutkan, dan divalidasi secara konsisten.
    """
    if not (1000 <= tahun <= 9999):
        raise InvalidNIMDataError("Tahun NIM harus terdiri dari 4 digit (1000-9999)")

    cleaned_kode = kode_prodi.strip()
    if len(cleaned_kode) != 3 or not cleaned_kode.isdigit():
        raise InvalidNIMDataError("Kode program studi harus berupa 3 digit angka")

    if not (1 <= nomor_urut <= MAX_NIM_SEQUENCE):
        raise InvalidNIMDataError(
            f"Nomor urut NIM harus berada di rentang 1 sampai {MAX_NIM_SEQUENCE}"
        )

    return f"{tahun:04d}{cleaned_kode}{nomor_urut:04d}"


def generate_nim(db: Session, tahun: int, kode_prodi: str) -> str:
    """Menghasilkan NIM baru secara aman terhadap race condition memakai tabel nim_counter.

    Catatan arsitektur:
    - Menggunakan SELECT ... FOR UPDATE (with_for_update) agar di MySQL/InnoDB atau
      PostgreSQL baris counter terkunci hingga transaksi caller selesai.
    - Sengaja hanya memanggil db.flush(), BUKAN db.commit(), karena pengelolaan
      transaksi menjadi tanggung jawab PMBService.approve().
    """
    cleaned_kode = kode_prodi.strip()
    if len(cleaned_kode) != 3 or not cleaned_kode.isdigit():
        raise InvalidNIMDataError("Kode program studi harus berupa 3 digit angka")

    if not (1000 <= tahun <= 9999):
        raise InvalidNIMDataError("Tahun NIM harus terdiri dari 4 digit (1000-9999)")

    stmt = (
# ... (dipotong untuk ringkasan laporan; total 75 baris — lihat lengkap di GitHub)
````
### `app/services/pmb_service.py` ([Lihat kode lengkap di GitHub (264 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/app/services/pmb_service.py))

````python
from datetime import datetime, timezone

from sqlalchemy import func, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session, joinedload

from app.models.calon_mahasiswa import CalonMahasiswa, StatusPMB
from app.models.jalur_masuk import JalurMasuk
from app.models.program_studi import ProgramStudi
from app.schemas.pmb import (
    JalurStatOut,
    PMBStatsOut,
    ProdiStatOut,
    RegisterRequest,
    StatusOut,
)
from app.services.nim_generator import (
    InvalidNIMDataError,
    NIMCapacityExceededError,
    generate_nim,
)


class EmailAlreadyRegisteredError(Exception):
    """Dilempar ketika email pendaftar sudah terdaftar di sistem."""


class InvalidReferenceError(Exception):
    """Dilempar ketika program studi atau jalur masuk tidak ditemukan."""


class ApplicantNotFoundError(Exception):
    """Dilempar ketika ID pendaftar tidak ditemukan di database."""


class InvalidStatusTransitionError(Exception):
    """Dilempar ketika transisi status melanggar aturan state machine PMB."""


class PMBService:
    """Lapisan aturan bisnis & state machine modul Penerimaan Mahasiswa Baru (PMB)."""

    @staticmethod
    def register(db: Session, data: RegisterRequest) -> CalonMahasiswa:
        normalized_email = str(data.email).strip().lower()

        # 1. Cek apakah email sudah pernah terdaftar
        existing = db.scalar(
            select(CalonMahasiswa).where(CalonMahasiswa.email == normalized_email)
        )
        if existing is not None:
            raise EmailAlreadyRegisteredError("Email sudah terdaftar")

        # 2. Pastikan program studi dan jalur masuk benar-benar ada
        prodi = db.get(ProgramStudi, data.program_studi_id)
# ... (dipotong untuk ringkasan laporan; total 264 baris — lihat lengkap di GitHub)
````
### `tests/test_nim_generator.py` ([Lihat kode lengkap di GitHub (70 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-4/blob/main/tests/test_nim_generator.py))

````python
import pytest
from sqlalchemy.orm import Session

from app.models.nim_counter import NimCounter
from app.services.nim_generator import (
    InvalidNIMDataError,
    NIMCapacityExceededError,
    format_nim,
    generate_nim,
)


def test_format_nim_valid_zero_padding() -> None:
    """Unit test murni (tanpa DB) untuk memverifikasi format 11 digit dan zero-padding 4 digit."""
    assert format_nim(2025, "001", 1) == "20250010001"
    assert format_nim(2025, "001", 42) == "20250010042"
    assert format_nim(2026, "002", 9999) == "20260029999"


@pytest.mark.parametrize("bad_kode", ["", "1", "01", "0001", "ABC", "01A"])
def test_format_nim_invalid_kode_prodi(bad_kode: str) -> None:
    with pytest.raises(InvalidNIMDataError):
        format_nim(2025, bad_kode, 1)


@pytest.mark.parametrize("bad_tahun", [999, 10000, -2025])
def test_format_nim_invalid_tahun(bad_tahun: int) -> None:
    with pytest.raises(InvalidNIMDataError):
        format_nim(bad_tahun, "001", 1)


@pytest.mark.parametrize("bad_seq", [0, -1, 10000])
def test_format_nim_invalid_nomor_urut(bad_seq: int) -> None:
    with pytest.raises(InvalidNIMDataError):
        format_nim(2025, "001", bad_seq)


def test_generate_nim_reset_per_tahun_dan_prodi(db: Session) -> None:
    """Nomor urut harus dihitung ulang per kombinasi (tahun, kode_prodi)."""
    # Arrange & Act
    nim_ti_1 = generate_nim(db, tahun=2025, kode_prodi="001")
    nim_ti_2 = generate_nim(db, tahun=2025, kode_prodi="001")
    nim_si_1 = generate_nim(db, tahun=2025, kode_prodi="002")
    nim_ti_2026_1 = generate_nim(db, tahun=2026, kode_prodi="001")
    db.commit()
# ... (dipotong untuk ringkasan laporan; total 70 baris — lihat lengkap di GitHub)
````
