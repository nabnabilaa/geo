# Dokumentasi Proyek GeoCNIT (Cell Network Intelligence Tool)

## 📌 Ringkasan Proyek
**GeoCNIT** adalah aplikasi berbasis web (Single Page Application) yang berfungsi untuk melakukan pelacakan lokasi dan pemetaan titik koordinat pemancar seluler (Cell Tower/BTS). Aplikasi ini membaca data mentah dari file Excel yang berisi format ID seluler (`510.MNC.LAC.CID`), lalu secara otomatis mencari koordinat (Latitude & Longitude) menggunakan API pihak ketiga (**UnwiredLabs API**).

Aplikasi ini didesain agar berjalan sepenuhnya di sisi klien (browser) tanpa memerlukan server backend/database (kecuali untuk proxy), karena seluruh status data (termasuk cache lokasi yang sudah ditemukan) disimpan secara lokal menggunakan `localStorage`.

---

## 🛠️ Fungsi Utama (Features)
1. **Import Data Excel/CSV**: Menggunakan library `SheetJS`, sistem membedah file Excel yang di-upload pengguna dan mencari kolom yang memuat format Cell ID `510.MNC.LAC.CID`.
2. **Pemetaan Interaktif**: Menampilkan titik koordinat secara langsung di atas peta interaktif (`Leaflet.js` & Google Maps Tile).
3. **Penyelesaian Lokasi via API**: Jika data Excel hanya memiliki Cell ID tanpa koordinat Latitude/Longitude, sistem akan mengirimkan permintaan (request) ke **UnwiredLabs API** untuk menemukan lokasi menara.
4. **Sistem Proxy Pintar**: Karena aplikasi berjalan murni di browser, sering terjadi blokir _Cross-Origin Resource Sharing (CORS)_ dari API eksternal. Aplikasi dilengkapi dengan 3 jalur/strategi proxy untuk membobol blokir ini secara halus.
5. **Caching System**: Hasil pelacakan lokasi yang sukses disimpan ke dalam *Cache Browser* (Local Storage) untuk menghindari pengulangan pemanggilan API yang menghabiskan kuota.
6. **Export Data (Unduh Excel)**: Mengembalikan tabel hasil pemrosesan lengkap dengan titik koordinat dan URL Google Maps dalam format Excel.

---

## 🔄 Alur Sistem (Flowchart)

Berikut adalah visualisasi alur bagaimana data diproses dari mulai upload hingga berhasil dipetakan:

```mermaid
flowchart TD
    A[User] -->|Upload File .xlsx| B(Parsing by SheetJS)
    B --> C{Pengecekan Data Baris}
    
    C -->|Sudah Punya Lat & Long| D[Tandai di Peta warna Biru]
    C -->|Hanya Punya Cell ID| E{Cek Cache Lokal}
    C -->|Format Tidak Dikenal| F[Lewati Data / Invalid]

    E -->|Ada di Cache| G[Tandai di Peta warna Kuning]
    E -->|Tidak Ada di Cache| H[Masukkan ke Antrian Unmapped]

    H -->|Tombol Start Ditekan| I[Request ke UnwiredLabs API]
    
    I -->|Jalur A: AllOrigins Proxy| J{Sukses?}
    I -->|Jalur B: CORS Proxy| J
    I -->|Jalur C: Direct| J

    J -->|Ya| K[Tandai di Peta warna Hijau]
    K --> L[Simpan ke Cache Lokal]
    J -->|Tidak / Token Error| M[Tandai sebagai Gagal]

    L --> N[Proses Selesai]
    M --> N
    D --> N
    G --> N

    N -->|Export Excel| O[Unduh Hasil Lengkap]
```

---

## 🌐 Alur Resolusi Koneksi (API & Proxy)

Karena menembak API eksternal dari Frontend (Javascript murni) seringkali dicekal oleh aturan CORS (Keamanan Browser), maka aplikasi ini menerapkan **Proxy Strategy Fallback**.

Sistem akan melakukan diagnostik koneksi untuk mencari jalur mana yang sedang tidak di-blokir.

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Proxy AllOrigins
    participant Proxy CorsProxy
    participant UnwiredLabs API

    User->>Browser: Masukkan Token API & Klik "Tes Koneksi"
    Browser->>Proxy AllOrigins: Coba Jalur A
    Proxy AllOrigins-->>Browser: Timeout / Error CORS
    Browser->>Proxy CorsProxy: Coba Jalur B
    Proxy CorsProxy->>UnwiredLabs API: Forward Request
    UnwiredLabs API-->>Proxy CorsProxy: JSON Coordinate Data
    Proxy CorsProxy-->>Browser: Sukses (OK)
    Browser->>User: "Koneksi Sukses via Jalur B"
    
    Note over Browser,UnwiredLabs API: Pada saat memproses file Excel, Browser akan langsung memakai Jalur yang terbukti Sukses tadi.
```

---

## 💻 Teknologi yang Digunakan (Tech Stack)

Aplikasi dibangun hanya dengan menggunakan 1 File HTML (Monolith Frontend) untuk kemudahan distribusi, yang menyatukan:

*   **HTML5 & Vanilla JavaScript (ES6)**: Fondasi utama logika program tanpa framework seperti React/Vue.
*   **Tailwind CSS (via CDN)**: Framework styling untuk membuat tampilan Antarmuka (UI) modern, glassmorphism, dan responsive (mendukung mobile).
*   **Leaflet.js**: Library open-source pemetaan interaktif yang sangat ringan.
*   **Google Maps Tile Layer**: Menggunakan layer citra satelit dan jalan raya dari Google Maps untuk ditampilkan ke dalam wadah Leaflet.
*   **SheetJS (xlsx.js)**: Mesin utama untuk membedah dan membuat kembali file berekstensi `.xlsx` murni dari sisi peramban (browser).
*   **Lucide Icons**: Library ikon minimalis (SVG) untuk elemen User Interface.

---

## 🎨 Keterangan Warna Peta (Map Legend)
*   🔵 **Biru (Existing GPS)**: Data sudah membawa nilai Latitude & Longitude dari file Excel awal.
*   🟡 **Kuning (From Cache)**: Koordinat ditarik dari hasil _riwayat pencarian sebelumnya_ (Cache Browser).
*   🟢 **Hijau (Resolved via API)**: Koordinat baru saja berhasil didapatkan dengan memotong saldo kuota API UnwiredLabs.
