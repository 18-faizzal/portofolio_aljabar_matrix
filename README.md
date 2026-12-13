# Analisis Keseimbangan Debit pada Jaringan Pipa Penyaluran Minyak Bumi Menggunakan Aljabar Matriks

Dashboard Streamlit untuk Portofolio Aljabar Matriks (Semester Gasal 2026/2027).
Matriks utama:

```
A = [ 1    1   0  0 ]        b = [ 500 ]
    [-1    0   1  0 ]            [-120 ]
    [ 0   -1   0  1 ]            [-180 ]
    [ 1  -1.5  0  0 ]            [   0 ]
```

Solusi: x = (300, 200, 180, 20).

## Isi dashboard

| Tab | Isi |
|---|---|
| Studi kasus | Skema jaringan, makna tiap persamaan, neraca total, pustaka |
| Solusi SPL | Gauss–Jordan langkah demi langkah, rank, solusi, verifikasi |
| 1 | Kebebasan linier kolom, relasi kolom, rank, basis ruang kolom |
| 2 | Teorema konsistensi, basis ruang null, solusi umum, rentang parameter |
| 3 | Ortogonalitas, Gram–Schmidt, solusi norma minimum |
| 4 | Data diubah → tidak konsisten → kuadrat terkecil, residual |
| 5 | Polinom karakteristik, nilai/vektor eigen, diagonalisasi |
| 6 | Transformasi linier: kernel, range, rank + nullity |
| 7 | LU, pivot nol, SVD, pseudoinvers, sparsitas |

Catatan: matriks A di atas berpangkat penuh (det = −2,5), sehingga ruang null-nya {0}.
Agar konsep ruang null / relasi kolom / norma minimum bisa diamati, tersedia **varian pembanding**
(baris 1–3 saja, tanpa baris rasio) di sidebar.

## Menjalankan di komputer sendiri

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Buka http://localhost:8501.

## Deploy ke Streamlit Community Cloud (link untuk dikumpulkan)

1. Buat repositori GitHub baru (publik), lalu unggah isi folder ini
   (`app.py`, `utils.py`, `requirements.txt`, `README.md`, `.streamlit/config.toml`).
2. Buka https://share.streamlit.io dan masuk dengan akun GitHub.
3. Klik **Create app** → pilih repositori, cabang `main`, file utama `app.py` → **Deploy**.
4. Setelah selesai, salin URL `https://namaapp.streamlit.app` dan kumpulkan bersama link GitHub.

## Struktur

- `app.py` — tampilan dashboard (9 tab).
- `utils.py` — hitungan eksak dengan pecahan (`fractions.Fraction`): Gauss–Jordan, ruang null,
  Gram–Schmidt, persamaan normal, LU, polinom karakteristik. NumPy/SciPy dipakai untuk pemeriksaan,
  SVD, dan nilai eigen kompleks.
