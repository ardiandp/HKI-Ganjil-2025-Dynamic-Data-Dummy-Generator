# Cara Menjalankan Streamlit dari Terminal / CMD

Prerequisites:
- Python 3.8+ terpasang dan dapat diakses lewat terminal/CMD.
- Akses ke folder proyek (contoh: `C:\laragon\www\HKI Ganjil 2025`).

Langkah cepat:

1. Masuk ke folder proyek (ubah path sesuai lokasi)
```bash
cd "C:\laragon\www\HKI Ganjil 2025"
mkdir streamlit-app
cd streamlit-app
```

2. Buat dan aktifkan virtual environment
- Windows (CMD/PowerShell):
```bash
python -m venv .venv
.venv\Scripts\activate
```
- macOS / Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install Streamlit
```bash
pip install --upgrade pip
pip install streamlit
```

4. Buat file aplikasi (mis. `app.py`)
```python
import streamlit as st

st.title("Halo Streamlit")
name = st.text_input("Nama Anda")
if st.button("Sapa"):
    st.success(f"Halo, {name}!")
```

5. Jalankan aplikasi
```bash
streamlit run app.py
```
- Buka browser: http://localhost:8501
- Hentikan server di terminal dengan Ctrl+C

Opsi tambahan:
- Jalankan agar bisa diakses dari jaringan lokal:
```bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```
- Cek demo bawaan:
```bash
streamlit hello
```

Tips:
- Simpan dependensi: `pip freeze > requirements.txt`
- Jika perintah `streamlit` tidak ditemukan, pastikan venv aktif dan PATH benar.
- Untuk restart, hentikan (Ctrl+C) lalu jalankan ulang perintah `streamlit run`.

Selesai.