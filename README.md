# RAG Parameter Exploration

## Informasi Eksperimen

**Nama PDF:** `laporanKBD_m11.pdf`

**Jumlah halaman PDF:** 4

**Isi / topik PDF secara singkat:** Laporan praktikum Keamanan Basis Data pertemuan 11 tentang injection: penyebab, SQL injection, pencegahannya, dan injection pada sistem non-SQL.

---

# Pertanyaan Pengujian

## Pertanyaan 1

kenapa injection dapat terjadi?

## Pertanyaan 2

ada berapa topik sih di catatan itu dan sebutkan semua topiknya

Jawaban acuan: ada 11 topik, yaitu alur injection; mengapa injection dapat terjadi; SQL injection; unsafe query; string concatenation; input validation; prepared statements; parameterized queries; Object Relation Mapping; least privilege; injection pada sistem non-SQL.

---

# Baseline Configuration

```text
Temperature: 0.2
TOP_K: 4
Chunk Size: 100
Chunk Overlap: 20
Embedding Model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
LLM Model: openai/gpt-oss-120b
```

Jumlah chunk pada baseline: 17.

---

# Experiment 1 - Temperature

## Temperature = 0.0

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query atau perintah yang dijalankan, yang dapat mengubah struktur query asli. Dengan kata lain, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah yang dikirim ke sistem (misalnya database).  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang di‑upload terdapat **empat topik** yang dibahas:

1. **Input validation** – dibahas pada halaman 3 (nomor 6).【Source: laporanKBD_m11.pdf | Page: 3】  
2. **Parameterized query** – dijelaskan pada halaman 3 (sebelum contoh Laravel/MySQL).【Source: laporanKBD_m11.pdf | Page: 3】  
3. **Konsep parameter binding** – contoh kode pada halaman 4.【Source: laporanKBD_m11.pdf | Page: 4】  
4. **Object Relation Mapping (ORM)** – disebutkan pada halaman 4 (nomor 9).【Source: laporanKBD_m11.pdf | Page: 4】

Jadi, catatan tersebut mencakup empat topik utama.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 sama dengan 0.2. P2: 3 topik valid.

---

## Temperature = 0.2

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query atau perintah yang dijalankan, yang dapat mengubah struktur query asli. Dengan kata lain, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah yang dikirim ke sistem (misalnya database).  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan isi dokumen yang tersedia terdapat **empat topik** yang dibahas:

1. **Input validation** – menjelaskan pentingnya memvalidasi tipe, panjang, format, dll. (hal 3)  
2. **Parameterized query** – pola penggunaan parameter/bind values pada query. (hal 3)  
3. **Konsep parameter binding** – contoh penggunaan binding di Laravel/MySQL. (hal 4)  
4. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas injection. (hal 4)

Sumber: laporanKBD_m11.pdf, halaman 3‑4.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar. P2 tidak lengkap, 3 topik valid.

---

## Temperature = 0.8

### Actual Output

**Pertanyaan 1**

