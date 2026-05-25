# Algoritma Genetika - Knapsack Problem

## Deskripsi Proyek

Proyek ini merupakan implementasi **Algoritma Genetika (Genetic Algorithm / GA)** menggunakan bahasa pemrograman Python untuk menyelesaikan masalah optimasi **Knapsack Problem**.

Proyek ini dibuat untuk memenuhi tugas Praktikum Kecerdasan Buatan (KB) Pertemuan 9.

---

# Apa Itu Knapsack Problem?

Knapsack Problem adalah masalah optimasi kombinatorial di mana kita harus memilih kombinasi barang-barang dengan:

* **Bobot (weight)**
* **Nilai (value)**

ke dalam sebuah tas (*knapsack*) yang memiliki batas kapasitas tertentu.

Tujuan utama dari masalah ini adalah:

* Mendapatkan **total nilai setinggi mungkin**
* Tanpa melebihi kapasitas maksimum tas

---

# Metode yang Digunakan

Permasalahan diselesaikan menggunakan **Algoritma Genetika**, yaitu metode optimasi yang meniru proses evolusi biologis.

Tahapan dalam algoritma genetika meliputi:

## 1. Inisialisasi Populasi

Membangkitkan sejumlah individu (solusi) secara acak menggunakan representasi biner.

## 2. Evaluasi Fitness

Menghitung kualitas setiap kromosom berdasarkan:

* Total nilai barang
* Penalti jika total bobot melebihi kapasitas maksimum

## 3. Seleksi

Memilih parent (orang tua) terbaik menggunakan:

* Roulette Wheel Selection
* Tournament Selection

## 4. Crossover

Melakukan persilangan antar parent untuk menghasilkan offspring baru.

Metode crossover yang digunakan:

* One-Point Crossover
* Two-Point Crossover
* Uniform Crossover

## 5. Mutasi

Mengubah gen secara acak untuk menjaga keberagaman populasi.

Metode mutasi yang digunakan:

* Swap Mutation
* Inversion Mutation
* Uniform Mutation

## 6. Generasi Berulang

Proses evaluasi, seleksi, crossover, dan mutasi dilakukan secara berulang hingga jumlah generasi tercapai.

---

# Struktur File

## `inisiasipopulasi.py`

Berisi fungsi untuk membangkitkan populasi awal secara acak.

## `EvaluasiFitness.py`

Berisi fungsi untuk menghitung fitness tiap kromosom dan memberikan penalti jika melebihi kapasitas.

## `selection.py`

Berisi implementasi metode seleksi:

* Roulette Wheel Selection
* Tournament Selection

## `crossover.py`

Berisi implementasi metode crossover:

* One-Point Crossover
* Two-Point Crossover
* Uniform Crossover

## `mutation.py`

Berisi implementasi metode mutasi:

* Swap Mutation
* Inversion Mutation
* Uniform Mutation

## `main.py`

File utama yang menjalankan seluruh proses algoritma genetika:

* Evaluasi fitness
* Seleksi
* Crossover
* Mutasi
* Pergantian generasi

Program juga akan:

* Menampilkan grafik perkembangan fitness menggunakan matplotlib
* Menampilkan hasil solusi terbaik
* Menampilkan total bobot dan total nilai barang

---

# Persyaratan

Pastikan Python telah terinstal pada komputer Anda.

Library yang dibutuhkan:

* matplotlib
* numpy

Install library menggunakan perintah berikut:

```bash
pip install matplotlib numpy
```

---

# Cara Menjalankan Program

## 1. Clone atau Download Repository

Clone repository atau download proyek ke komputer lokal.

## 2. Buka Terminal / Command Prompt

Arahkan terminal ke direktori proyek.

## 3. Jalankan Program

```bash
python main.py
```

---

# Output Program

Program akan:

* Menampilkan grafik perkembangan nilai fitness tiap generasi
* Menampilkan solusi terbaik
* Menampilkan barang yang terpilih
* Menampilkan total bobot
* Menampilkan total nilai

---

# Teknologi yang Digunakan

* Python
* NumPy
* Matplotlib

---

# Tujuan Pembelajaran

Melalui proyek ini, mahasiswa dapat memahami:

* Konsep dasar Algoritma Genetika
* Representasi kromosom biner
* Proses seleksi, crossover, dan mutasi
* Optimasi menggunakan pendekatan evolusioner
* Implementasi AI sederhana menggunakan Python

---

# Penulis

Proyek ini dibuat untuk memenuhi tugas Praktikum Kecerdasan Buatan
