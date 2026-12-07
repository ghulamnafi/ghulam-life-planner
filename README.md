# Ghulam's Life Planner V1 — Personal Free Edition

Aplikasi pribadi HTML/CSS/JavaScript tanpa npm, server berbayar, akun database, atau API AI. Bahasa antarmuka English sederhana, zona WIB. Data tersimpan di browser (localStorage), bukan cloud.

## 1. Mulai di Windows
1. Extract ZIP ke satu folder (jangan jalankan dari dalam ZIP).
2. Buka `index.html` dengan Chrome/Edge. Jika browser membatasi penyimpanan file lokal, gunakan opsi localhost di bawah.
3. Pilih Settings → Semester setup. Masukkan tanggal mulai dan akhir resmi PPG. PDF bertanggal 8 Desember 2026, tetapi tidak menyebutkan periode kuliah, sehingga tanggal tidak ditebak.
4. Centang Include suggested life routines lalu Load semester. Dashboard membuka tanggal awal semester. Gunakan pemilih tanggal untuk melihat agenda.
5. Edit aktivitas sesuai perjalanan, ibadah, kebutuhan tugas dan istirahat. Edit/Delete pada kegiatan berulang mengubah seluruh seri, bukan satu kejadian.

## 2. Opsi localhost (jika Python sudah tersedia)
Buka terminal di folder aplikasi dan jalankan `python -m http.server 8000` (atau `py -m http.server 8000` pada Windows). Buka http://localhost:8000. Hentikan server dengan Ctrl+C. Tidak perlu menginstal npm. Data pada file lokal, localhost dan website merupakan penyimpanan terpisah; pindahkan dengan backup JSON.

## 3. Google Calendar (gratis, manual)
Settings → Export calendar (.ics). Pada Google Calendar web, buat kalender terpisah bernama Ghulam Life Planner, buka Settings → Import & export → Import, pilih ICS dan kalender tersebut. Periksa jadwal dan pengaturan notifikasi kalender/perangkat; Google dapat mengabaikan alarm ICS. Set reminder default 15 menit jika perlu. Tombol Calendar pada tiap aktivitas membuka event satu kali yang harus disimpan manual. Jangan mengimpor berulang ke kalender yang sama karena berisiko duplikasi. Untuk pembaruan besar, buat kalender baru atau hapus acara lama secara hati-hati sebelum import. Tidak ada sinkronisasi otomatis dua arah.

## 4. ChatGPT
Settings → Copy ChatGPT reminder prompts. Tempel masing-masing perintah ke ChatGPT dan konfirmasikan jadwal jika fitur pengingat tersedia. Pastikan notifikasi aktif. Pengingat tidak membaca data lokal aplikasi. Bagikan ringkasan planner secara manual bila diperlukan. Tidak ada API berbayar.

## 5. Website gratis dan HP
Buat repository publik di GitHub, unggah isi folder aplikasi (bukan backup atau data pribadi). Settings → Pages → Deploy from a branch → main / root. Buka URL Pages yang diberikan GitHub. Di HP, buka URL dengan browser dan gunakan Add to Home Screen jika tersedia. PWA caching memerlukan HTTPS atau localhost; dukungan instalasi bergantung browser. Tidak ada cloud sync; gunakan backup untuk transfer data antarperangkat.

## 6. Privasi dan backup
Settings → Export backup menghasilkan JSON berisi semua data. Simpan pribadi dan jangan upload ke repository. Restore JSON mengganti data lokal setelah konfirmasi. Data tidak dienkripsi oleh aplikasi; jangan gunakan perangkat bersama untuk informasi sensitif. Menghapus data browser dapat menghapus seluruh catatan. Backup rutin dianjurkan.

## 7. Fitur V1
Dashboard, daily/weekly/monthly agenda, tujuh kategori, tambah/edit/hapus aktivitas, pengulangan mingguan, checklist per tanggal, indikator bentrok, tugas 14 hari, recovery view (hanya filter), habit tracker, Pomodoro, notes, pencatatan keuangan IDR, review mingguan, ekspor ICS dan backup JSON, light/dark mode. Jadwal PPG: 13 sesi, 25 jam 50 menit per minggu, ruang 63, berdasarkan Jadwal Perkuliahan Kelas A1.pdf. Rutinitas usulan dapat diedit; tidur disarankan 21.30–04.45 (tidak dibuat sebagai event lintas tengah malam), slot perjalanan dan ibadah bukan waktu terverifikasi. Waktu bebas yang tidak terisi sengaja dibiarkan fleksibel. Deadline resmi belum tersedia.

## 8. Batas V1
Belum ada database online, login, sinkronisasi Google otomatis, pembacaan PDF baru otomatis, AI rescheduling, alarm background bawaan, atau notifikasi ChatGPT yang sudah diaktifkan. V1 menggunakan input manual dan ekspor kalender. Tidak ada biaya layanan wajib. PPG baru bisa dimuat setelah tanggal semester dimasukkan.
