# Pembagian Unit Maba

Program untuk membagi mahasiswa baru ITS ke 38 region, masing-masing 10 unit (total 380 unit).

Kalau dikerjakan manual susah, karena beberapa syarat harus terpenuhi sekaligus:

- ukuran tiap unit rata (selisih paling banyak 1 orang)
- tidak ada 2 maba dari departemen yang sama dalam satu unit
- maba Teknik Mesin atau Teknik Material tidak boleh satu unit dengan mentor/kestari dari departemennya sendiri
- maksimal 1 maba FKK per unit
- perbandingan gender dan sebaran fakultas tiap unit sebisa mungkin mirip dengan keseluruhan

Saya yang menulis kodenya.

## Cara kerjanya

1. Baca data maba, data mentor/kestari, dan nama unit.
2. Hitung target tiap unit (jumlah orang, gender, fakultas).
3. Tempatkan maba satu per satu, mulai dari departemen terbesar. Dipilih unit yang paling butuh, dan syarat wajib tidak boleh dilanggar. Unit yang kelebihan orang dirapikan di akhir.
4. Cek ulang hasilnya.
5. Export ke CSV dan Excel, termasuk satu file per region dan file validasi berisi rumus supaya panitia bisa mengedit manual.

Semuanya ada di [pembagian_unit.ipynb](pembagian_unit.ipynb).

## Hasil

Dari data batch pertama:

- 6.959 maba, 40 departemen, semua dapat unit
- 261 unit berisi 18 orang, 119 unit berisi 19 orang
- tidak ada syarat wajib yang dilanggar
- selisih dari target per unit rata-rata 0,38 orang untuk gender dan 2,47 untuk fakultas

## Menjalankan

```powershell
pip install -r requirements.txt
```

```powershell
jupyter notebook pembagian_unit.ipynb
```

Lalu Run All. Hasilnya masuk ke folder `output/`.

## Soal data

Data asli berisi data pribadi, jadi tidak saya upload. Yang ada di `data/sample/` data palsu buat percobaan, angkanya beda dengan hasil di atas. Untuk memakai data sendiri, taruh di `data/raw/` dengan nama file yang sama, lalu ubah `DATA` di notebook.

## Kekurangan

- Pakai greedy, jadi belum tentu pembagian yang paling seimbang.
- Kalau satu departemen lebih dari 380 orang, syaratnya tidak mungkin dipenuhi.
- Aturan khusus (Mesin, Material, FKK) masih ditulis langsung di kode.
- Kalau ada maba susulan, semuanya harus dibagi ulang.
