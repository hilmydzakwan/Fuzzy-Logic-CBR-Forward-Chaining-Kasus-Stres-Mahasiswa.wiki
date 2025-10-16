### KASUS: Tingkat Stres Mahasiswa

Setiap mahasiswa memiliki tingkat stres yang berbeda-beda tergantung dari:
- Banyaknya tugas kuliah
- Jam tidur
- Waktu istirahat atau refreshing

Tujuan kita adalah membuat sistem pakar yang bisa menilai tingkat stres mahasiswa, dan kita ingin tahu bagaimana hasilnya kalau diselesaikan dengan tiga metode berbeda.

## I. FUZZY LOGIC

Fuzzy logic atau logika samar digunakan saat data tidak bisa dinilai hanya dengan “ya” atau “tidak”, tapi ada tingkat kebenaran di antaranya.

Contoh:
Tidur 4 jam — itu tidak sepenuhnya “sedikit” atau “cukup”, bisa jadi “agak sedikit”.
Nah, di sinilah logika fuzzy dipakai.

A.) Konsep Utama
- Variabel input: data yang kita ukur (jam tidur, jumlah tugas, waktu istirahat)
- Variabel output: hasil akhir (tingkat stres)
- Fungsi keanggotaan (membership function): menentukan seberapa besar suatu nilai masuk dalam kategori tertentu
- Aturan fuzzy (fuzzy rules): bentuknya “IF … THEN …”
- Defuzzification: mengubah hasil samar menjadi nilai pasti (angka)

B.) Aturan (Rule Base)
1. IF Tidur Sedikit AND Tugas Banyak THEN Stres Tinggi
2. IF Tidur Cukup AND Tugas Sedang THEN Stres Sedang
3. IF Tidur Banyak AND Tugas Sedikit THEN Stres Rendah
4. IF Istirahat Sedikit THEN Stres Tinggi
5. IF Istirahat Banyak THEN Stres Rendah

C.) Contoh Kasus
Mahasiswa A memiliki:
- Tidur = 4 jam
- Tugas = 6
- Istirahat = 1 jam
Kita tentukan tingkat stresnya.

D.) Proses Fuzzy Step by Step

A. Fuzzification

“Mengubah angka nyata menjadi derajat keanggotaan (μ)”
Jadi dalam logika fuzzy, suatu nilai bisa termasuk ke beberapa kategori sekaligus, tapi dengan tingkat keanggotaan berbeda.
Kita tentukan dulu fungsi keanggotaan untuk tiap variabel.

Contoh fungsi keanggotaan
Kita tentukan μ (dibaca: “miu”) untuk tiap kategori.
Kita pakai rumus linear sederhana sesuai bentuk segitiga.

a. Jam Tidur (4 jam)
Kita ingin buat 3 kategori:
<img width="585" height="165" alt="image" src="https://github.com/user-attachments/assets/0c39c15f-c5c1-4a60-860d-424793858230" />

-- Untuk “Sedikit Tidur” (0–5 jam) Segitiga dengan:
- titik kiri (a) = 0
- puncak (b) = 3
- titik kanan (c) = 5

Rumusnya:

<img width="442" height="117" alt="image" src="https://github.com/user-attachments/assets/463ae10a-8c92-49cf-b11b-a721af924d75" />

Mahasiswa A tidur 4 jam,
kita masukin ke rumus bagian turun (karena 4 > 3):

<img width="346" height="37" alt="image" src="https://github.com/user-attachments/assets/95f7a8c7-984a-4ca6-b3ab-da83b57f5002" />

Artinya: tidur 4 jam itu 50% termasuk “sedikit”.

-- Untuk “Cukup Tidur” (4–7 jam) Segitiganya punya:
kiri (a)=4, puncak (b)=6, kanan (c)=7

Masukkan rumus yang sama:

Karena 4 jam ≤ 4 (batas kiri), maka:

<img width="127" height="49" alt="image" src="https://github.com/user-attachments/assets/b50f489e-626a-4fa4-b198-335e78a9e1a4" />

artinya tidur 4 jam belum masuk ke kategori cukup.

-- Untuk “Banyak Tidur” (6–8 jam)
Titik (a)=6, puncak(b)=8, c=8 (rata kanan).

Kalau 4 jam → jelas di luar → μ = 0

Jadi hasil akhirnya:

<img width="699" height="73" alt="image" src="https://github.com/user-attachments/assets/e9bc8ad2-a9b8-46a9-b456-b9e83e597d34" />

b. Jumlah Tugas (6 Tugas)

<img width="628" height="163" alt="image" src="https://github.com/user-attachments/assets/e0ca33a9-c56b-4550-a1ef-1725858b6068" />

Maka tugas = 6:
- μ(Sedang): (7−6)/(7−5) = 1/2 = 0.5
- μ(Banyak): (6−6)/(8−6) = 0 → tapi mulai naik dari titik awal, bisa dianggap 0.5 juga karena posisi tengah.

c. Waktu Istirahat (1 Jam)

<img width="626" height="174" alt="image" src="https://github.com/user-attachments/assets/08778ad8-7acd-4cfe-93bc-4673959145f0" />

Maka istirahat = 1 jam:
- μ(Sedikit) = (2−1)/(2−1) = 1
- μ(Cukup) = 0 (karena belum sampai 1.5)

Ringkasan Sederhana:

<img width="703" height="175" alt="image" src="https://github.com/user-attachments/assets/b0217aa9-3553-4bcc-98cc-dd4cf75aacc1" />

B. Inferensi (Penerapan Aturan Fuzzy)

