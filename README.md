# Segmentasi dan Analisis Pembuluh Darah Retina (DRIVE Dataset)
**Mata Kuliah:** Analisis Data Citra Biomedik (ADCB) — S1 Sains Data, Universitas Sebelas Maret (UNS)

## 👥 Anggota Kelompok 5
* **Nadhifa Sakha Tri Yasmin (Nad)** — NIM: L0224036 (Kelas B)
* **Kayla Maharani Muzaki (Kayo)** — NIM: L0224050 (Kelas B)

---

## 📌 Ringkasan Proyek
Proyek ini mengimplementasikan teknik pengolahan citra digital klasik untuk segmentasi pembuluh darah retina pada dataset DRIVE. Evaluasi dilakukan secara kuantitatif terhadap *ground truth* manual dalam wilayah *Field of View* (FOV) retina.

### Rancangan Tiga Alur Percobaan:
1. **Percobaan A (Baseline):** Kanal Hijau $\rightarrow$ Bottom-Hat ($r=5$) $\rightarrow$ Otsu dalam FOV.
2. **Percobaan B:** Kanal Hijau $\rightarrow$ CLAHE $\rightarrow$ Filter Median $\rightarrow$ Bottom-Hat $\rightarrow$ Otsu dalam FOV.
3. **Percobaan C (Alur Lengkap):** Alur B $\rightarrow$ Morfologi Closing Biner $\rightarrow$ Penghapusan Komponen Kecil.

---

## 📁 Struktur Repositori
```text
retinal-vessel-segmentation/
├── README.md
├── requirements.txt
├── .gitignore
├── segmentasi_retina.ipynb         # Notebook utama proyek
├── datasets retina drive/           # Dataset resmi DRIVE
│   ├── training/
│   │   ├── images/                 # 20 citra fundus training (.tif)
│   │   ├── 1st_manual/             # 20 anotasi ground truth pembuluh (.gif)
│   │   └── mask/                   # 20 mask FOV retina (.gif)
│   └── test/
│       ├── images/                 # 20 citra fundus test (.tif)
│       └── mask/                   # 20 mask FOV test (.gif)
└── hasil/
    ├── gambar/                     # Output visual (fig01_tahapan_21_A.png, overlay, mask)
    └── tabel/                      # Output numerik & manifest CSV
```

---

## 🚀 Cara Menjalankan
1. Pastikan dependensi terpasang:
   ```bash
   pip install -r requirements.txt
   ```
2. Buka dan jalankan Jupyter Notebook:
   ```bash
   jupyter notebook segmentasi_retina.ipynb
   ```
   Atau buka langsung melalui VS Code / Jupyter Lab dan jalankan secara berurutan (*Restart Kernel & Run All*).

---

## 📊 Hasil Akhir Proyek (Evaluasi Internal DRIVE)
* **Audit & Pembagian Data:** 20 pasangan training (`ID 21–40`) dan 20 pasangan test (`ID 01–20`) tervalidasi (`565 × 584` piksel, mask biner `0/255`; tersimpan di `hasil/tabel/manifest_data.csv`). Data training dibagi tetap menjadi **12 pengembangan** dan **8 penilaian** (`seed = 42`, tersimpan di `hasil/tabel/pembagian_data.csv`).
* **Parameter Final Terkunci (`hasil/tabel/parameter_final.csv`):**
  * **Alur A:** Bottom-Hat elips `r = 5` (`11 × 11`) → Otsu dalam FOV.
  * **Alur B:** CLAHE (`clipLimit = 3.0`, `tileGridSize = 8 × 8`) → Median `3 × 3` → Bottom-Hat `r = 5` → Otsu dalam FOV. *(Dilengkapi eksplorasi sensitivitas `clipLimit 1.0–6.0` pada `hasil/tabel/eksplorasi_cliplimit_dev.csv`.)*
  * **Alur C:** Alur B → Closing biner elips `r = 2` (`5 × 5`) → Penghapusan komponen `< 10` piksel (`connectivity = 8`).
* **Ringkasan Metrik pada 8 Citra Penilaian (`hasil/tabel/ringkasan_penilaian.csv`, mean ± std, `ddof = 1`):**
  * **Alur A:** Dice `0,6355 ± 0,0774` | IoU `0,4698 ± 0,0818` | Sensitivity `54,10%` | Specificity `97,95%` | Accuracy `92,32%`
  * **Alur B:** Dice `0,6709 ± 0,0748` | IoU `0,5088 ± 0,0821` | Sensitivity `59,39%` | Specificity `97,54%` | Accuracy `92,67%`
  * **Alur C:** Dice `0,6724 ± 0,0776` | IoU `0,5108 ± 0,0848` | Sensitivity `60,72%` | Specificity `97,18%` | Accuracy `92,51%`
* **Analisis Kesalahan Mendalam (Bagian 15):**
  * Deteksi pembuluh besar sudah mencapai `90,05%` dan pembuluh sedang `81,56%` pada Alur C, namun kapiler tipis ($r \le 1$ px) baru `39,52%`.
  * Seluruh panel visualisasi perbandingan (`perbandingan_AB.png`, `perbandingan_BC.png`, `perbandingan_visual_ABC.png`, `penilaian_visual_ABC.png`, `detail_pembuluh_penilaian.png`, `evaluasi_error_ABC_kasus.png`, `semua_dev_*.png`, `semua_eval_*.png`) dilengkapi kode warna **TP (Hijau), FP (Merah), dan FN (Biru)** terhadap *ground truth*.
