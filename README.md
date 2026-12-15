# KriptoLab UPB — Aplikasi Pembelajaran Kriptografi Klasik & Hibrida

Aplikasi web interaktif untuk mempelajari, mensimulasikan, dan memvisualisasikan perhitungan algoritma kriptografi klasik serta skema super-enkripsi hibrida secara *real-time*.

> **Proyek:** Rancang Bangun Aplikasi Pembelajaran Kriptografi Menggunakan Metode Caesar Cipher, Columnar Transposition, dan Rail Fence Cipher  
> **Penyusun:** Uswatun Hasanah (NIM: `312410163`)  
> **Program Studi:** Teknik Informatika, Fakultas Teknik — Universitas Pelita Bangsa  
> **Konteks:** Tugas Mandiri Mata Kuliah Kriptografi (2026)

---

## Fitur Utama

### 1. Metode Kriptografi & Visualisasi Langkah
- **Caesar Cipher (Substitusi)**
  - Mendukung kunci pergeseran `K` dari `1` hingga `25` (default `K = 3`).
  - Rumus Enkripsi: `Cᵢ = (Pᵢ + K) mod 26`
  - Rumus Dekripsi: `Pᵢ = (Cᵢ - K) mod 26`
  - Menampilkan tabel pembuktian matematis per karakter (indeks, karakter asal, nilai `0–25`, operasi modulo 26, nilai baru, dan karakter hasil).
- **Columnar Transposition Cipher (Transposisi Matriks)**
  - Menggunakan kata kunci kolom (*keyword*, default `PELITA`) untuk menentukan urutan pembacaan kolom berdasarkan abjad.
  - Otomatis mengisi sel matriks yang kosong dengan karakter padding `X`.
  - Menampilkan visualisasi matriks baris × kolom lengkap dengan peringkat urutan kolom dan alur pembacaannya.
- **Rail Fence Cipher (Transposisi Zig-Zag)**
  - Mendukung parameter jumlah rel `R` mulai dari `2` hingga `15` (default `2` rel).
  - Menampilkan grid pola zig-zag per rel beserta hasil penggabungan horizontal tiap rel.
- **Skema Integrasi Hibrida (Super-Enkripsi Ganda)**
  - Menggabungkan *Confusion* (Caesar Cipher) dan *Diffusion* (Transposisi) dengan dua pilihan kombinasi:
    - **Caesar Cipher + Rail Fence Cipher**
    - **Caesar Cipher + Columnar Transposition**
  - **Enkripsi:** `Plaintext → [Caesar Cipher] → [Transposisi] → Ciphertext`
  - **Dekripsi:** `Ciphertext → [Dekripsi Transposisi] → [Dekripsi Caesar] → Plaintext`
  - Menampilkan diagram alur 3 tahap (*Input Awal*, *Ciphertext Intermediate*, dan *Output Akhir*).

### 2. Utilitas Antarmuka Interaktif
- **Perhitungan Real-Time:** Hasil enkripsi/dekripsi dan visualisasi langsung diperbarui saat teks atau parameter kunci diubah.
- **Mode Enkripsi & Dekripsi + Uji Balik:** Tersedia tombol **Balikkan Uji Coba** untuk memindahkan output kembali ke input dan membalik mode operasi secara instan.
- **Uji Data Proposal (`"KRIPTO"`):** Tombol cepat untuk memuat data simulasi standar proposal (`Plaintext: KRIPTO`, `K = 3`, `R = 2`, `Keyword = PELITA`).
- **Sanitasi Teks Klasik:** Opsi filter karakter agar hanya memproses huruf alfabet `A–Z` (dapat diaktifkan/nonaktifkan).
- **Salin Hasil & Notifikasi Toast:** Tombol salin cepat hasil ke *clipboard*.
- **Analisis Teknis & Info Proposal:** Kartu ringkasan rumus, kelebihan, dan batasan setiap metode serta modal informasi proyek.
- **Tema Terang & Gelap (Light/Dark Mode):** Mendukung deteksi otomatis preferensi sistem dan tombol ganti tema manual.

---

## Struktur Proyek

```text
.
├── aplikasi_pembelajaran_kriptografi_klasik_uswatun_hasanah.html   # Aplikasi web single-file (HTML, Tailwind CSS, JS)
└── README.md                                                       # Dokumentasi proyek
```

---

## Teknologi yang Digunakan

- **HTML5 & Vanilla JavaScript** — Logika algoritma kriptografi, manajemen state, dan renderer visualisasi DOM.
- **Tailwind CSS (CDN)** — Tata letak responsif dan dukungan *dark mode*.
- **Lucide Icons (CDN)** — Ikon antarmuka.
- **Google Fonts (CDN)** — Tipografi `Inter` dan `JetBrains Mono`.

---

## Cara Menjalankan

Karena aplikasi dibangun dalam satu berkas HTML mandiri (*single-file web app*), Anda tidak memerlukan proses *build* atau instalasi dependensi apa pun:

1. **Buka langsung di browser:**  
   Klik dua kali file `aplikasi_pembelajaran_kriptografi_klasik_uswatun_hasanah.html` atau buka melalui browser modern (Chrome, Firefox, Edge, Safari).

2. **Atau jalankan via server lokal (opsional):**
   ```bash
   python3 -m http.server 8000
   ```
   Lalu akses `http://localhost:8000/aplikasi_pembelajaran_kriptografi_klasik_uswatun_hasanah.html` di browser.

> **Catatan:** Pastikan perangkat terhubung ke internet saat membuka aplikasi agar aset CDN (Tailwind CSS, Lucide Icons, dan Google Fonts) dapat dimuat dengan sempurna.

---

## Contoh Uji Simulasi Proposal

Dengan menekan tombol **Uji Data Proposal ("KRIPTO")**:
- **Plaintext:** `KRIPTO`
- **Caesar Cipher (`K = 3`):** menghasilkan `NULSWR`
- **Rail Fence (`2 Rel`):**
  - Input `KRIPTO` → Rel 1: `KIT`, Rel 2: `RPO` → `KITRPO`
- **Hibrida (Caesar `K = 3` + Rail Fence `2 Rel`):**
  - Input `KRIPTO` → Intermediate (Caesar): `NULSWR` → Output Akhir (Rail Fence): `NLWUSR`
