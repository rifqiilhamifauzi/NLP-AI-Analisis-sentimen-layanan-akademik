# Hybrid NLP Agent: Analisis Sentimen Layanan Akademik

Aplikasi web berbasis **Streamlit** untuk menganalisis sentimen ulasan mahasiswa terhadap layanan akademik menggunakan arsitektur **Hybrid NLP**:
- **IndoBERT (`taufiqdp/indonesian-sentiment`)** untuk klasifikasi sentimen lokal, perhitungan probabilitas Softmax, dan inspeksi tokenisasi WordPiece.
- **Google Gemini (`gemini-3.5-flash-lite`)** untuk verifikasi konteks, deteksi keluhan implisit/sarkasme, penentuan aspek layanan & prioritas penanganan, rekomendasi tindak lanjut, draf balasan mahasiswa, serta penyusunan laporan evaluasi batch.

---

## Fitur Utama

1. **Analisis Ulasan Tunggal**
   - Klasifikasi sentimen (`positif`, `netral`, `negatif`) beserta distribusi probabilitas Softmax.
   - Verifikasi konteks otomatis oleh Gemini dengan output JSON terstruktur berbasis Pydantic (`LLMReasoningOutput`).
   - Rekomendasi tindakan untuk unit layanan akademik dan draf balasan untuk mahasiswa.
   - Inspeksi tokenisasi WordPiece dan `token_ids` (`input_ids`).

2. **Analisis Batch & Laporan Evaluasi**
   - Mendukung unggah dataset berformat `.csv` dan `.xlsx` (tersedia tombol unduh template CSV).
   - Pemetaan kolom teks ulasan dan kolom sentimen acuan (opsional untuk evaluasi kesesuaian).
   - Inferensi seluruh baris dijalankan secara lokal menggunakan IndoBERT untuk efisiensi kuota API.
   - Ringkasan KPI sentimen, ekspor tabel hasil ke `.csv`, dan pembuatan laporan evaluasi eksekutif dalam format Markdown (`.md`) melalui satu kali panggilan Gemini API.

3. **Mode Lokal & Hybrid**
   - Aplikasi tetap dapat berjalan dalam **Mode Lokal (IndoBERT)** apabila `GEMINI_API_KEY` belum diisi atau toggle penalaran Gemini dinonaktifkan.

---

## Arsitektur Sistem

```mermaid
flowchart TD
    User["Pengguna"] --> UI["Streamlit UI (app.py)"]
    Config[".streamlit/config.toml & .env"] --> UI
    UI --> Agent["HybridAcademicSentimentAgent (agent_nlp.py)"]
    Agent --> IndoBERT["IndoBERTClassifier - taufiqdp/indonesian-sentiment"]
    Agent -->|"Penalaran Aktif"| Gemini["Google Gemini API (gemini-3.5-flash-lite)"]
    Gemini --> Schema["Validasi Skema (LLMReasoningOutput)"]
```

### Komponen Utama

| Komponen | Lokasi | Peran |
|---|---|---|
| Antarmuka Web | `app.py` | UI Streamlit untuk konfigurasi sidebar, analisis tunggal, analisis batch, dan tampilan arsitektur. |
| Logika Agent & Model | `agent_nlp.py` | Implementasi `IndoBERTClassifier`, `HybridAcademicSentimentAgent`, dan skema `LLMReasoningOutput`. |
| Konfigurasi Tema | `.streamlit/config.toml` | Pengaturan tema antarmuka terang dan `toolbarMode = "minimal"`. |
| Daftar Dependensi | `requirements.txt` | Pustaka Python (`streamlit`, `transformers`, `torch`, `google-genai`, `pydantic`, `pandas`, `openpyxl`, `python-dotenv`). |

---

## Struktur Proyek

```text
.
├── .streamlit/
│   └── config.toml        # Tema dan konfigurasi tampilan Streamlit
├── .env                   # Menyimpan GEMINI_API_KEY (jangan di-commit)
├── .env.example           # Contoh template environment variable
├── agent_nlp.py           # Wrapper IndoBERT, orkestrator hybrid, & skema Pydantic
├── app.py                 # Aplikasi utama Streamlit
├── requirements.txt       # Dependensi Python
└── README.md              # Dokumentasi proyek
```

---

## Instalasi & Menjalankan Aplikasi

### 1. Buat & Aktifkan Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Instal Dependensi

```bash
pip install -r requirements.txt
```

### 3. Konfigurasi API Key (Opsional untuk Mode Hybrid)

Isi `GEMINI_API_KEY` di file `.env` (atau masukkan langsung melalui sidebar aplikasi saat berjalan):

```env
GEMINI_API_KEY=masukkan_api_key_gemini_anda
```

> API key Google Gemini dapat dibuat melalui [Google AI Studio](https://aistudio.google.com/apikey). Jika tidak diisi, aplikasi berjalan dalam mode lokal IndoBERT saja.

### 4. Jalankan Aplikasi

```bash
streamlit run app.py
```

Aplikasi akan terbuka secara default di `http://localhost:8501`.

---

## Format Dataset untuk Analisis Batch

Siapkan file `.csv` atau `.xlsx` dengan minimal satu kolom berisi teks ulasan mahasiswa. Contoh struktur:

```csv
ulasan,sentimen_acuan
"Pelayanan administrasi akademik cepat dan petugas ramah.",positif
"Pengurusan surat keterangan aktif memakan waktu terlalu lama.",negatif
"Jadwal perkuliahan sudah diperbarui di portal akademik.",netral
```

- Kolom `sentimen_acuan` bersifat **opsional** (digunakan untuk menghitung persentase kesesuaian prediksi IndoBERT).
- Baris dengan teks ulasan kosong atau bernilai `NaN` akan dilewati secara otomatis saat pemrosesan batch.
