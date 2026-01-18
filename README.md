# EcoEarth

**EcoEarth** adalah aplikasi cerdas berbasis AI untuk mendeteksi dan mengklasifikasikan jenis sampah (Organik, Anorganik, Non-Human/Bukan Sampah) secara realtime menggunakan kamera. Proyek ini bertujuan untuk memudahkan proses pemilahan sampah demi lingkungan yang lebih bersih.

## Fitur Utama

- **Deteksi Realtime**: Menggunakan kamera untuk mengenali sampah secara langsung.
- **Klasifikasi Cerdas**: Membedakan sampah menjadi beberapa kategori:
  - **Organic** (Hijau)
  - **Anorganic** (Kuning)
  - **Non-Trash** (Biru / Lainnya)
- **Dashboard Interaktif**: Menampilkan hasil deteksi melalui antarmuka web yang modern.

## Teknologi yang Digunakan

- **Python**: Bahasa pemrograman utama.
- **YOLOv8** (Ultralytics): Model Deep Learning untuk deteksi objek.
- **Flask**: Web framework untuk antarmuka aplikasi.
- **OpenCV**: Library untuk pemrosesan citra/video.

## Struktur Folder

- `app.py`: Script utama aplikasi Flask.
- `EcoEarth.ipynb`: Notebook Jupyter asli (sumber kode).
- `SmarthBin.ipynb`: Script pengujian deteksi sederhana.
- `best.pt`: Model AI Custom yang sudah dilatih (Prioritas).
- `yolov8n.pt`: Model AI standar (Fallback).
- `templates/` & `static/`: File frontend (HTML/CSS).
- `dataset/`: Data gambar untuk pelatihan.

## Cara Instalasi & Penggunaan

### 1. Clone Repository
```bash
git clone https://github.com/iniaesh/Ecoearth.git
cd Ecoearth
```

### 2. Install Dependencies
Pastikan Python sudah terinstall. Kemudian install library yang dibutuhkan:
```bash
pip install ultralytics flask opencv-python
```

### 3. Konfigurasi Kamera (Opsional)
Secara default, aplikasi akan mencari Webcam bawaan (index 0). Jika Anda ingin menggunakan **IP Webcam** (HP), buka `app.py` dan ubah baris berikut:
```python
IP_CAMERA_URL = 'http://192.168.X.X:8080/video' # Sesuaikan dengan IP HP Anda
```

### 4. Jalankan Aplikasi
Jalankan perintah berikut di terminal:
```bash
python app.py
```
Akses aplikasi melalui browser di: `http://localhost:5005`

### 5. Login
Jika diminta login, silakan sesuaikan logika di `app.py` atau `login.html`. (Defaultnya tombol login akan langsung mengarah ke dashboard).

---
**Catatan**: Jika model `best.pt` tidak ditemukan, aplikasi akan otomatis menggunakan `yolov8n.pt` yang mungkin tidak akurat untuk sampah spesifik.
