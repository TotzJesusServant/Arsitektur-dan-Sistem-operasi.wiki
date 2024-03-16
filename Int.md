Int ada di Control Unit (CU).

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