# 📺 Portofolio Analisis Data: TV Series Global

> **Proyek Data Analysis** — Mengeksplorasi dataset **50.000 serial TV** untuk mengungkap pola rating, genre, durasi episode, daya tarik bintang, dan tema cerita yang membentuk industri hiburan televisi.

---

## 📖 Latar Belakang

Industri serial TV mengalami transformasi besar-besaran dalam dua dekade terakhir. Dari era TV kabel yang didominasi slot jadwal tetap, kini hadir era **streaming** dengan ratusan platform seperti Netflix, Amazon Prime, Disney+, dan HBO Max yang berlomba memproduksi konten original berkualitas tinggi.

Namun pertanyaan mendasar tetap relevan:

- Apa yang membuat sebuah serial TV **sukses** dan **dicintai penonton**?
- Faktor apa saja dari durasi, genre, pemeran, hingga tema cerita yang **paling berpengaruh** terhadap rating tinggi?

Proyek ini menganalisis dataset `TV Series.csv` berisi **50.000 entri serial TV** dengan atribut:  
`Series Title`, `Release Year`, `Runtime`, `Genre`, `Rating`, `Cast`, dan `Synopsis` untuk menjawab pertanyaan-pertanyaan tersebut secara berbasis data (_data-driven_).

---

## 🎯 Objektif Analisis

| #   | Topik                                            | Jenis Analisis             |
| --- | ------------------------------------------------ | -------------------------- |
| 1   | Hubungan Durasi Episode dan Kepuasan Penonton    | Deskriptif & Diagnostik    |
| 2   | Performa & Kualitas Berdasarkan Genre            | Deskriptif                 |
| 3   | Tren Kualitas Serial TV dari Tahun ke Tahun      | Diagnostik                 |
| 4   | Pengaruh Daya Tarik Bintang (_Star Power_)       | Deskriptif (Preskriptif)   |
| 5   | Analisis Tema Cerita pada Serial Tersukses (NLP) | Diagnostik (Analisis Teks) |
| 6   | Distribusi Rating Keseluruhan                    | Deskriptif                 |
| 7   | Serial TV Rating Tertinggi Sepanjang Masa        | Deskriptif                 |

---

## 📋 Langkah-Langkah Analisis

### 1. Pemuatan Data & Pra-Pemrosesan

- Dataset dimuat dari `Data/TV Series.csv` (50.000 baris × 7 kolom).
- Nilai `****` (missing) diganti dengan `NaN`.
- Kolom `Rating` dikonversi ke tipe numerik.
- Kolom `Runtime` diekstrak angka menit (mis: `"60 min"` → `60`).
- Kolom `Release Year` diekstrak tahun mulai tayang dari format `(2022– )` atau `(2018–2022)`.
- Baris dengan `Rating` atau `Genre` kosong dihapus, menghasilkan **48.762 baris** siap analisis.

### 2. Eksplorasi & Statistik Deskriptif

- Statistik dasar (`mean`, `median`, `std`, `min`, `max`) dihitung untuk kolom `Rating`, `Runtime`, dan `Start_Year`.
- Hasil: Rata-rata rating **7.84**, median **8.00**, rentang rating **1.0 – 9.7**.

### 3. Visualisasi & Analisis Mendalam

- Setiap topik analisis dilengkapi **visualisasi** (scatter plot, bar chart, box plot, violin plot, heatmap, dll).
- Semua visualisasi disimpan di folder `Visualization/` sebagai file `.png`.
- Insight dan kesimpulan dituliskan secara detail berdasarkan temuan data.

---

## 📊 Hasil Analisis & Visualisasi

### 🔹 Distribusi Rating Keseluruhan

> Gambaran umum distribusi rating seluruh serial TV dalam dataset.

![Distribusi Rating Serial TV](Visualization/Gambaran%20Umum%20Distribusi%20Rating%20Serial%20TV.png)

**Temuan Utama:**

- Distribusi bersifat **left-skewed** (condong ke kiri) mayoritas serial berada di kisaran rating **7.0–8.5**.
- Puncak distribusi ada di sekitar **7.5–8.0**, yang menjadi _baseline_ kualitas industri.
- Era **2010-an** adalah era paling kompetitif dengan persebaran rating paling lebar, mengindikasikan boom produksi konten streaming.

---

