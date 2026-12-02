# reportation
## Praktik 1 — Program Penilaian Mahasiswa (20 poin)
Buatlah program yang dapat menerima nilai mahasiswa dan menentukan kategori nilai berdasarkan ketentuan berikut:

| Rentang Nilai | Kategori |
|---|---|
| 85–100 | A |
| 75–84 | B |
| 65–74 | C |
| 50–64 | D |
| 0–49 | E |

Ketentuan:
1. Program menerima input nilai berupa angka.
2. Program memvalidasi bahwa nilai berada pada rentang 0–100.
3. Program menentukan kategori nilai menggunakan percabangan.
4. Program menampilkan nilai dan kategori.
5. Apabila input berada di luar rentang 0–100, program menampilkan pesan kesalahan.

**Fokus penilaian:** Variabel, tipe data, operator relasional, `if/else`, dan validasi.

---

## Praktik 2 — Sistem Kalkulator CLI (20 poin)
Buatlah sebuah program kalkulator berbasis CLI yang menyediakan menu berikut:

```text
===== KALKULATOR =====
1. Penjumlahan
2. Pengurangan
3. Perkalian
4. Pembagian
5. Modulo
0. Keluar
```

Ketentuan:
1. Program menerima pilihan menu dari pengguna.
2. Program menerima dua angka sebagai input.
3. Program melakukan operasi berdasarkan pilihan pengguna.
4. Program menggunakan `switch/case` untuk menentukan operasi.
5. Program tidak boleh melakukan pembagian dengan nol.
6. Program terus berjalan sampai pengguna memilih menu `0`.
7. Program menampilkan hasil operasi.

**Fokus penilaian:** Operator aritmatika, `switch/case`, perulangan, validasi, dan logika program.

---

## Praktik 3 — Modularisasi Program Pengelolaan Nilai (20 poin)
Buatlah program pengelolaan nilai mahasiswa yang terdiri dari beberapa fungsi terpisah.
Ketentuan program:
1. Fungsi `inputNilai()` untuk menerima input nilai.
2. Fungsi `hitungRataRata()` untuk menghitung rata-rata nilai.
3. Fungsi `tentukanGrade()` untuk menentukan grade berdasarkan rata-rata:

| Rata-rata | Grade |
|---|---|
| 85 ke atas | A |
| 75 ke atas | B |
| 65 ke atas | C |
| 50 ke atas | D |
| Di bawah 50 | E |

4. Fungsi `tampilkanHasil()` untuk menampilkan hasil.
5. `main()` bertugas mengatur alur pemanggilan fungsi.
6. Program menerima minimal 3 nilai mata pelajaran.

**Fokus penilaian:** Modular Programming, fungsi, parameter, return value, dan struktur program.

---

## Praktik 4 — Implementasi State Machine (20 poin)
Buatlah program simulasi mesin vending machine menggunakan konsep State Machine.
Gunakan state berikut:

```cpp
enum State {
    IDLE,
    SELECTING,
    PAYMENT,
    DISPENSING,
    ERROR
};
```

Ketentuan program:
1. Program dimulai pada state `IDLE`.
2. Pengguna dapat memulai transaksi.
3. Setelah transaksi dimulai, program berpindah ke `SELECTING`.
4. Pengguna memilih produk.
5. Program berpindah ke `PAYMENT`.
6. Jika pembayaran mencukupi, program berpindah ke `DISPENSING`.
7. Jika pembayaran tidak mencukupi, program kembali ke `SELECTING` atau membatalkan transaksi.
8. Setelah produk dikeluarkan, program kembali ke `IDLE`.
9. Program harus mencegah perpindahan state yang tidak valid.
**Fokus penilaian:** State Machine, `enum`, percabangan, fungsi, dan pengelolaan alur program.

---

## Praktik 5 — Unit Testing dan Debugging (20 poin)
Seorang programmer memiliki fungsi berikut:

```cpp
int calculateDiscount(int totalPrice) {
    if (totalPrice >= 100000) {
        return totalPrice * 10 / 100;
    }
    return 0;
}
```

