# Dataset Latihan LKS AI 2027 — Tabular Multiclass Classification

## Skenario
Dataset sintetis untuk latihan klasifikasi kualitas produk manufaktur menggunakan Artificial Neural Network (ANN). Ini **bukan dataset resmi lomba**; dataset dibuat untuk meniru jenis tantangan pada kisi-kisi: data tabular, klasifikasi multiclass, preprocessing, evaluasi, dan prediksi untuk GUI.

## File
- `lks_train.csv`: data berlabel untuk eksplorasi, preprocessing, validasi, dan training. Memiliki 1.200 baris dasar + 12 baris duplikat yang sengaja disisipkan.
- `lks_test.csv`: data berlabel terpisah untuk evaluasi akhir. Jangan digunakan untuk menentukan parameter preprocessing atau memilih model berulang kali.
- `lks_predict_unlabeled.csv`: data tanpa target untuk simulasi prediksi pada GUI Tkinter.

## Target
`kelas_kualitas` memiliki tiga kelas:
- `Normal`
- `Perlu_Pemeriksaan`
- `Cacat`

Distribusi kelas sengaja tidak seimbang. Periksa dengan `value_counts()`; jangan mengasumsikan semua kelas memiliki jumlah sama.

## Fitur
| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_sampel` | ID | Identitas sampel. **Jangan digunakan sebagai fitur ANN.** |
| `suhu_mesin_c` | Numerik | Suhu mesin dalam Celsius |
| `tekanan_bar` | Numerik | Tekanan mesin dalam bar |
| `getaran_mm_s` | Numerik | Tingkat getaran mesin |
| `kelembapan_pct` | Numerik | Kelembapan lingkungan |
| `kecepatan_produksi_unit_jam` | Numerik | Kecepatan produksi |
| `usia_mesin_tahun` | Numerik | Usia mesin |
| `hari_sejak_perawatan` | Numerik | Jarak waktu dari perawatan terakhir |
| `skor_kualitas_bahan` | Numerik | Skor kualitas material 0–100 |
| `jenis_bahan` | Kategorikal | Aluminium, Baja, atau Polimer |
| `shift` | Kategorikal | Pagi, Sore, atau Malam |
| `kelas_kualitas` | Target | Kelas yang diprediksi (tidak ada di file unlabeled) |

## Kondisi data yang sengaja ditanam
- Missing values pada beberapa fitur numerik dan kategorikal.
- Outlier pada beberapa fitur numerik.
- Duplikasi persis hanya pada file training.
- Distribusi target tidak seimbang.
- Fitur campuran numerik dan kategorikal.

## Aturan latihan yang disarankan
1. Mulai dari `lks_train.csv` dan pahami struktur datanya.
2. Buang `id_sampel` dari fitur model.
3. Buat validation split secara stratified dari data training. Simpan `lks_test.csv` untuk evaluasi akhir.
4. Fit nilai imputasi, encoder, dan scaler **hanya dari bagian training**; terapkan parameter yang sama ke validation/test/prediction.
5. Jika melakukan oversampling/undersampling, lakukan hanya pada bagian training setelah split. Jangan mengubah validation/test.
6. Bangun ANN multiclass dengan output Softmax dan loss yang sesuai.
7. Evaluasi confusion matrix, accuracy, precision, recall, dan F1-score. Untuk multiclass, laporkan juga macro average agar kelas minoritas tidak tertutupi kelas mayoritas.
8. Simpan urutan kolom, mapping kategori, dan parameter preprocessing untuk dipakai ulang pada GUI.

## Catatan
Data dibuat sintetis dengan relasi fitur-target yang tumpang tindih dan noise. Jadi model tidak diharapkan memperoleh akurasi 100%. Hasil model dapat berbeda tergantung split, preprocessing, arsitektur, dan random seed.
