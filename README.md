# Kedai Kopi Digital ☕

Laman web rasmi **Kedai Kopi Digital** – Satu halaman pendaratan (landing page) premium yang membolehkan pelanggan melihat menu minuman kopi, memilih pilihan kegemaran, mengira harga tempahan secara dinamik, dan membuat pesanan terus ke WhatsApp perniagaan menggunakan API WhatsApp (`wa.me`).

## 🌟 Ciri-Ciri Utama
- **Reka Bentuk Premium & Responsif**: Menggunakan tema *Cozy Dark* dengan gabungan warna espresso, karamel, dan emas suam yang mesra mata pada semua saiz skrin.
- **Menu Kopi Dinamik**: 
  - **Kopi O** (Panas: RM 2.00 / Sejuk: RM 2.50)
  - **Kopi Latte** (Panas: RM 2.50 / Sejuk: RM 3.00)
- **Borang Pesanan Interaktif**: Pelanggan boleh memasukkan nama, nombor telefon, kaedah penghantaran (Penghantaran atau Ambil Sendiri), dan alamat.
- **Pengiraan Jumlah Dinamik**: Mengira subtotal minuman dan caj penghantaran secara masa nyata (*real-time*).
- **Integrasi API WhatsApp**: Memformat data pesanan secara automatik menjadi mesej WhatsApp yang kemas dan menghantarnya terus ke talian WhatsApp perniagaan.
- **Integrasi Google Maps**: Peta interaktif cawangan fizikal di **Kopie Satu, Kuala Lumpur**.

---

## 🛠️ Struktur Projek
```
kedai-kopiku/
├── index.html        # Fail utama (HTML5, CSS3, JavaScript)
├── README.md         # Dokumentasi projek ini
└── assets/           # Folder imej/media
    ├── hero_coffee.png
    ├── kopi_o.png
    └── kopi_latte.png
```

---

## 🚀 Cara Menjalankan Projek Secara Lokal
Oleh kerana laman web ini dibina menggunakan HTML, CSS, dan JS tulen (Vanilla) dalam satu fail, anda tidak memerlukan pelayan (server) yang rumit untuk membukanya.

1. **Muat turun / Klon** repositori ini ke komputer anda.
2. Dapatkan folder `assets` bersama fail `index.html`.
3. Klik dua kali pada fail `index.html` untuk membukanya dalam mana-mana pelayar web (Google Chrome, Microsoft Edge, Safari, dll).

---

## 🌐 Panduan Menerbitkan ke GitHub Pages
Untuk membolehkan pelanggan mengakses laman web ini secara dalam talian melalui pautan percuma GitHub Pages, ikuti langkah berikut:

### Langkah 1: Hantar Kod ke GitHub
1. Pastikan anda mempunyai akaun GitHub.
2. Log masuk dan cipta satu repositori baru di GitHub (contoh nama repositori: `kedai-kopiku`).
3. Buka terminal atau Command Prompt di folder projek anda dan laksanakan arahan berikut:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Kedai Kopi Digital"
   git branch -M main
   git remote add origin https://github.com/PENGGUNA_GITHUB_ANDA/kedai-kopiku.git
   git push -u origin main
   ```
   *(Gantikan `PENGGUNA_GITHUB_ANDA` dengan nama pengguna GitHub anda).*

### Langkah 2: Aktifkan GitHub Pages
1. Pergi ke halaman repositori anda di GitHub.
2. Klik tab **Settings** di bahagian atas kanan.
3. Di menu sebelah kiri, cari dan klik pada **Pages** (di bawah bahagian *Code and automation*).
4. Di bawah **Build and deployment**:
   - Di bahagian **Source**, pastikan ia dipilih sebagai `Deploy from a branch`.
   - Di bawah **Branch**, pilih branch `main` (atau `master`) dan folder `/ (root)`.
5. Klik **Save**.
6. Tunggu dalam 1 hingga 2 minit, halaman GitHub anda akan siap diterbitkan. Anda akan melihat mesej seperti:
   > *Your site is live at `https://username.github.io/kedai-kopiku/`*

---

## 📞 Maklumat Hubungi Perniagaan
Nombor WhatsApp dan e-mel dalam laman web ini dikonfigurasikan kepada:
- **WhatsApp**: `601111458944`
- **E-mel**: `soirem08@gmail.com`
- **Alamat**: Kopie Satu, No. 12, Jalan Hang Lekir, City Centre, 50000 Kuala Lumpur.
