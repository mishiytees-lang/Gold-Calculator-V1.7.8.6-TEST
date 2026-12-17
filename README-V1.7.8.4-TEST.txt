GOLD CALCULATOR V1.7.8.4 TEST

Asas: V1.7.8.3 TEST.

Perubahan dalam versi ini:
- Input gambar Belian Fizikal tidak lagi memaksa mod kamera (atribut capture dibuang).
- Input gambar Surat Pajak umum tidak lagi memaksa mod kamera.
- Input gambar bagi setiap tiket Surat Pajak tidak lagi memaksa mod kamera.
- Pemilihan berbilang gambar dikekalkan.
- Pada iPhone, pemilih fail iOS sepatutnya menawarkan sumber yang disokong peranti seperti Photo Library, Take Photo dan Browse. Pilihan sebenar bergantung pada versi iOS dan browser.
- Gambar transaksi kekal disimpan melalui storan IndexedDB sedia ada dan disertakan dalam backup.
- Cache service worker dinaik taraf kepada V1.7.8.4 untuk mengelakkan fail lama digunakan.

Skop yang TIDAK diubah:
- Tiada OCR auto-fill dibina dalam versi ini. OCR sedia ada masih sekadar paparan teks percubaan.
- Tiada perubahan formula kiraan Surat Pajak, tarikh tebus manual, atau struktur barang.
- Tiada perubahan Database Pelanggan atau fungsi lain.

Ujian automatik: semakan struktur input, JavaScript syntax dan integriti ZIP.
Ujian sebenar pada iPhone perlu dibuat oleh pengguna selepas deploy GitHub Pages.
