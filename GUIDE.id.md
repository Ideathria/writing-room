# Writing Room — Panduan pengguna

Writing Room dikembangkan berdasarkan proses penyuntingan nyata seorang penulis fiksi panjang. Ruang ini menyatukan cerita, catatan riset, usulan revisi, dan riwayat versi, sementara keputusan akhir tetap berada di tangan penulis.

## Memulai

Instal Node.js 22.13 atau versi yang lebih baru, ekstrak paket kode sumber, jalankan `npm start` di folder tersebut, lalu buka `http://127.0.0.1:8787`. Buat sebuah karya.

## Bekerja dengan asisten (contoh fiktif)

1. Pilih sebuah karya. Lompat ke pembaruan terbaru dan baca bab yang telah direvisi dalam konteks ceritanya.
2. Sampaikan secara lisan atau tertulis kepada asisten AI tepercaya: “Bab 3, paragraf 12: sang kapten baru mengenal anak itu selama satu hari. Buat reaksinya lebih terkendali.”
3. Asisten hanya mengusulkan perubahan tersebut. Integrasi peninjauan lokal tepercaya yang dikonfigurasi secara terpisah dapat mengirim usulan untuk menunggu persetujuan. Jika tidak ada integrasi tersebut, salin usulan secara manual dan gunakan catatan untuk melacaknya.
4. Baca versi terbaru teks di posisi aslinya. Jika perlu, tampilkan teks lama untuk membandingkan dan beri anotasi pada bagian yang masih perlu diperbaiki. Setujui setiap paragraf usulan secara terpisah dengan tanda centang; biarkan yang lain menunggu persetujuan.
5. Tunggu hingga proses penyimpanan selesai. Saat kembali, lompat ke pembaruan terbaru atau beralih ke karya lain. Draf, catatan, dan versi masing-masing karya tetap terpisah.

Versi publik tidak menyertakan Dot, AI bawaan, pengenalan suara, atau sinkronisasi antarperangkat. Basis data bawaan disimpan secara lokal di `data/writing-room.sqlite`. Hentikan aplikasi sebelum mencadangkan seluruh folder `data`. Jangan pernah mengekspos basis data tersebut. Kirim pertanyaan dan laporan bug ke [Issues](https://github.com/yszwf69rmc-blip/writing-room/issues) tanpa menyertakan informasi pribadi.

## Tema tampilan

Tersedia tujuh tema (yang terakhir adalah bawaan):

- Retro Jepang
- Ungu dan Kuning
- Penemuan Cahaya Belakang
- Hitam, Putih, dan Abu-abu
- Hitam dan Abu Tengah Malam
- Macaron
- **Halaman Angin**

Tema yang pernah dipilih tetap digunakan jika masih tersedia. Tema yang dihapus beralih ke Halaman Angin. Naskah, catatan, versi, dan preferensi lain tidak berubah.

## Lebar baca desktop

Ruang kerja desktop meluas mengikuti jendela. Bilah baca menawarkan Lebar (bawaan) atau Nyaman; preferensi disimpan per karya. Tata letak seluler tidak berubah.

## v0.3: pengaturan awal, tokoh, dan impor naskah

- Saat pertama kali dibuka, pilih bahasa, periksa folder data lokal, lalu buat atau impor karya. Pengguna yang sudah memiliki karya langsung masuk ke daftar karya. Cloud belum terhubung dan belum ada sinkronisasi atau login eksternal. Tutup aplikasi secara normal sebelum menyalin seluruh folder data sebagai cadangan manual; jangan gunakan satu database aktif di beberapa komputer.
- Tab Tokoh berada di samping Naskah dan Catatan. Setiap karya menyimpan nama, profil, dan catatan hingga 200 tokoh secara terpisah. Pilih JPG/PNG/WebP (maksimal 8 MB dan 12 megapiksel); hanya thumbnail JPEG lokal (sisi terpanjang 512 px, maksimal 350 KiB) yang disimpan. Ganti atau hapus thumbnail; gambar asli tidak disimpan.
- Di daftar karya, pilih Impor karya yang sudah ada lalu unggah TXT/Markdown UTF-8 (maksimal 800 KB) atau tempel teks. Teks asli dan hasil penataan masing-masing dibatasi 200.000 unit kode UTF-16. Tinjau seluruh naskah dan rincian bab; pertahankan pemisah baris kosong atau buat satu paragraf per baris tidak kosong. Judul bab baru tidak dibuat. Konfirmasi untuk membuat karya baru; teks asli diarsipkan terpisah dan bisa diunduh. Pembatalan sebelum konfirmasi tidak menyimpan atau menimpa karya yang ada.
- Klik ikon pensil di samping paragraf draf untuk menyunting langsung, atau tambahkan paragraf dari akhir bab. Simpan atau batalkan. Versi kerja sebelumnya otomatis disimpan; tinjauan tertunda dan konflik versi mencegah penimpaan serta mempertahankan teks yang dimasukkan.
- Gunakan tombol panah saat fokus berada di tab; Alt+1/2/3 beralih ke Naskah/Catatan/Tokoh. Space/Shift+Space menggulir ke bawah/atas saat membaca, tanpa mengganggu kolom masukan, IME, atau dialog. Header menampilkan waktu lokal perangkat dalam format 24 jam.

## Instalasi Windows

[ZIP instalasi daring](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip) · [ZIP luring x64](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip)

Ekstrak ZIP dan klik ganda `Install.cmd`. Paket luring mencakup runtime resmi; versi daring meminta persetujuan sebelum mengunduhnya jika belum tersedia. Ini pratinjau berbasis ZIP, bukan EXE/MSI bertanda tangan; pemasangan langsung pada Windows masih perlu divalidasi.