### 🔹 Analisis 1 — Hubungan Durasi Episode dan Kepuasan Penonton

> **Pertanyaan:** _Apakah terdapat korelasi antara durasi tayang (runtime) per episode dengan tingginya skor rating?_

![Runtime vs Rating](Visualization/Hubungan%20Durasi%20Episode%20vs%20Rating%20Penonton.png)

**Temuan Utama:**

- **Korelasi lemah positif**: durasi bukan faktor penentu utama kepuasan penonton.
- **"Sweet spot" ada di 45–65 menit** (format drama): rata-rata rating tertinggi diperoleh oleh serial dengan durasi episode dalam rentang ini.
- Anime/sitkom pendek (≤25 menit) tetap kompetitif berkat model _binge-watching_.
- **Rekomendasi:** Fokus pada kualitas narasi dan karakter, bukan sekadar menambah durasi.

---

### 🔹 Analisis 2 — Performa & Kualitas Berdasarkan Genre

> **Pertanyaan:** _Kombinasi Genre serial TV apa yang secara konsisten menghasilkan rata-rata rating tertinggi?_

![Genre vs Rating](Visualization/Performa%20Kualitas%20Berdasarkan%20Genre.png)

![Violin Plot Genre](<Visualization/Distribusi%20Rating%20per%20Genre%20Terpopuler%20(Violin%20Plot).png>)

**Temuan Utama:**

- Genre **niche** (Animation, History, Biography, War) mendominasi rating tertinggi, audiens genre ini sangat selektif dan setia.
- **Drama** memiliki volume produksi terbanyak, namun rata-rata rating lebih bervariasi (_volume tinggi ≠ kualitas terjamin_).
- **Crime + Mystery** = kombinasi paling konsisten menghasilkan serial berkaliber tinggi.
- **Reality-TV dan Game-Show** secara konsisten berada di rating terendah.
- **Rekomendasi:** Genre Animation berkualitas dan Crime-Mystery adalah taruhan paling aman untuk meraih rating tinggi.

---

### 🔹 Analisis 3 — Tren Kualitas Serial TV dari Tahun ke Tahun

> **Pertanyaan:** _Bagaimana tren pergeseran kualitas dan durasi serial TV sebelum vs sesudah era streaming (2010)?_

![Tren Kualitas](Visualization/Tren%20Kualitas%20Serial%20TV%20dari%20Waktu%20ke%20Waktu.png)

![Pre vs Post 2010](Visualization/Perbandingan%20Distribusi%20Rating%20&%20Distribusi%20Durasi%20Episode.png)

**Temuan Utama:**

- **Era Streaming (Post-2010):** Volume produksi meroket, namun persentase serial berkualitas tinggi (≥8.0) tetap stabil bahkan cenderung naik.
- **Golden Age of Television (2000–2010):** Melahirkan masterpiece (_The Wire, Breaking Bad, The Sopranos, The Office_) yang menetapkan standar tertinggi.
- Di era streaming, format durasi episode lebih **beragam** dari 7 menit hingga 80 menit per episode, berbeda dengan TV tradisional yang terikat slot iklan 30/60 menit.
- Kualitas rating Post-2010 **lebih bervariasi** (ada yang sangat bagus dan sangat buruk), mencerminkan risiko kreatif yang lebih besar.

---

### 🔹 Analisis 4 — Pengaruh Daya Tarik Bintang (_Star Power_)

> **Pertanyaan:** _Siapakah 10 aktor/aktris yang paling sering muncul dalam serial TV rating tinggi (≥8.0)?_

![Star Power](<Visualization/Daya%20Tarik%20Bintang%20(Star%20Power)%20di%20Serial%20Berkualitas.png>)

**Temuan Utama:**

- Aktor yang **berulang kali muncul** di serial rating ≥8.0 terbukti memiliki selektivitas tinggi dalam memilih peran mereka adalah sinyal _"jaminan mutu"_.
- Aktor yang berada di kuadran **kanan atas** scatter plot (frekuensi tinggi + rating rata-rata tinggi) adalah mereka yang paling berdampak (_Star Power_ sejati).
- Beberapa nama di daftar teratas adalah _voice actor_ anime/dub yang produktif, mencerminkan dominasi anime berkualitas tinggi.
- **Rekomendasi Tim Casting:** Memprioritaskan aktor dari daftar ini dapat meningkatkan probabilitas penerimaan penonton.

