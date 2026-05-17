# Penerjemah Bahasa Jawa - Indonesia

Aplikasi web sederhana untuk menerjemahkan kata dan frase sehari-hari antara Bahasa Jawa dan Bahasa Indonesia.

## Fitur
- Terjemahan dua arah: Indonesia → Jawa dan Jawa → Indonesia
- Memuat 150 kosakata umum dalam kehidupan sehari-hari
- Menghindari kosakata nama hewan, nama hari, dan kata yang sama dalam Bahasa Jawa dan Indonesia
- Dibangun dengan Python dan Flask

## Cara Menjalankan
1. Pastikan Python 3 sudah terpasang.
2. Install dependensi:

```bash
pip install -r requirements.txt
```

3. Jalankan aplikasi:

```bash
python app.py
```

4. Buka browser dan kunjungi:

```text
http://127.0.0.1:5000
```

## Struktur Proyek
- `app.py` : kode utama aplikasi web Flask
- `templates/index.html` : antarmuka pengguna web
- `requirements.txt` : daftar paket Python yang dibutuhkan

## Catatan
Masukkan kata atau frase yang ada pada daftar kosakata untuk menerjemahkan. Jika kosakata tidak ditemukan, tambahkan kata yang sesuai atau gunakan salah satu kata dari daftar.
