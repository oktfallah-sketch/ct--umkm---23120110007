# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · `<Katalog pakaian thrift>`

**Input:** `<- id_produk (String): kode unik produk.
- id_kategori (String): kode kategori produk.
- nama_produk (String): nama pakaian.
- ukuran (String): ukuran pakaian, misalnya S, M, L, XL.
- harga (Integer): harga pakaian dalam rupiah.
- foto (String): nama atau lokasi file foto produk.
- status (String): status produk, yaitu Tersedia atau Terjual.>`
**Output:** `<- Daftar katalog pakaian thrift yang menampilkan foto, nama produk, ukuran, harga, kategori, dan status.
- Jika belum ada produk: pesan "Belum ada produk yang tersedia."
- Jika data produk gagal dimuat: pesan "Terjadi kesalahan saat memuat katalog.">`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Ambil data produk dari database"]
    I --> D1{"Apakah data produk tersedia?"}
    D1 -- "Ya" --> A1["Tampilkan katalog pakaian"]
    A1 --> A2["Tampilkan foto, nama, ukuran, harga, kategori, dan status"]
    D1 -- "Tidak" --> A3["Tampilkan pesan belum ada produk"]
    A2 --> X(["Selesai"])
    A3 --> X


**Pseudocode**

```text
NAMA_PROSES(input)
  TAMPILKAN_KATALOG()

    ambil seluruh data produk dari database

    jika data produk berhasil dimuat maka
        jika jumlah produk > 0 maka
            untuk setiap produk lakukan
                tampilkan foto produk
                tampilkan nama produk
                tampilkan ukuran
                tampilkan harga
                tampilkan kategori
                tampilkan status
            selesai
        jika tidak
            tampilkan "Belum ada produk yang tersedia"
        selesai
    jika tidak
        tampilkan "Terjadi kesalahan saat memuat katalog"
    selesai

SELESAI

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `<Database belum memiliki produk.>` | `<Sistem menampilkan pesan "Belum ada produk yang tersedia.">` | `<FW1>` |
| K2 | `<Foto produk tidak tersedia.>` | `<Sistem menampilkan gambar pengganti atau placeholder.>` | `<Atribut foto pada model data>` |
| K3 | `<Produk memiliki status Terjual.>` | `<Produk tetap dapat ditampilkan dengan label Terjual dan tidak dianggap tersedia.>` | `<FW3>` |


### FW2 · `<Filter produk berdasarkan ukuran, harga, dan kategori>`

**Input:** `<- ukuran (String): ukuran pakaian yang dipilih.
- harga_min (Integer): batas harga minimum.
- harga_max (Integer): batas harga maksimum.
- id_kategori (String): kategori pakaian yang dipilih.
- status (String): status produk.>`
**Output:** `<- Daftar produk yang sesuai dengan filter ukuran, harga, dan kategori.
- Jika produk ditemukan: sistem menampilkan produk sesuai kriteria.
- Jika tidak ditemukan: pesan "Produk tidak ditemukan."
- Jika harga minimum lebih besar daripada harga maksimum: pesan "Rentang harga tidak valid.">`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Masukkan filter ukuran, harga, dan kategori"]
    I --> D1{"Apakah rentang harga valid?"}
    D1 -- "Tidak" --> A1["Tampilkan pesan rentang harga tidak valid"]
    D1 -- "Ya" --> B["Ambil data produk dari database"]
    B --> C["Periksa ukuran, harga, dan kategori"]
    C --> D2{"Apakah produk sesuai filter?"}
    D2 -- "Ya" --> A2["Tampilkan produk yang cocok"]
    D2 -- "Tidak" --> A3["Tampilkan produk tidak ditemukan"]
    A1 --> X(["Selesai"])
    A2 --> X
    A3 --> X

**Pseudocode**

```text
NAMA_PROSES(input)
FILTER_PRODUK(ukuran, harga_min, harga_max, id_kategori)

    jika harga_min > harga_max maka
        tampilkan "Rentang harga tidak valid"
        selesai
    selesai

    ambil data produk dari database
    buat daftar_produk_kosong

    untuk setiap produk lakukan

        jika produk.status = "Tersedia"
        dan ukuran sesuai filter
        dan harga_min <= produk.harga <= harga_max
        dan kategori sesuai filter maka

            masukkan produk ke daftar_produk_kosong

        selesai

    selesai

    jika jumlah daftar_produk_kosong > 0 maka
        tampilkan daftar produk yang sesuai
    jika tidak
        tampilkan "Produk tidak ditemukan"
    selesai

