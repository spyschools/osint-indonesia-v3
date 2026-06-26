# 🇮🇩 OSINT Indonesia V3

> **Open Source Intelligence (OSINT) Tool** untuk melakukan pencarian informasi publik berdasarkan **NIK** dan **Nomor Handphone Indonesia** menggunakan sumber-sumber **OSINT publik**.

> ⚠️ **Disclaimer:** Tools ini **tidak mengambil data dari database ilegal, hasil kebocoran data (leak), maupun database pemerintah**. Seluruh informasi diperoleh dari sumber yang tersedia secara publik (OSINT).

---

## ✨ Fitur

* 🔍 Pencarian berdasarkan **NIK**
* 📱 Pencarian berdasarkan **Nomor HP Indonesia**
* 🌐 Multi-threaded Google Dorking
* 📍 Parsing kode wilayah Indonesia
* 📄 Laporan hasil dalam format **HTML**
* ⚡ Cepat dan ringan
* 🐍 Dibuat menggunakan Python 3

---

## 📂 Struktur Project

```text
osint-indonesia-v3/
│
├── osint_v3.py          # Main scanner
├── kode_wilayah.json    # Database kode wilayah Indonesia
└── README.md
```

---

## 🚀 Instalasi

Clone repository:

```bash
git clone https://github.com/spyschools/osint-indonesia-v3.git
```

Masuk ke folder project:

```bash
cd osint-indonesia-v3
```

Berikan izin eksekusi:

```bash
chmod +x osint_v3.py
```

Install dependensi:

```bash
pip3 install requests beautifulsoup4
```

---

## ▶️ Cara Menjalankan

Contoh penggunaan:

```bash
python3 osint_v3.py 3275124308050003 +6281234567890
```

Atau gunakan format:

```bash
python3 osint_v3.py 32.................. +628..............
```

---

## 📄 Output

Setelah proses selesai, aplikasi akan menghasilkan file:

```text
report_TIMESTAMP.html
```

Buka file tersebut menggunakan browser untuk melihat hasil pencarian.

---

## 📦 Dependencies

* Python 3.x
* requests
* beautifulsoup4

Install:

```bash
pip3 install requests beautifulsoup4
```

---

## ⚠️ Catatan

* Google dapat melakukan **rate-limit** terhadap scraping jika permintaan terlalu banyak.
* Apabila API wilayah mengalami perubahan, generator kode wilayah mungkin tidak dapat mengambil data terbaru.
* Dalam kondisi tersebut, Anda dapat memperbarui atau mengisi file **kode_wilayah.json** secara manual.

---

## 📜 Disclaimer

Project ini dibuat untuk tujuan:

* Edukasi
* Penelitian
* Pengembangan
* Security Awareness
* OSINT (Open Source Intelligence)

Pengguna bertanggung jawab penuh atas penggunaan tools ini.

**Dilarang menggunakan tools ini untuk:**

* Melanggar hukum
* Mengakses data secara ilegal
* Melakukan doxing
* Pelecehan atau intimidasi
* Aktivitas yang merugikan pihak lain

Developer tidak bertanggung jawab atas penyalahgunaan tools ini.

---

## 🤝 Kontribusi

Kontribusi sangat terbuka.

Silakan lakukan:

1. Fork repository
2. Buat branch baru
3. Commit perubahan
4. Push branch
5. Buat Pull Request

---

## ⭐ Dukungan

Jika project ini bermanfaat, jangan lupa berikan **⭐ Star** pada repository GitHub agar project ini terus berkembang.

---

## 📄 Lisensi

Project ini menggunakan lisensi **MIT License**.

Silakan gunakan, modifikasi, dan distribusikan sesuai ketentuan lisensi.

---

<div align="center">

**🇮🇩 Made with ❤️ for Indonesian OSINT Community**

</div>
