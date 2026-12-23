# SongNote (md-chordnote)

PWA untuk music director: setlist, catatan MD, dan chord dalam satu layar HP
(40% catatan, 60% chord). Bisa dipakai tanpa internet setelah di-install.

## Fitur
- Banyak setlist (per ibadah/acara): tambah, ganti nama, duplikat, hapus
- Per lagu: judul, nada, link chord, catatan MD, chord + lirik (tempel)
- Progresi angka di dalam `[ ]` otomatis jadi nama chord sesuai nada, misalnya `[1 . 4 5]` di F menjadi `F – Bb C`
- Catatan MD otomatis pas di panel tanpa scroll; chord otomatis pas selebar layar
- Transpose, ukuran huruf, auto-scroll, layar tetap menyala
- Bagikan / Export / Import setlist (file .json atau teks) untuk dikirim ke player
- Tombol Menu ☰ untuk setlist, tambah lagu, export/import, backup, dan info install
- Layar "Install Aplikasi SongNote" muncul saat link dibuka di browser, berisi cara install
  (tombol Install, atau ⋮ di Chrome / Bagikan di Safari) dan penjelasan penyimpanan data
- Mulai dengan setlist kosong; contoh tampilan lagu hanya ditampilkan di UI, tidak disimpan
- Dua bahasa: Indonesia dan English (otomatis dari bahasa HP, bisa diganti di Menu ☰ atau layar install)

## Deploy ke Vercel
1. vercel.com, lalu Add New, Project, lalu pilih repo `md-chordnote`
2. Framework Preset: **Other**, tanpa build command, lalu Deploy
3. Buka alamat `*.vercel.app` di Chrome HP, lalu menu ⋮ dan pilih **Install app**

## Update app
Ubah file lalu naikkan `VERSI` di `sw.js` (misalnya `mdcn-v2.0.1`) supaya HP mengambil versi baru.
## Data
Setlist tersimpan di HP masing-masing (localStorage browser), tidak ada server atau database.
Pemakai lain tidak bisa melihat atau menimpa setlist orang lain. Data tidak hilang saat app di-update,
tapi hilang bila app di-uninstall atau data browser dihapus, jadi sarankan Backup lewat Menu.