```text
Injection dapat terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** (mis‑mis. query SQL) sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari perintah yang dijalankan oleh sistem (misalnya query database), yang dapat mengubah struktur atau perilaku perintah tersebut. [Source: laporanKBD_m11.pdf | Page 2]
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang di‑upload terdapat **empat topik** utama:

1. **Input validation** – memastikan nilai‑nilai masukan memenuhi asumsi aplikasi (halaman 3).  
2. **Parameterized query** – pola penggunaan parameter/bind values pada query (halaman 3).  
3. **Konsep parameter binding** – contoh penggunaan binding di Laravel/MySQL (halaman 4).  
4. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas injection (halaman 4).

**Jumlah topik: 4**. (Sumber: laporanKBD_m11.pdf, halaman 3‑4)
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar, lebih ringkas. P2: 3 topik valid.

---

## Kesimpulan Experiment Temperature

**Apa perubahan yang paling terlihat?** Susunan kata dan format jawaban. Fakta, source, dan score tidak berubah.

**Nilai yang paling cocok:** 0.2.

**Kenapa?** Jawabannya setia pada dokumen. Temperature 0.8 tidak membuat P2 lebih lengkap. Tiap nilai dibandingkan dari satu kali percobaan, sehingga konsistensi belum diuji berulang.

---

# Experiment 2 - TOP_K

## TOP_K = 1

### Actual Output

**Pertanyaan 1**

```text
Injection dapat terjadi karena aplikasi memperlakukan nilai input pengguna dan sintaks perintah sebagai satu kesatuan. Akibatnya, input pengguna dimasukkan ke dalam string query sehingga menjadi bagian dari perintah yang dijalankan oleh database, yang dapat mengubah query asli. [Source: laporanKBD_m11.pdf, hal 2]
```

**Pertanyaan 2**

```text
Jawaban tidak ditemukan dalam dokumen yang diunggah.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243)
- Pertanyaan 2: hal. 1 (0.2714)

### Observation

P1 benar. P2 tidak terjawab (hanya halaman sampul).

---

## TOP_K = 4

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query atau perintah yang dijalankan, yang dapat mengubah struktur query asli. Dengan kata lain, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah yang dikirim ke sistem (misalnya database).  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan isi dokumen yang tersedia terdapat **empat topik** yang dibahas:

1. **Input validation** – menjelaskan pentingnya memvalidasi tipe, panjang, format, dll. (hal 3)  
2. **Parameterized query** – pola penggunaan parameter/bind values pada query. (hal 3)  
3. **Konsep parameter binding** – contoh penggunaan binding di Laravel/MySQL. (hal 4)  
4. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas injection. (hal 4)

Sumber: laporanKBD_m11.pdf, halaman 3‑4.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar. P2: 3 topik valid.

---

## TOP_K = 8

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** (mis‑nya query SQL) sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query yang dijalankan dan dapat mengubah struktur atau isi perintah tersebut. Pada dasarnya, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah karena tidak dipisahkan secara aman.  

**Sumber:** laporanKBD_m11.pdf, hal. 2.
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang di‑upload, terdapat **empat topik** yang dibahas:

1. **String concatenation** – bahaya menggabungkan input pengguna langsung ke SQL (halaman 3).  
2. **Input validation** – memastikan nilai masuk sesuai tipe, panjang, format, dll. (halaman 3).  
3. **Parameterized Queries** – penggunaan parameter/bind values pada query untuk mencegah injection (halaman 3‑4).  
4. **Object Relation Mapping (ORM)** – perlunya memeriksa apakah ORM menggunakan prepared statements di bawahnya (halaman 4).  

Jadi, catatan tersebut mencakup 4 topik. (Sumber: laporanKBD_m11.pdf, halaman 3‑4)
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207), hal. 3 (0.2774)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar. P2: 4 topik valid.

---

## Kesimpulan Experiment TOP_K

**Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?** Tidak selalu. Dari 1 ke 4 pengaruhnya besar pada P2, dari 4 ke 8 hanya sedikit, dan P1 sudah terjawab dengan satu chunk.

**TOP_K yang paling cocok:** 8.

**Kenapa?** Menghasilkan topik valid paling banyak pada P2 tanpa merusak jawaban P1.

---

# Experiment 3 - Chunk Size

Seluruh percobaan memakai `CHUNK_OVERLAP = 20`.

## Chunk Size = 50

### Chunks Stored

37

### Actual Output

**Pertanyaan 1**