Gunakan rule yang sesuai:
1. IF Tidur Sedikit AND Tugas Banyak THEN Stres Tinggi
→ min(0.5, 0.5) = 0.5
2. IF Istirahat Sedikit THEN Stres Tinggi
→ μ = 1

Sekarang kita gabungkan hasil yang punya “Stres Tinggi”: max(0.5, 1) = 1
Artinya derajat stres tinggi (μ=1) paling dominan.

C. Defuzzification (Mengubah jadi angka nyata)

Kita ubah hasil fuzzy (μ=1 untuk “stres tinggi”) ke angka 0–100.
- Stres rendah = 30
- Sedang = 60
- Tinggi = 90

Di sini hanya satu hasil dominan: (1 x 90) / 1 = 90

Artinya:
Mahasiswa A memiliki tingkat stres sekitar 90% (stres tinggi).

D.) Kesimpulan

Mahasiswa A mengalami stres tinggi karena jam tidur rendah, tugas banyak, dan waktu istirahat sedikit.
Fuzzy logic bekerja dengan angka samar, tidak langsung “stres/tidak stres”, tapi bertingkat.

## CASE-BASED REASONING (CBR)

CBR adalah metode yang belajar dari pengalaman kasus sebelumnya.
Mirip seperti manusia: “Oh dulu waktu aku stres gara-gara tugas banyak dan tidur sedikit, solusinya aku liburan sebentar.”

CBR meniru cara sistem menyimpan data kasus lama, lalu membandingkan kasus baru dengan yang sudah pernah terjadi.

A.) Basis Kasus (Data Lama)

<img width="814" height="185" alt="image" src="https://github.com/user-attachments/assets/3f2c9cf2-b77f-445a-8d1b-70595f426aed" />

B.) Kasus Baru

Mahasiswa A: Tidur 4 Jam, Tugas 6, Istirahat 1 Jam

C.) Proses Step-by-Step

A. Retrieve

Sistem menghitung kemiripan (similarity) antara kasus baru dan kasus lama.
Kita bisa gunakan Rumus Euclidean (jarak), atau versi sederhananya:

<img width="329" height="57" alt="image" src="https://github.com/user-attachments/assets/a8a20a78-e9c8-4fb6-b91f-73ad16abc90d" />

Langkah-langkah:
a. Bandingkan dengan Kasus Lama 1

Rata-rata: (0.625 + 0.6 + 0.5) / 3 = 0.575

b. Bandingkan dengan Kasus Lama 2

<img width="751" height="162" alt="image" src="https://github.com/user-attachments/assets/2016a679-8ae9-4bd6-84e2-6e67559b9a34" />

Rata-rata: (0.875 + 0.9 + 0.75)/3 = 0.841

c. Bandingkan dengan Kasus Lama 3

<img width="757" height="168" alt="image" src="https://github.com/user-attachments/assets/d5b718c9-aa9e-402e-a24e-35ec3a136d96" />

Rata-rata: (0.875 + 0.8 + 1)/3 = 0.891

Hasil Akhir Similarity

<img width="480" height="167" alt="image" src="https://github.com/user-attachments/assets/a40db98f-e638-40a2-9e32-6021ae2eb330" />

Kasus 3 paling mirip (similarity tertinggi = 0.891).

B. Reuse

Gunakan solusi dari Kasus 3:
“Kurangi beban tugas dan tambahkan waktu istirahat.”

C. Revise

Setelah diterapkan, jika mahasiswa merasa stres menurun, berarti solusi benar.

D. Retain

Simpan kasus Mahasiswa A sebagai pengalaman baru.

D.) Hasil

Sistem menyimpulkan Mahasiswa A mengalami stres tinggi dan merekomendasikan:
“Kurangi beban tugas dan istirahat yang cukup.”

E.) Kesimpulan

CBR meniru cara manusia belajar dari pengalaman sebelumnya.
Kelebihannya: makin banyak kasus tersimpan, makin pintar sistemnya.


## III. FORWARD CHAINING

Forward chaining atau penalaran maju adalah metode inferensi berbasis aturan (IF–THEN).
Sistem mulai dari fakta-fakta yang diketahui, lalu menarik kesimpulan baru secara bertahap

A.) Contoh Kasus

Mahasiswa A memiliki fakta berikut:
- Sering begadang
- Menunda tugas
- Jarang olahraga
- Terlihat murung
- Jarang berinteraksi sosial

B.) Aturan (Rule Base)

1. IF sering begadang AND menunda tugas THEN stres meningkat
2. IF jarang olahraga OR jarang berinteraksi sosial THEN stres meningkat
3. IF stres meningkat AND murung THEN stres tinggi
4. IF stres tinggi THEN sarankan konseling

C.) Proses Forward Chaining

A. Langkah 1:

Fakta awal: {begadang, menunda tugas, jarang olahraga, murung, jarang interaksi}

B. Langkah 2:

Cocokkan fakta dengan aturan:
- Rule 1 cocok → tambah fakta baru: stres meningkat
- Rule 2 cocok → fakta stres meningkat tetap benar
- Rule 3 cocok (karena “stres meningkat” + “murung”) → tambah fakta baru: stres tinggi
- Rule 4 cocok (karena stres tinggi) → kesimpulan akhir: sarankan konseling

D.) Hasil Akhir

Sistem menyimpulkan:
Mahasiswa A mengalami stres tinggi dan disarankan untuk melakukan konseling atau istirahat psikologis.

E.) Kesimpulan

Forward chaining bekerja dari bawah ke atas — dari fakta menuju kesimpulan.
Kelebihannya adalah bisa menjelaskan alur logika kenapa kesimpulan itu muncul.