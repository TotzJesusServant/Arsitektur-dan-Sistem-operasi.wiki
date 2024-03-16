## Dimanakah letak Rangkaian Interupsi

Rangkaian interrupt (interupsi) dalam sebuah sistem komputer biasanya terletak di bagian pengendali sistem (control unit/CU), bukan di unit aritmetika-logika (arithmetic logic unit/ALU).

Control unit (CU) bertanggung jawab untuk mengatur aliran data dan instruksi di dalam CPU. Salah satu tugas utama CU adalah menangani interrupt. Ketika sebuah interrupt terjadi, CU akan menghentikan eksekusi instruksi yang sedang berlangsung dan menentukan tindakan yang sesuai untuk merespons interrupt tersebut, seperti memanggil rutinitas penanganan interrupt yang sesuai.

ALU, di sisi lain, adalah bagian dari CPU yang bertanggung jawab untuk melakukan operasi aritmetika (penjumlahan, pengurangan, perkalian, pembagian) dan logika (AND, OR, NOT, dll). Meskipun ALU memainkan peran penting dalam menjalankan instruksi-instruksi tertentu, termasuk instruksi yang mungkin terlibat dalam penanganan interrupt, rangkaian interrupt tidak secara langsung terletak di dalam ALU.

## Perbedaan program dengan instruksi int atau tidak

Ya, Anda benar. Perbedaan antara program yang menggunakan instruksi `int` seperti program pengguna (user program) dan program yang tidak menggunakan instruksi `int` seperti bootloader dapat terkait dengan penggunaan atau tidaknya mekanisme interrupt.

1. **Program Pengguna (User Program)**:
   - Program pengguna sering menggunakan instruksi `int` untuk berinteraksi dengan layanan sistem operasi atau dengan perangkat keras tertentu. Misalnya, program pengguna dapat menggunakan `int` untuk meminta layanan sistem operasi seperti pembacaan atau penulisan file, alokasi memori, atau operasi I/O.
   - Ketika instruksi `int` dieksekusi dalam program pengguna, CPU akan beralih ke mode kernel atau mode supervisor (jika tidak berada di mode tersebut), dan kemudian memanggil rutinitas penanganan interrupt yang sesuai dalam sistem operasi untuk menangani permintaan atau kejadian tertentu.
   - Setelah penanganan interrupt selesai, CPU akan kembali ke instruksi berikutnya dalam program pengguna.

2. **Bootloader**:
   - Bootloader adalah program yang bertanggung jawab untuk memuat sistem operasi ke dalam memori dan memulai eksekusi sistem operasi. Biasanya, bootloader tidak menggunakan instruksi `int` karena pada saat itu sistem operasi belum dimuat ke memori.
   - Bootloader sering beroperasi dalam mode real atau mode 16-bit, di mana tidak ada layanan sistem operasi yang tersedia. Oleh karena itu, bootloader sering menggunakan instruksi-instruksi dasar seperti instruksi transfer (misalnya, `jmp`) untuk memulai eksekusi sistem operasi yang dimuat ke memori.

Jadi, perbedaan antara program pengguna dan bootloader dapat terkait dengan penggunaan instruksi `int` dan penggunaan mekanisme interrupt secara umum. Program pengguna cenderung menggunakan instruksi `int` untuk berinteraksi dengan layanan sistem operasi atau perangkat keras, sementara bootloader sering beroperasi tanpa menggunakan instruksi `int` karena tidak ada layanan sistem operasi yang tersedia saat itu.