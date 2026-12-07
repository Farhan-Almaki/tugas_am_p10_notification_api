# Notification API + Web Admin (Python Flask + MySQL)

Backend REST API dan Web Admin untuk mata kuliah **Aplikasi Mobile — Pertemuan 10**, Nama : **Farhan Al Maki (1124160203)**.
Satu aplikasi Flask yang melayani Web Admin dan aplikasi mobile:

```
 Web Admin (browser) ──fetch + X-API-Key──────────┐
                                                  ▼
                                         Flask  /api/...  ──► MySQL (kampus_notif)
                                                  ▲       └─► FCM ──► HP
 Aplikasi Flutter ──http + Bearer Firebase ID token┘
```

## Fitur & Pembaruan Tugas (Latihan Pertemuan 10)

Selain kerangka dasar API dan Web Admin, proyek ini mencakup pengembangan fitur berikut:
1. **Filter Angkatan pada Halaman Data User (`templates/users.html`):** Menambahkan dropdown filter angkatan (`2022`, `2023`, `2024`, dst.) beserta query parameter `angkatan` pada `GET /api/users`.
2. **Pengiriman Notifikasi Per Prodi (`routes/admin_api.py` & `templates/send.html`):** Mendukung pengiriman notifikasi massal berdasarkan program studi (`target_type: "prodi"`).
3. **Endpoint Riwayat Notifikasi Per User (`GET /api/users/<id>/notifications`):** Mengambil daftar riwayat notifikasi yang pernah diterima oleh user tertentu.
4. **Detail Riwayat Notifikasi User di Web Admin (`templates/users.html`):** Menampilkan tabel riwayat notifikasi user langsung pada halaman/modal detail user.
5. **Dokumentasi Pengujian Postman (`Notification_API_Collection.json`):** Berisi 8 skenario pengujian endpoint admin menggunakan autentikasi `X-API-Key`.

## Struktur Proyek

```
notification_api/
├── app.py                           ← titik masuk: daftar blueprint, error handler JSON
├── config.py                        ← membaca konfigurasi dari .env
├── db.py                            ← koneksi MySQL (PyMySQL) + query_all / query_one / execute
├── auth.py                          ← @require_api_key (web admin) & @require_firebase_user (Flutter)
├── fcm.py                           ← kirim ke FCM HTTP v1 (service account)
├── responses.py                     ← format JSON seragam {success, message, data}
├── routes/
│   ├── admin_api.py                 ← /api/users, /api/devices, /api/notifications, /api/stats
│   ├── mobile_api.py                ← /api/me/... (profil, device, kotak masuk)
│   └── web.py                       ← halaman HTML web admin
├── templates/                       ← send, users, devices, history (data diambil via fetch)
├── static/api.js                    ← fungsi api() untuk memanggil API dari browser
├── screenshots/                     ← dokumentasi pengujian (ss1.png, ss2.png)
├── schema.sql                       ← struktur database
├── seed.sql                         ← data contoh
├── Dockerfile, docker-compose.yml   ← alternatif menjalankan dengan Docker
└── Notification_API_Collection.json ← hasil export koleksi pengujian Postman (8 request)
```

## Menjalankan Secara Lokal

1. **MySQL**: buka Laragon/XAMPP → *Start All*. Import `schema.sql`, lalu `seed.sql` melalui phpMyAdmin/HeidiSQL, atau lewat terminal:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```
2. **Konfigurasi Environment**: salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY` dan kredensial database MySQL.
3. **Service Account Firebase**: tempatkan file `service-account.json` di direktori utama `notification_api/`.
4. **Install & Jalankan Server**:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate        # Windows (Linux/macOS: source venv/bin/activate)
   pip install -r requirements.txt
   python app.py
   ```
5. Buka `http://localhost:5000`, masukkan **API Key** di pojok kanan atas, lalu klik **Simpan**.

## Alternatif: Docker Compose (Tanpa Laragon/XAMPP & venv)

```bash
copy .env.example .env          # Linux/macOS: cp .env.example .env → isi ADMIN_API_KEY
docker compose up --build       # Ctrl+C untuk berhenti
```

| Service | Isi | Akses Lokal |
|---|---|---|
| `db`  | MySQL 8.4 (`schema.sql` + `seed.sql` otomatis di-import saat pertama kali) | `127.0.0.1:3307`, user `root` |
| `api` | Flask `app.py` (API + Web Admin) | `http://localhost:5000` |

## Daftar Endpoint

| Untuk | Header | Endpoint |
|---|---|---|
| Umum | – | `GET /api/health` |
| Web Admin | `X-API-Key` | `GET /api/stats`, `GET/PUT/DELETE /api/users[/<id>]`, `GET /api/users/<id>/notifications`, `GET /api/prodi`, `GET/DELETE /api/devices[/<id>]`, `GET/POST /api/notifications`, `GET /api/notifications/<id>` |
| Aplikasi Mobile | `Authorization: Bearer <Firebase ID token>` | `POST /api/me/login`, `GET/PUT /api/me`, `POST/DELETE /api/me/devices`, `GET /api/me/notifications`, `PATCH /api/me/notifications/<id>/read`, `PATCH /api/me/notifications/read-all` |

## Pengujian Menggunakan Postman

1. Buka aplikasi **Postman** → klik **Import** → pilih file `Notification_API_Collection.json` dari direktori proyek ini.
2. Pada collection **NotificationAPI**, pastikan tab **Authorization** menggunakan tipe **API Key** dengan `Key: X-API-Key` dan `Value` sesuai `ADMIN_API_KEY` di file `.env`.
3. Jalankan ke-8 request pengujian (`Get Stats`, `List Users Filter`, `Detail User`, `Riwayat Notifikasi User`, `Update Data User`, `Kirim Notifikasi Satu User`, `Kirim Notifikasi Per Prodi`, dan `Riwayat Semua Notifikasi`).

> ⚠️ File `.env` dan `service-account.json` berisi kredensial rahasia sehingga sudah dikecualikan melalui `.gitignore` dan tidak diunggah ke repositori ini.

## Dokumentasi Pengujian Notifikasi

| Web Admin (Kirim Notifikasi) | Hasil Notifikasi Masuk |
| :---: | :---: |
| ![Web Admin](screenshots/ss1.png) | ![Hasil Notifikasi Masuk](screenshots/ss2.jpeg) |
| Pengiriman notifikasi dari dashboard web admin ke target pengguna / FCM. | Tampilan notifikasi yang berhasil diterima pada perangkat / aplikasi. |