---

### 🔹 Analisis 5 — Tema Cerita pada Serial Tersukses (Analisis Teks NLP)

> **Pertanyaan:** _Kata kunci atau tema cerita apa yang paling dominan pada serial TV rating tertinggi (≥8.5)?_

![Tema Cerita NLP](Visualization/Tema%20Cerita%20Dominan%20pada%20Serial%20TV%20Berkualitas%20Tinggi.png)

**Temuan Utama:**

- Tema **"family"** dan **"friends"** mendominasi sinopsis serial berkualitas tinggi **koneksi emosional antar karakter** adalah inti serial yang dicintai penonton.
- Kata seperti _young, discover, struggle, journey_ mengindikasikan bahwa narasi _character arc_ yang kuat sangat disukai.
- Elemen **misteri dan bahaya** (_murder, crime, investigate, secret_) muncul dengan dominance score tinggi, memperkuat temuan Analisis 2.
- **Rekomendasi untuk Penulis Naskah:** Protagonis yang _relatable_ + konflik keluarga/relasi yang kuat + lapisan misteri/bahaya = formula terbukti di semua era.

---

### 🔹 Serial TV Rating Tertinggi Sepanjang Masa

> Peringkat 25 serial TV dengan rating tertinggi dalam dataset.

![Top 25 Serial](Visualization/Top%2025%20Serial%20TV%20Rating%20Tertinggi%20Sepanjang%20Masa.png)

---

## 📝 Ringkasan Eksekutif

| #     | Topik             | Temuan Kunci                                                                 |
| ----- | ----------------- | ---------------------------------------------------------------------------- |
| **1** | Runtime vs Rating | Korelasi lemah; durasi bukan penentu utama; "sweet spot" 45–65 menit         |
| **2** | Genre vs Rating   | Animation niche & Crime-Mystery paling konsisten; Reality-TV terendah        |
| **3** | Tren per Tahun    | "Golden Age" 2000–2010; era streaming = volume naik tapi kualitas bervariasi |
| **4** | Star Power        | Aktor selektif dengan portofolio >3 serial rating ≥8 = aset casting berharga |
| **5** | Analisis Teks     | Tema family, relasi, misteri = formula universal serial sukses               |

---

## 📁 Struktur Repositori

```
TV-Series-Analysis/
│
├── README.md                    # Dokumentasi proyek (file ini)
├── analytic.ipynb               # Notebook analisis lengkap (kode + visualisasi + insight)
│
├── Data/
│   └── TV Series.csv            # Dataset utama (50.000 entri serial TV)
│
└── Visualization/
    ├── Gambaran Umum Distribusi Rating Serial TV.png
    ├── Hubungan Durasi Episode vs Rating Penonton.png
    ├── Performa Kualitas Berdasarkan Genre.png
    ├── Distribusi Rating per Genre Terpopuler (Violin Plot).png
    ├── Tren Kualitas Serial TV dari Waktu ke Waktu.png
    ├── Perbandingan Distribusi Rating & Distribusi Durasi Episode.png
    ├── Daya Tarik Bintang (Star Power) di Serial Berkualitas.png
    ├── Tema Cerita Dominan pada Serial TV Berkualitas Tinggi.png
    └── Top 25 Serial TV Rating Tertinggi Sepanjang Masa.png
```

---

## 🔧 Stack Teknologi

| Komponen           | Teknologi                                                  |
| ------------------ | ---------------------------------------------------------- |
| Bahasa Pemrograman | Python 3                                                   |
| Manipulasi Data    | `pandas`, `numpy`                                          |
| Visualisasi        | `matplotlib`, `seaborn`                                    |
| Analisis Teks      | Custom stopwords + Dominance Score (tanpa dependensi NLTK) |
| Notebook           | Jupyter Notebook                                           |

---

## 👤 Informasi Penulis

| Atribut           | Detail                          |
| ----------------- | ------------------------------- |
| **Nama**          | Syifa Najwa Azzahra             |
| **NIM**           | 12409031050122                  |
| **Kelas**         | 4E                              |
| **Program Studi** | Sistem Informasi                |
| **Institusi**     | UIN Syarif Hidayatullah Jakarta |

---

_© 2026 — TV Series Analysis Portfolio_
