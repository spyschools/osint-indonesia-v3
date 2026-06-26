OSINT Indonesia V3

Cek Informasi dari NIK,NO HP Script ini tidak akan ambil data dari database ilegal, tapi hanya dari sumber OSINT publik.

$ git clone https://github.com/spyschools/osint-indonesia-v3.git

$ cd osint-indonesia-v3

$ chmod +x osint_v3.py

$ pip3 install requests beautifulsoup4

$ python3 osint_v3.py 3275124308050003 +6281234567890

Files:
- osint_v3.py         (main scanner with multi-threaded Google dorking)
- kode_wilayah.json   (provinsi/kabupaten/kecamatan full)
- README.md

Install dependensi
$  pip3 install requests beautifulsoup4

Jalankan scanner
$ python3 osint_v3.py 32.................. +628.................

Output:
- report_TIMESTAMP.html (buka di browser)

Notes:
- Google scraping dapat rate-limit; gunakan bijak.
- Jika API wilayah.id berubah, generator bisa gagal; kamu bisa isi kode_wilayah.json manual.
- gunakan tools ini dengan bijak, tools ini hanya untuk pengetesan dan pengembangan

