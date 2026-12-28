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