SELESAI

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `<Pembeli memilih ukuran L, harga Rp50.000–Rp100.000, kategori Hoodie.>` | `<Sistem menampilkan produk yang memenuhi seluruh kriteria tersebut.>` | `<FW1, P2>` |
| K2 | `<Pembeli memasukkan harga minimum lebih besar daripada harga maksimum.>` | `<Sistem menampilkan pesan "Rentang harga tidak valid.">` | `<Aturan validasi FW2>` |
| K3 | `<Tidak ada produk yang sesuai dengan filter.>` | `<Sistem menampilkan pesan "Produk tidak ditemukan.">` | `<FW2>` |
| K4 | `<Pembeli tidak memilih filter kategori.>` | `<Sistem mengabaikan filter kategori dan tetap mencari berdasarkan filter lainnya.>` | `<FW2>` |
| K5 | `<Produk yang sesuai filter ternyata sudah terjual.>` | `<SProduk tidak dimasukkan ke daftar produk yang tersedia.>` | `<FW3>` |

### FW3 · `<Menandai barang yang sudah terjual>`

**Input:** `<- id_produk (String): kode unik produk yang akan diperbarui.
- status (String): status produk, yaitu Tersedia atau Terjual.>`
**Output:** `<- Jika berhasil: pesan "Status produk berhasil diperbarui menjadi Terjual."
- Jika produk tidak ditemukan: pesan "Produk tidak ditemukan."
- Jika produk sudah terjual: pesan "Produk sudah berstatus Terjual."
- Jika gagal menyimpan perubahan: pesan "Gagal memperbarui status produk.">`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Admin memilih produk"]
    I --> B["Ambil data produk berdasarkan ID"]
    B --> D1{"Apakah produk ditemukan?"}
    D1 -- "Tidak" --> A1["Tampilkan produk tidak ditemukan"]
    D1 -- "Ya" --> D2{"Apakah status sudah Terjual?"}
    D2 -- "Ya" --> A2["Tampilkan pesan produk sudah terjual"]
    D2 -- "Tidak" --> C["Ubah status menjadi Terjual"]
    C --> D3{"Apakah perubahan berhasil disimpan?"}
    D3 -- "Ya" --> A3["Tampilkan status berhasil diperbarui"]
    D3 -- "Tidak" --> A4["Tampilkan pesan gagal memperbarui status"]
    A1 --> X(["Selesai"])
    A2 --> X
    A3 --> X
    A4 --> X

**Pseudocode**

```text
NAMA_PROSES(input)
TANDAI_TERJUAL(id_produk)

    cari produk berdasarkan id_produk

    jika produk tidak ditemukan maka
        tampilkan "Produk tidak ditemukan"
        selesai
    selesai

    jika produk.status = "Terjual" maka
        tampilkan "Produk sudah berstatus Terjual"
        selesai
    selesai

    ubah produk.status menjadi "Terjual"

    jika perubahan berhasil disimpan maka
        tampilkan "Status produk berhasil diperbarui menjadi Terjual"
    jika tidak
        tampilkan "Gagal memperbarui status produk"
    selesai

SELESAI

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `<Admin menandai produk yang masih tersedia menjadi Terjual.>` | `<Status produk berhasil berubah menjadi Terjual.>` | `<FW3>` |
| K2 | `<Admin memilih ID produk yang tidak terdaftar.>` | `<Sistem menampilkan pesan "Produk tidak ditemukan.">` | `<Atribut id_produk pada model data>` |
| K3 | `<Admin menandai produk yang sudah terjual kembali.>` | `<Sistem menampilkan pesan "Produk sudah berstatus Terjual.">` | `<FW3>` |
| K4 | `<Database gagal menyimpan perubahan status.>` | `<Sistem menampilkan pesan gagal memperbarui status.>` | `<Aturan validasi FW3>` |


### Uji tangan: FW `<FW2>`

Input yang dicoba: `<- Ukuran: L
- Harga minimum: Rp50.000
- Harga maksimum: Rp100.000
- Kategori: Hoodie
- Status: Tersedia>`

| Langkah | `<variabel 1>` | `<variabel 2>` |
|---|---|---|
| 1 |`<PRD001 – Hoodie Vintage, L, Rp75.000, Hoodie, Tersedia>` |`<Memenuhi semua kriteria>` |
| 2 |`<PRD002 – Kaos Band, M, Rp50.000, Kaos, Tersedia>` |`<Tidak sesuai ukuran dan kategori>` | 
| 3 |`<PRD003 – Jaket Denim, L, Rp120.000, Jaket, Tersedia>` |`<Harga melebihi batas maksimum>` |
| 4 |`<PRD004 – Hoodie Oversize, L, Rp90.000, Hoodie, Terjual>` |`<Status tidak tersedia>` |
| 5 |`<PRD005 – Hoodie Vintage S, S, Rp60.000, Hoodie, Tersedia>` | `<Ukuran tidak sesuai>` |

Output: `<- Nama produk: Hoodie Vintage
- Ukuran: L
- Harga: Rp75.000
- Kategori: Hoodie
- Status: Tersedia>`
