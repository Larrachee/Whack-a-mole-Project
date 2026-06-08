# Whack-a-Mole Game with STM32F411CEU6

Proyek tugas besar ini merupakan implementasi permainan ketangkasan "Whack-a-Mole" menggunakan mikrokontroler STM32F411CEU6. Proyek ini bertujuan untuk melatih respons dan koordinasi motorik pengguna melalui antarmuka fisik yang dirancang dengan sistem embedded.

## Deskripsi Proyek
Permainan ini melibatkan 9 tombol sebagai input pemain dan 9 LED sebagai target mole. Sistem akan menyalakan LED secara acak, dan pemain harus menekan tombol yang sesuai sebelum waktu habis. Permainan memiliki tingkat kesulitan yang meningkat setiap kali skor mencapai kelipatan 10.

### Fitur Utama
*   **Mikrokontroler:** STM32F411CEU6 (Black Pill).
*   **Display:** LCD 16x2 dengan modul I2C.
*   **Indikator:** 9 LED yang dikontrol menggunakan dua IC Shift Register 74HC595 (protokol SPI).
*   **Input:** 10 Tombol Tactile (9 untuk game, 1 untuk Start) dengan teknik debouncing software.
*   **Audio:** Buzzer untuk feedback suara.
*   **Teknik Pemrograman:** Register-level programming (bukan HAL library) untuk efisiensi dan pemahaman arsitektur yang lebih dalam.

## Arsitektur Sistem
Sistem menggunakan berbagai fitur peripheral STM32:
*   **GPIO:** Digunakan untuk membaca status tombol (input) dan mengontrol LED/Buzzer (output).
*   **I2C:** Komunikasi dengan LCD 16x2.
*   **SPI:** Pengiriman data pola LED ke Shift Register.
*   **Timer & Interrupt:** Manajemen waktu permainan (countdown) dan deteksi penekanan tombol secara real-time.

## Dokumentasi & Referensi
*   Laporan lengkap dapat ditemukan dalam dokumen tugas besar kelompok.
*   Flowchart dan diagram state machine tersedia pada folder proyek.
*   Implementasi hardware meliputi diagram skematik dan Bill of Materials (BOM).

## Anggota Kelompok
1. Abdu Fattah Hidayatullah (101032300039)
2. Muhammad Aidil Fadhli A (101032300087)
3. Sandy Hidayatullah (101032300009)
4. Andreas Pangjiashun (101032300009)

**Dosen Pengampu:** I Kadek Nuary Trisnawan, S.T., M.T.
**Program Studi:** Teknik Komputer, Universitas Telkom
**Semester:** 5, Tahun Akademik 2025/2026
