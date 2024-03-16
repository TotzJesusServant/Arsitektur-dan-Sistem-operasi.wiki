## CU dan tabel kebenaran
Tabel kebenaran untuk control unit (CU) dalam CPU akan mencerminkan bagaimana CU mengontrol aliran instruksi dalam CPU berdasarkan kondisi tertentu. Sebagai contoh, mari kita buat tabel kebenaran untuk CU sederhana yang memiliki 2 input kontrol (K1 dan K2) dan 1 output (OP).

Misalkan kita memiliki dua kondisi kontrol, K1 dan K2, yang mungkin mengontrol dua operasi dasar: operasi A dan operasi B. Output OP akan menunjukkan operasi mana yang harus dieksekusi oleh CPU.

```plaintext
| K1 | K2 | OP |
|----|----|----|
| 0  | 0  | A  |
| 0  | 1  | A  |
| 1  | 0  | B  |
| 1  | 1  | B  |
```

Penjelasan:
- Jika kedua input kontrol K1 dan K2 bernilai 0, CPU akan menjalankan operasi A (misalnya, membaca data dari memori).
- Jika input kontrol K1 bernilai 1 dan K2 bernilai 0, CPU akan menjalankan operasi B (misalnya, menulis data ke memori).
- Jika kedua input kontrol K1 dan K2 bernilai 1, CPU juga akan menjalankan operasi B.

Tabel kebenaran ini hanya contoh sederhana. Dalam CPU yang sebenarnya, tabel kebenaran untuk CU akan lebih kompleks dan mencakup berbagai kondisi dan operasi yang berbeda. Ini akan mencerminkan bagaimana CU mengontrol aliran instruksi dalam CPU berdasarkan sinyal kontrol dan kondisi internal CPU.
| K1 | K2 | OP |
|----|----|----|
| 0  | 0  | A  |
| 0  | 1  | A  |
| 1  | 0  | B  |
| 1  | 1  | B  |



 ## ALU dan tabel kebenaran

| C1 | C2 | C3 |  A  |  B  |  Y  |
|----|----|----|-----|-----|-----|
| 0  | 0  | 0  |  0  |  0  |  0  |  (NOP)
| 0  | 0  | 1  |  0  |  0  |  0  |  (Copy A)
| 0  | 1  | 0  |  0  |  0  |  0  |  (Copy B)
| 0  | 1  | 1  |  1  |  1  |  2  |  (Addition)
| 1  | 0  | 0  |  2  |  1  |  1  |  (Subtraction)
| 1  | 0  | 1  |  1  |  0  |  0  |  (AND)
| 1  | 1  | 0  |  1  |  0  |  1  |  (OR)
| 1  | 1  | 1  |  1  |  0  |  1  |  (XOR)

Tabel kebenaran untuk ALU (Arithmetic Logic Unit) akan menunjukkan bagaimana ALU melakukan operasi aritmetika dan logika berdasarkan input kontrol dan operan yang diberikan. Di bawah ini adalah contoh tabel kebenaran sederhana untuk ALU dengan 2 input data (A dan B), 3 input kontrol (C1, C2, dan C3), dan 1 output (Y) yang menunjukkan hasil operasi yang dilakukan oleh ALU:


## Tabel kebenaran rangkain interupt

Tabel kebenaran untuk rangkaian interrupt akan mencerminkan bagaimana rangkaian tersebut menangani sinyal-sinyal input dan menghasilkan output yang sesuai untuk menentukan apakah sebuah interrupt harus diproses atau tidak. Di bawah ini adalah contoh tabel kebenaran sederhana untuk rangkaian interrupt dengan 2 input (I1 dan I2) yang mewakili sinyal-sinyal interrupt, dan 1 output (INT) yang menunjukkan apakah sebuah interrupt harus diproses atau tidak:

```plaintext
| I1 | I2 | INT |
|----|----|-----|
| 0  | 0  |  0  |
| 0  | 1  |  1  |
| 1  | 0  |  1  |
| 1  | 1  |  1  |
```

Penjelasan:
- Jika kedua input interrupt (I1 dan I2) bernilai 0, maka output INT akan bernilai 0, yang menunjukkan bahwa tidak ada interrupt yang diproses.
- Jika salah satu atau kedua input interrupt (I1 atau I2) bernilai 1, maka output INT akan bernilai 1, yang menunjukkan bahwa ada interrupt yang diproses.

Tabel kebenaran ini adalah contoh sederhana yang menunjukkan bagaimana rangkaian interrupt dapat menangani sinyal-sinyal input dan menghasilkan output yang sesuai untuk menentukan apakah sebuah interrupt harus diproses atau tidak. Dalam implementasi yang lebih kompleks, tabel kebenaran untuk rangkaian interrupt dapat mencakup lebih banyak input dan output serta lebih banyak kondisi.