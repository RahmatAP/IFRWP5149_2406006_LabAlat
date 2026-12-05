Hasil Penyusunan Sequence Diagram Pertemuan 7

Sequence diagram yang dihasilkan pada pertemuan ini adalah:

| No. | ID Use Case | Nama Use Case | Fokus Pemeriksaan |
|---|---|---|---|
| 1 | LAB-UC03 | Ajukan Peminjaman | Fragmen ref untuk include LAB-UC04, fragmen alt, dan fragmen opt untuk extend LAB-UC05. |
| 2 | LAB-UC11 | Catat Pengembalian Peralatan | Fragmen ref LAB-UC12, `catatPengembalian()`, dan perubahan status peminjaman menjadi Selesai. |
| 3 | LAB-UC06 | Proses Keputusan Peminjaman | Fragmen alt keputusan Disetujui atau Ditolak dengan `prosesKeputusan()`. |
| 4 | SIA-UC08 dan SIA-UC09 | Input Nilai Mata Kuliah sampai Lihat KHS | Pengesahan sebelum `publikasikan()` dan KHS sebagai pesan hasil. |

Hasil Pemeriksaan dan Perbaikan

| No. | Temuan | Perbaikan yang Diperlukan | Alasan |
|---|---|---|---|
| 1 | Nama lifeline pada draft sequence peminjaman ditulis dengan huruf kecil dan sebagian tanpa titik dua. | Tulis nama objek persis sama dengan nama class, yaitu :Sistem Peminjaman, :Peminjaman, dan :Peralatan, serta aktor Peminjam tanpa titik dua. | Objek harus tertelusur ke kandidat class, sedangkan lifeline aktor tidak memakai titik dua. |
| 2 | Fragmen ref pada draft hanya berlabel Ref dan tidak menyebut use case yang disertakan. | Tuliskan Periksa Ketersediaan (LAB-UC04) di dalam bingkai ref. | Relasi include digambar sebagai fragmen ref dengan nama use case yang disertakan. |
| 3 | Draft belum memiliki pesan balasan. | Tambahkan pesan balasan putus-putus berpanah terbuka untuk status tersedia dan nomor pengajuan. | Pesan balasan digambar pada titik hasil benar-benar tersedia. |
| 4 | Pesan penyimpanan pengajuan belum menyebut method. | Tulis ajukan() beserta status Menunggu Keputusan pada label pesan. | Method pada label harus ada pada class tujuan, yaitu Peminjaman. |
| 5 | Pada operand pengajuan tidak ditemukan di LAB-UC06, alur di bawah fragmen tetap berlanjut ke langkah memilih pengajuan. | Tambahkan keterangan bahwa proses keputusan tidak dilanjutkan pada label pesan operand tersebut. | Pada keadaan itu status pengajuan tidak berubah dan keputusan tidak dapat ditetapkan. |
| 6 | Operand [petugas menolak] pada LAB-UC06 belum menyebut method. | Gunakan prosesKeputusan() dengan label status Ditolak, lalu cocokkan dengan berkas pembanding. | Jobsheet tidak menyebut method untuk operand ini, sehingga perlu dikonfirmasi. |
| 7 | KHS pada sequence SIA dapat tergoda digambar sebagai lifeline. | Tampilkan KHS sebagai pesan hasil dari :Sistem Hasil Studi kepada Mahasiswa. | KHS adalah dokumen keluaran hasil baca atas data nilai, bukan class domain. |
| 8 | Nilai harus tersimpan dengan status belum dipublikasikan sebelum dapat dipublikasikan. | Urutkan inputNilai(), pengesahan Admin Akademik, lalu publikasikan() pada :Nilai Mata Kuliah. | Urutan mengikuti activity SIA Pertemuan 6 dan aturan khusus tugas. |
| 9 | Method selain tujuh method pada jobsheet belum dapat diverifikasi karena diagram class pendamping tidak tersedia. | Cocokkan label pesan dengan kompartemen method kandidat class begitu diagram class tersedia. | Method yang tidak ada pada class tujuan melanggar Indikator 6.3. |