```text
Injection dapat terjadi karena aplikasi memperlakukan nilai input pengguna dan sintaks perintah sebagai satu kesatuan. Akibatnya input pengguna dimasukkan langsung ke dalam string query, sehingga menjadi bagian dari perintah yang dijalankan dan dapat mengubah query yang semestinya.  
**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang ada, terdapat **tiga topik**:

1. **Keamanan Basis Data** – disebut pada halaman 1 [Source: laporanKBD_m11.pdf | Page: 1]  
2. **Alur injection** – tercantum pada halaman 2 [Source: laporanKBD_m11.pdf | Page: 2]  
3. **Ilustrasi Laravel/MySQL** – muncul pada halaman 3 [Source: laporanKBD_m11.pdf | Page: 3]
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7712), hal. 4 (0.5157)
- Pertanyaan 2: hal. 3 (0.3367), hal. 4 (0.3343), hal. 1 (0.2888), hal. 2 (0.2822)

### Observation

Score P1 naik, P2 memburuk (1 topik valid).

---

## Chunk Size = 100

### Chunks Stored

17

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query atau perintah yang dijalankan, yang dapat mengubah struktur query asli. Dengan kata lain, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah yang dikirim ke sistem (misalnya database).  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan isi dokumen yang tersedia terdapat **empat topik** yang dibahas:

1. **Input validation** – menjelaskan pentingnya memvalidasi tipe, panjang, format, dll. (hal 3)  
2. **Parameterized query** – pola penggunaan parameter/bind values pada query. (hal 3)  
3. **Konsep parameter binding** – contoh penggunaan binding di Laravel/MySQL. (hal 4)  
4. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas injection. (hal 4)

Sumber: laporanKBD_m11.pdf, halaman 3‑4.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar. P2: 3 topik valid.

---

## Chunk Size = 120

### Chunks Stored

15

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** (misalnya query SQL) sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari perintah yang dijalankan dan dapat mengubah struktur query yang semestinya, karena aplikasi tidak memisahkan data dari perintah.  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang ada, terdapat **tiga topik** utama:

1. **Parameter binding** – contoh penggunaan `DB::select('SELECT * FROM users WHERE email = ?', [$email]);` (hal 4).  
2. **Object Relation Mapping (ORM)** – disebutkan sebagai poin 9 dalam daftar materi (hal 4).  
3. **Pola injeksi SQL pada operasi dinamis** – mencakup risiko pada perintah **INSERT, UPDATE, DELETE, ORDER BY** serta nama tabel/kolom yang digabung tanpa kontrol (hal 2).

Jadi, catatan tersebut mencakup tiga topik: parameter binding, ORM, dan pola injeksi SQL pada operasi dinamis. (Sumber: laporanKBD_m11.pdf, halaman 2, 4).
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 3 (0.3367), hal. 1 (0.2714), hal. 4 (0.2467), hal. 2 (0.1967)

### Observation

P1 benar. P2 hanya 1 judul topik yang tepat.

---

## Kesimpulan Experiment Chunk Size

**Hubungan Chunk Size dengan jumlah chunk:** semakin kecil ukurannya, semakin banyak chunk (37, 17, 15).

**Apakah chunk yang lebih kecil selalu menghasilkan retrieval yang lebih baik?** Tidak. Score P1 naik, tetapi jawaban P2 memburuk.

**Chunk Size yang paling cocok:** 100.

**Kenapa?** P1 benar dan P2 paling banyak menghasilkan topik valid.

---

# Experiment 4 - Chunk Overlap

Seluruh percobaan memakai `CHUNK_SIZE = 100`.

## Chunk Overlap = 0

### Chunks Stored

15

### Actual Output

**Pertanyaan 1**

```text
Injection dapat terjadi karena aplikasi memperlakukan nilai input pengguna dan sintaks perintah sebagai satu kesatuan. Ketika input pengguna digabung langsung ke dalam query atau perintah tanpa dipisahkan sebagai data, string yang dihasilkan menjadi bagian dari perintah yang dijalankan, sehingga dapat mengubah struktur atau isi query yang semestinya (misalnya pada SQL atau perintah sistem). Hal ini terjadi karena aplikasi tidak memisahkan data dari perintah, melainkan merakit perintah secara otomatis dengan menempelkan teks input pengguna. (Source: laporanKBD_m11.pdf, Page 2)
```

**Pertanyaan 2**

```text
Berdasarkan isi dokumen yang tersedia terdapat **4 topik** yang dibahas, yaitu:

1. **Konsep Parameter Binding** – contoh penggunaan `DB::select` dengan placeholder `?` (hal 4).  
2. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas dari injection; perlu memastikan ORM menggunakan prepared statements (hal 4).  
3. **Input Validation** – penjelasan tentang pentingnya memvalidasi tipe, panjang, format, range, atau allow‑list input (hal 3).  
4. **Parameterized Queries** – pola penggunaan query dengan parameter/bind values yang terpisah dari struktur query (hal 3).

Jadi, catatan tersebut mencakup **empat topik**. (Sumber: laporanKBD_m11.pdf, halaman 3‑4)
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7126), hal. 4 (0.5149)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.2123)

### Observation

P1 benar, score sedikit turun. P2: 3 topik valid.

---

## Chunk Overlap = 20

### Chunks Stored

17

### Actual Output

**Pertanyaan 1**

```text
Injection terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari query atau perintah yang dijalankan, yang dapat mengubah struktur query asli. Dengan kata lain, data yang seharusnya diperlakukan hanya sebagai data malah memiliki kesempatan untuk memodifikasi perintah yang dikirim ke sistem (misalnya database).  

**Sumber:** laporanKBD_m11.pdf, halaman 2.
```

**Pertanyaan 2**

```text
Berdasarkan isi dokumen yang tersedia terdapat **empat topik** yang dibahas:

1. **Input validation** – menjelaskan pentingnya memvalidasi tipe, panjang, format, dll. (hal 3)  
2. **Parameterized query** – pola penggunaan parameter/bind values pada query. (hal 3)  
3. **Konsep parameter binding** – contoh penggunaan binding di Laravel/MySQL. (hal 4)  
4. **Object Relation Mapping (ORM)** – catatan bahwa penggunaan ORM tidak otomatis menjamin bebas injection. (hal 4)

Sumber: laporanKBD_m11.pdf, halaman 3‑4.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1933)

### Observation

P1 benar. P2: 3 topik valid.

---

## Chunk Overlap = 40

### Chunks Stored

19

### Actual Output

**Pertanyaan 1**

```text
Injection dapat terjadi karena aplikasi **menggabungkan nilai input pengguna secara langsung dengan sintaks perintah** (misalnya query SQL) sehingga keduanya diperlakukan sebagai satu string. Akibatnya input pengguna menjadi bagian dari perintah yang dijalankan oleh sistem, yang dapat mengubah struktur atau hasil query tanpa dipisahkan sebagai data saja【laporanKBD_m11.pdf | Page: 2】.
```

**Pertanyaan 2**

```text
Berdasarkan catatan yang ada, terdapat **2 topik utama** yang disebutkan:

1. **Parameterized Queries** – dibahas pada halaman 3 (topik 8).【Source: laporanKBD_m11.pdf | Page: 3】  
2. **Object Relation Mapping (ORM)** – dibahas pada halaman 4 (topik 9).【Source: laporanKBD_m11.pdf | Page: 4】