Fungsi tersebut digunakan untuk menghitung diskon pembelian.
Buatlah program pengujian sederhana yang memenuhi ketentuan berikut:
1. Buat fungsi `calculateDiscount()` berdasarkan kode yang diberikan.
2. Buat fungsi `testCalculateDiscount()` untuk melakukan pengujian.
3. Uji setidaknya 5 kasus berbeda, termasuk:
   - Harga di bawah Rp100.000.
   - Harga tepat Rp100.000.
   - Harga di atas Rp100.000.
   - Harga nol.
   - Harga negatif.
4. Gunakan `assert()` untuk memeriksa hasil pengujian.
5. Tampilkan pesan bahwa pengujian berhasil apabila seluruh test case lolos.
6. Apabila ditemukan kesalahan, mahasiswa harus memperbaiki implementasi fungsi tersebut dan menjelaskan alasan perbaikannya.

**Fokus penilaian:** `assert`, TDD, fungsi, debugging, dan edge cases.

---

// answerr

//1.
#include <iostream>
#include <string>
#include <cmath>
using namespace std;

int main  () {
    int harga = 15000;
    int jumlah = 3;
    float diskon = 0.15;
    int total = harga * jumlah;
    float pembayaran, variable_diskon;

     total = harga * jumlah;
    variable_diskon = total * diskon;
    pembayaran = total - variable_diskon;
    cout << "pembayaran " << pembayaran << endl;



    int nilai = 75;

if (nilai >= 60) {
    cout << "A";
}
else if (nilai >= 70) {
    cout << "B";
}
else if (nilai >= 60) {
    cout << "C";
}
else {
    cout << "D";
}

//phase 1
    int nilai_UTS;
    cout << "masukkan nilai: " << endl;
    cin >> nilai_UTS;

if (nilai_UTS >= 85) {
    cout << "A";
}
else if (nilai_UTS >= 75) {
    cout << "B";
}
else if (nilai_UTS >= 65) {
    cout << "C";
}
else if (nilai_UTS >= 50) {
    cout << "D";
}
else {
    cout << "E";
}

// phase 2
    int pilihan;
    double angka1, angka2;

    cout << "Pilih opsi kalkulator: " << endl;
    cout << "1. Pertambahan" << endl;
    cout << "2. Pengurangan" << endl;
    cout << "3. Perkalian" << endl;
    cout << "4. Pembagian" << endl;
    cout << "5. Modulo" << endl;
    cout << "Pilih opsi: ";
   cin >> pilihan;

   cout << "Masukkan dua angka: " << endl;
   cin >> angka1 >> angka2;

    switch (pilihan) {
        case 1:
            cout << angka1 + angka2 << endl;
        case 2:
            cout << angka1 - angka2 << endl;
            break;
        case 3:
            cout << angka1 * angka2 << endl;
            break;
        case 4:
            if (angka2 == 0) {
                cout << "Tidak bisa bagi nol woy." << endl;
            } else {
                cout << angka1 / angka2 << endl;
            }
            break;
        case 5:
            if (angka2 == 0) {
                cout << "Tidak bisa modulo nol coks." << endl;
            } else {
                cout << fmod(angka1, angka2) << endl;
            }
            break;
        default:
            cout << "Pilihan tidak tersedia." << endl;
    }


//phase 3
#include <iostream>
#include <string>
using namespace std;


int main() {
   int jumlah, inputNilai, hitungRataRata, tentukanGrade, tampilkanHasil;
   double nilai[3], total = 0, rataRata;
   string grade;
    
    do {
        cout << "Masukkan jumlah mata pelajaran (3 Aja): ";
        cin >> jumlah;

        if (jumlah < 3) {
            cout << "3 mata pelajaran aja dibilangin!" << endl;
        } else if (jumlah > 3) {
            cout << "Maksimal " << 3 << " le, angel kandanane!" << endl;
        }
    } while (jumlah != 3);

    for (int i = 0; i < jumlah; i++) {
        cout << "Masukkan nilai ke-" << i + 1 << ": ";
        cin >> nilai[i];
    }

    total = 0;
    for (int i = 0; i < jumlah; i++) {
        total = total + nilai[i];
    }
    rataRata = total / jumlah;


    if (rataRata >= 85) {
        grade = "A nicee bro";
    } else if (rataRata >= 75) {
        grade = "B okelahh";
    } else if (rataRata >= 65) {
        grade = "C lumayan";
    } else if (rataRata >= 50) {
        grade = "D kureng";
    } else {
        grade = "E DO aja";
    }

    cout << "Hasil Perhitungan Nilai" << endl;
    cout << "Rata-rata : " << rataRata << endl;
    cout << "Grade     : " << grade << endl;

    return 0;
}

//phase 4
#include <iostream>
#include <string>
using namespace std;

enum State {
    IDLE,
    CUCI_BILAS,
    MENGERINGKAN,
    SELESAI
};

State state = IDLE;
string modeCuci[3] = {"Dikit aja (15 mnt)", "Normal (30 mnt)", "Pakaian seminggu (45 mnt)"};
int durasi[3] = {15, 30, 45};
int pilihanMode = 0, i = 0, menu = 0;
bool jalan = true;

int main() {
    while (jalan) {
        if (state == IDLE) {
            cout << "MESIN CUCI" << endl;
            cout << "1. Mulai Mencuci" << endl;
            cout << "0. Matikan Mesin" << endl;
            cout << "Pilih: ";
            cin >> menu;

            if (menu == 1) {
                cout << "Pilih mode cuci:" << endl;
                for (i = 0; i < 3; i++) {
                    cout << (i + 1) << ". " << modeCuci[i] << endl;
                }
                cout << "0. Batal" << endl;
                cout << "Pilih mode: ";
                cin >> menu;

                if (menu >= 1 && menu <= 3) {
                    pilihanMode = menu - 1;
                    cout << "Mode " << modeCuci[pilihanMode] << " dipilih! Gas nyuci & bilas..." << endl;
                    state = CUCI_BILAS;
                } else if (menu == 0) {
                    cout << "Batal nyuci, balik ke IDLE." << endl;
                    state = IDLE;
                } else {
                    cout << "Mode nggak valid, le!" << endl;
                }
            } else if (menu == 0) {
                jalan = false;
            } else {
                cout << "Pilihan nggak valid, bro!" << endl;
            }
        }
        else if (state == CUCI_BILAS) {
            cout << " CUCI dan BILAS " << endl;
            cout << "Sedang mencuci dan membilas dengan mode " << modeCuci[pilihanMode] << " (" << durasi[pilihanMode] << " menit)..." << endl;
            cout << "1. Lanjut ke Mengeringkan" << endl;
            cout << "2. Batalkan & Reset ke IDLE" << endl;
            cout << "Pilih: ";
            cin >> menu;

            if (menu == 1) {
                state = MENGERINGKAN;
            } else if (menu == 2) {
                cout << "Proses dibatalkan, balik ke IDLE." << endl;
                pilihanMode = 0;
                state = IDLE;
            } else {
                cout << "Pilihan nggak valid!" << endl;
            }
        }
        else if (state == MENGERINGKAN) {
            cout << "MENGERINGKAN" << endl;
            cout << "Sedang memutar dan mengeringkan pakaian..." << endl;
            cout << "1. Selesaikan Proses" << endl;
            cout << "Pilih: ";
            cin >> menu;

            if (menu == 1) {
                state = SELESAI;
            } else {
                cout << "Pilihan nggak valid!" << endl;
            }
        }
        else if (state == SELESAI) {
            cout << "SELESAI" << endl;
            cout << "Cucikan " << modeCuci[pilihanMode] << " sudah selesai, silakan angkat pakaian!" << endl;
            pilihanMode = 0;
            state = IDLE;
            cout << "Mesin kembali ke mode IDLE." << endl;
        }
    }

    cout << "Mesin cuci dimatikan." << endl;
    return 0;
}


//phase 5
#include <iostream>
#include <cassert>
using namespace std;

int hargauji[5] = {50000, 100000, 150000, 0, -25000};
int ekspektasidiskon[5] = {0, 10000, 15000, 0, 0};
int jumlahKasus = 5;
int i = 0;

int perhitungandiskon(int Hargatotal) {
    if (Hargatotal < 0) {
        return 0;
    }
    if (Hargatotal >= 100000) {
        return Hargatotal * 10 / 100;
    }
    return 0;
}

void testkalkulator() {
    for (i = 0; i < jumlahKasus; i++) {
        assert(perhitungandiskon(hargauji[i]) == ekspektasidiskon[i]);
    }
    cout << "Semua test case berhasil lolos! Mantap, le!" << endl;
}

int main() {
    testkalkulator();
    return 0;
}





    
