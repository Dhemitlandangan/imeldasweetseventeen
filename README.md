# Undangan Sweet Seventeen · Imelda Evelyn Suhendro

Undangan digital bertema *Marionette Circus* untuk smartphone (satu geseran = satu halaman).

## Isi repository
| File | Fungsi |
| --- | --- |
| `index.html` | Undangan untuk tamu. Nama tamu bisa dibawa lewat tautan, misalnya `…/#Budi-Santoso`. |
| `kirim.html` | Alat untuk pemilik: tempel daftar tamu, kirim undangan lewat WhatsApp per tamu, dan lihat siapa yang sudah terkirim. |
| `assets/` | `foto-1.jpg`, `foto-2.jpg`, `lagu.mp3`. Wajib ada agar foto dan lagu tampil. |
| `data/daftar-tamu.xlsx` | Sheet daftar tamu dengan rumus (nomor, tautan, pesan, tombol WhatsApp). |
| `data/daftar-tamu.csv` | Contoh format impor untuk `kirim.html`. |

## Cara online (Vercel atau Netlify)
1. Hubungkan repository ini, lalu Deploy. Tidak perlu pengaturan build.
2. Undangan ada di `https://alamat-anda/`, alat kirim di `https://alamat-anda/kirim.html`.
3. Buka `kirim.html`, buka bagian "Isi pesan & tautan", dan pastikan "Alamat undangan" benar.

## Cara kirim ke tamu
1. Buka `kirim.html`, tempel daftar tamu (Nama lalu Nomor, satu per baris) atau buka file CSV.
2. Tekan **Kirim ke tamu berikutnya**: WhatsApp terbuka dengan pesan dan tautan khusus tamu itu. Tekan kirim di WhatsApp.
3. Tamu otomatis ditandai **Terkirim** beserta jamnya. Ubah ke **Hadir** atau **Tidak hadir** secara manual setelah tamu membalas.
4. Data hanya tersimpan di browser tempat Anda membuka `kirim.html`.

## Catatan
- Aset (foto dan lagu) dan isi undangan bisa diganti dengan mengubah `assets/` dan data `cfg` di `index.html`.
- Halaman diberi `noindex` agar tidak muncul di mesin pencari.
- Lagu adalah milik pihak lain; gunakan sesuai haknya.