Selain itu, pada halaman 4 juga terdapat penjelasan tentang **konsep parameter binding**, yang merupakan bagian dari topik Parameterized Queries.
```

### Sources / Similarity Score

- Pertanyaan 1: hal. 2 (0.7243), hal. 4 (0.5207)
- Pertanyaan 2: hal. 1 (0.2714), hal. 4 (0.2467), hal. 3 (0.1951)

### Observation

P1 benar. P2 memburuk (2 topik valid).

---

## Kesimpulan Experiment Chunk Overlap

**Pengaruh Chunk Overlap:** menambah jumlah chunk (15, 17, 19) karena ada teks yang diulang antar potongan.

**Apakah overlap yang lebih besar selalu menghasilkan jawaban yang lebih baik?** Tidak. P1 tidak berubah berarti, sedangkan P2 pada overlap 40 hanya menghasilkan 2 topik valid (overlap 0 dan 20 menghasilkan 3).

**Nilai yang paling cocok:** 20. Jawaban P2 lebih lengkap daripada overlap 40, dan score P1 sedikit lebih tinggi daripada overlap 0.

---

# Final Configuration

```text
Temperature: 0.2
TOP_K: 8
Chunk Size: 100
Chunk Overlap: 20
```

---

# Final Questions

### 1. Parameter mana yang paling terasa memengaruhi hasil aplikasi kalian?

TOP_K dan Chunk Size. Pada TOP_K 1, P2 tidak terjawab, dan pada Chunk Size 50 jawaban P2 memburuk.

### 2. Apakah Temperature memengaruhi Retrieval atau Generation? Jelaskan.

Generation. Source dan score sama di ketiga nilai, hanya susunan jawaban yang berubah.

### 3. Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?

Tidak selalu. TOP_K 8 hanya sedikit lebih baik daripada 4, dan halaman 2 tetap tidak terambil untuk P2.

### 4. Apa yang terjadi ketika Chunk Size dibuat lebih kecil?

Jumlah chunk bertambah dan tiap chunk membawa konteks lebih sedikit.

### 5. Setelah melakukan eksperimen, apa fungsi Chunk Overlap menurut pemahaman kalian?

Mengulang sebagian teks antar chunk agar konteks di perbatasan potongan tidak hilang. Pada PDF ini pengaruhnya terhadap jawaban kecil.

### 6. Kenapa perubahan Chunk Size dan Chunk Overlap membutuhkan ingestion ulang?

Keduanya mengubah cara teks dipotong, sehingga embedding di Qdrant harus dibuat ulang.

### 7. Kenapa perubahan Temperature tidak membutuhkan ingestion ulang?

Temperature hanya dipakai saat LLM menyusun jawaban, tidak mengubah chunk maupun embedding.

### 8. Menurut kalian, apakah ada satu konfigurasi RAG yang akan selalu paling bagus untuk semua jenis dokumen?

Tidak. Hasilnya bergantung pada isi dokumen dan jenis pertanyaan.

---

# Personal Reflection

### Bagian eksperimen mana yang hasilnya paling berbeda dari dugaan kalian?

Yang paling di luar dugaan pertanyaan 2. PDF-nya cuma 4 halaman, tapi paling banyak hanya 4 dari 11 topik yang benar.

### Parameter mana yang awalnya kalian anggap tidak terlalu penting tetapi ternyata berpengaruh?

Chunk size. Saya kira cuma soal potong teks, ternyata jawabannya ikut berubah.

### Setelah mengerjakan tugas ini, bagaimana kalian menjelaskan hubungan antara Retrieval dan Generation pada RAG?

Retrieval mencari potongan dokumen, generation menyusun jawaban dari potongan itu. Kalau potongannya kurang pas, jawabannya ikut kurang.

### Jika aplikasi ini dikembangkan lebih lanjut, parameter atau bagian apa lagi yang ingin kalian coba?

Coba TOP_K lebih besar, model embedding lain, dan buang halaman sampul.

---

# AI Usage

### AI tools yang digunakan

Claude.

### AI digunakan untuk membantu bagian apa?

Memandu langkah pengerjaan, membuat rencana tahap 2, menilai jawaban aplikasi, serta menyusun draf observasi, kesimpulan, jawaban Final Questions, Personal Reflection, dan README.

### Bagian eksperimen mana yang kalian lakukan dan evaluasi sendiri?

Menjalankan aplikasi, ingestion, dan pengujian setiap parameter. Penilaian jawaban dan penyusunan observasi dibantu AI.