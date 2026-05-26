readme_content: |
  # Instagram Follower Unfollower Checker

  Alat command-line berbasis Python untuk menganalisis akun Instagram dan mendeteksi pengguna yang tidak melakukan follow back. Script ini mengambil data langsung dari API Instagram secara real-time menggunakan library instaloader, tanpa memerlukan unduhan file JSON manual.

  Repository: https://github.com/gagaltotal/checker-instagram-follower

  ## Fitur Utama

  - Direct API Fetching: Mengambil data followers dan following secara langsung dari server Instagram.
  - Penyimpanan Kredensial Aman: Mendukung tiga metode penyimpanan password (File .env, System Keyring, atau Input Interaktif).
  - Caching System: Menyimpan data sementara secara lokal (selama 2 jam) untuk mempercepat proses pengecekan ulang dan menghemat bandwidth.
  - Resume Support: Jika koneksi terputus atau terkena rate limit, data yang sudah berhasil diambil akan tersimpan dan bisa dilanjutkan.
  - Export Data: Hasil analisis dapat diekspor ke format file JSON untuk keperluan dokumentasi atau audit.

  ## Prasyarat

  - Python 3.7 atau lebih tinggi
  - Akun Instagram aktif
  - Koneksi internet yang stabil

  ## Instalasi

  1. Clone repository ini:
     ```bash
     git clone https://github.com/gagaltotal/checker-instagram-follower.git
     cd checker-instagram-follower
     ```

  2. Buat dan aktifkan virtual environment (opsional, namun sangat direkomendasikan):
     ```bash
     python -m venv venv
     source venv/bin/activate  # Untuk Linux/Mac
     ```

  3. Install dependensi yang diperlukan:
     ```bash
     pip install instaloader python-dotenv keyring
     ```

  ## Cara Penggunaan

  ![Screen Capture](https://raw.githubusercontent.com/gagaltotal/checker-instagram-follower/refs/heads/main/Screenshot%20from%202026-05-26%2015-03-57.png)

  ### Mode Interaktif (Dasar)
  Jalankan script tanpa argumen tambahan. Anda akan diminta untuk memasukkan kredensial dan memilih metode penyimpanan.
  ```bash
  python checker.py