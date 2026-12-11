# Jurnal Harian & Nilai

Aplikasi web satu file untuk administrasi guru: daftar hadir, nilai tugas, jurnal/agenda guru, catatan perilaku, laporan (PDF/Excel), wali kelas, logbook, kokurikuler, dan dokumen surat.

Dikembangkan oleh Tri Pancayana. Versi saat ini: 1.73.

## Cara memakai
Buka alamat GitHub Pages aplikasi ini di browser. Saat pertama dibuka, isi nama guru dan NIP (opsional).

## Data dan privasi
- Data kelas, siswa, nilai, dan catatan **disimpan di browser perangkat masing-masing**, tidak di repositori ini dan tidak dikirim ke server.
- Data terikat pada alamat web dan browser yang dipakai. Berpindah alamat atau perangkat berarti data tidak ikut.
- Buat **cadangan** secara berkala: Pengaturan → Unduh cadangan lengkap. Pulihkan lewat Pengaturan → Pulihkan dari cadangan.
- PIN bawaan perangkat baru adalah `123456`. Segera ganti di Pengaturan → Kunci PIN. PIN hanya penghalang tampilan, bukan enkripsi.

## Catatan teknis
- Ekspor Excel dan PDF memuat pustaka SheetJS, jsPDF, dan pdf.js dari CDN, sehingga memerlukan internet.

## Hak cipta
Hak Cipta (c) 2026 Tri Pancayana. Seluruh hak dilindungi; lihat berkas `LICENSE`.
