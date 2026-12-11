# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | `<5>` | `<J02, J04, J05>` | `<Decomposition, Pattern Recognition, Abstraction, Algorithm Design, Evaluation>` |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · `<Mengisi data wawancara narasumber>`

**Tanggal:** `<11 Desember 2026 (sesuaikan jika berbeda), minggu PTS.>`

**Tujuan:** `Mengetahui fitur wajib dan fitur bonus pada studi kasus UMKM nomor 17, yaitu Toko Pakaian Thrift, untuk digunakan dalam penyusunan README dan rancangan sistem.>`

**Prompt:**

> (tool AI: `<ChatGPT>`) `<Saya nomor 17, tolong bantu saya mengerjakan tugas ini.>`

**Ringkasan jawaban AI:** `<AI membantu mengidentifikasi studi kasus nomor 17 sebagai Toko Pakaian Thrift. AI menjelaskan permasalahan utama dan membedakan fitur wajib dengan fitur bonus. Fitur wajibnya adalah katalog dengan filter ukuran, harga, kategori, dan tanda barang terjual. Fitur bonusnya adalah wishlist dan pemesanan melalui WhatsApp otomatis.>`

**Penilaian saya:** `<benar>`

**Koreksi & alasan:** `<Saya memeriksa kembali file Excel Project by Use Case UMKM(1).xlsx, pada sheet studi-kasus, baris nomor 17.
Hasil pemeriksaan menunjukkan:
- UMKM: Toko pakaian thrift.
- Masalah: Setiap barang unik, sulit dicari pembeli.
- Fitur wajib: Katalog dengan filter ukuran/harga/kategori, tandai terjual.
- Fitur bonus: Wishlist + pesan via WhatsApp dengan detail barang otomatis.
Jawaban AI sesuai dengan informasi pada Excel sehingga dapat digunakan sebagai dasar pengembangan proyek.

Koreksi tidak diperlukan. Hasil identifikasi digunakan pada README proyek bagian fitur wajib dan fitur bonus.>`

**Pilar CT:** `<Decomposition>`


#### J02 · `<Mengisi data wawancara narasumber>`
**Tanggal:** `<11 Desember 2026 (sesuaikan jika berbeda), minggu PTS.>`

**Tujuan:** `<Mendapatkan contoh pertanyaan dan jawaban wawancara untuk tiga narasumber toko pakaian thrift, yaitu pemilik, admin katalog, dan pelanggan.>`

**Prompt:**

> (tool AI: `<ChatGPT>`) `<Tolong buatkan contoh isinya gimana saya no 17.>`

**Ringkasan jawaban AI:** `<AI membuat tiga contoh narasumber beserta lima pertanyaan dan jawaban untuk setiap narasumber. AI juga memberikan contoh kutipan langsung mengenai kesulitan pengelolaan stok, pencarian pakaian, dan informasi barang yang sudah terjual.>`

**Penilaian saya:** `<kurang>`

**Koreksi & alasan:** `<Jawaban AI awalnya memberikan contoh jawaban dan kutipan langsung yang terlihat seperti hasil wawancara nyata. Padahal, proyek saya menggunakan jalur narasumber simulasi. Setelah diperiksa, saya perlu membedakan data simulasi dengan hasil wawancara sebenarnya.
Koreksi yang benar:
- N1 adalah pemilik atau penjual toko pakaian thrift (simulasi).
- N2 adalah admin katalog atau penjaga toko pakaian thrift (simulasi).
- N3 adalah pembeli atau pelanggan toko pakaian thrift (simulasi).
- Seluruh jawaban dan kutipan harus diberi keterangan simulasi.
- Tidak boleh menyatakan narasumber memberikan izin nyata karena wawancara tidak dilakukan secara langsung.
Bukti pemeriksaan dapat dilihat pada tabel bagian 3, yang mencantumkan keterangan (simulasi) dan realisasi Simulasi disusun.

Koreksi digunakan pada file docs/01-data-lapangan.md.>`

**Pilar CT:** `<Evaluation>`

#### J03 · `<Menentukan pohon masalah toko thrift>`
**Tanggal:** `<11 Desember 2026 (sesuaikan jika berbeda), minggu PTS.>`

**Tujuan:** `<Membuat pohon masalah berdasarkan permasalahan utama UMKM nomor 17 untuk digunakan pada dokumen analisis masalah.>`

**Prompt:**

> (tool AI: `<ChatGPT>`) `<Tolong buatkan contoh isinya gimana saya no 17.>`

**Ringkasan jawaban AI:** `<AI membuat pohon masalah dengan tiga cabang utama, yaitu informasi produk belum terstruktur, proses pencarian pakaian kurang efektif, dan informasi ketersediaan barang kurang jelas. AI juga memberikan contoh penyebab dan bukti dari narasumber N1, N2, dan N3.>`

**Penilaian saya:** `<benar dengan pemeriksaan.>`

**Koreksi & alasan:** `<Saya memeriksa kesesuaian pohon masalah dengan data lapangan simulasi.

Hasil pemeriksaan:
1. N1 menjelaskan pengelolaan stok dan perbedaan ukuran pakaian.
2. N2 menjelaskan proses penyusunan katalog dan pemeriksaan stok.
3. N3 menjelaskan kesulitan mencari pakaian berdasarkan ukuran, harga, dan kategori.
Ketiga cabang masalah sudah memiliki hubungan dengan kebutuhan fitur wajib.

Hasil analisis digunakan pada dokumen docs/02-problem-analysis.md.>`

**Pilar CT:** `<Pattern Recognition>`

#### J04 · `<Membuat model data dan ERD>`
**Tanggal:** `<11 Desember 2026 (sesuaikan jika berbeda), minggu PTS.>`

**Tujuan:** `<Membuat rancangan model data dan ERD untuk sistem katalog pakaian thrift berdasarkan fitur wajib dan atribut yang dibutuhkan.>`

**Prompt:**

> (tool AI: `<ChatGPT>`) `<olong isi bagian pola, model data, dan yang sengaja diabaikan untuk kasus toko pakaian thrift nomor 17.>`

**Ringkasan jawaban AI:** `<AI memberikan dua entitas utama, yaitu KATEGORI dan PRODUK. AI juga membuat hubungan satu ke banyak antara kategori dan produk serta memberikan atribut seperti ID produk, nama produk, ukuran, harga, foto, dan status.>`

**Penilaian saya:** `<kurang>`

**Koreksi & alasan:** `<AI membuat hubungan dan atribut model data berdasarkan asumsi rancangan, bukan seluruhnya berdasarkan data yang sudah terbukti dari narasumber atau ketentuan Excel.

Saya melakukan pemeriksaan kembali dengan fitur wajib nomor 17.

Koreksi yang perlu diperhatikan:
- id_produk digunakan sebagai identitas unik produk.
- id_kategori digunakan untuk menghubungkan produk dengan kategori.
- ukuran digunakan untuk filter ukuran.
- harga digunakan untuk filter harga.
- status digunakan untuk membedakan produk tersedia dan terjual.
- Hubungan satu kategori dengan banyak produk merupakan keputusan desain yang harus dipastikan sesuai kebutuhan sistem.
Bukti pemeriksaan dilakukan dengan mencocokkan setiap atribut dengan kebutuhan FW1, FW2, dan FW3.

Koreksi digunakan pada file docs/03-model-data.md.>`

**Pilar CT:** `<Abstraction>`

#### J05 · `<Membuat algoritma dan uji tangan FW2>`
**Tanggal:** `<11 Desember 2026 (sesuaikan jika berbeda), minggu PTS.>`

**Tujuan:** `<Membuat algoritma filter produk berdasarkan ukuran, harga, dan kategori serta melakukan pengujian menggunakan beberapa contoh produk.>`

**Prompt:**

> (tool AI: `<ChatGPT>`) `<Tolong isi uji tangan FW2. Input yang dicoba, tabel langkah, variabel, dan output.>`

**Ringkasan jawaban AI:** `<AI memberikan contoh pengujian dengan lima produk pakaian thrift. AI menggunakan filter ukuran L, harga Rp50.000 sampai Rp100.000, kategori Hoodie, dan status Tersedia. Hasilnya hanya satu produk yang memenuhi kriteria, yaitu Hoodie Vintage seharga Rp75.000.>`

**Penilaian saya:** `<kurang>`

**Koreksi & alasan:** `<AI menambahkan status Tersedia sebagai kriteria filter FW2. Padahal berdasarkan Excel nomor 17, fitur FW2 hanya mencakup filter ukuran, harga, dan kategori. Status barang terjual merupakan fitur wajib tersendiri, yaitu FW3.

Saya memeriksa kembali lima data produk pada contoh uji tangan:
Produk	Ukuran	Harga	Kategori	Status
Hoodie Vintage	L	75.000	Hoodie	Tersedia
Kaos Band	M	50.000	Kaos	Tersedia
Jaket Denim	L	120.000	Jaket	Tersedia
Hoodie Oversize	L	90.000	Hoodie	Terjual
Hoodie Vintage S	S	60.000	Hoodie	Tersedia

Hasil pemeriksaan menunjukkan:
- Jika hanya memakai filter ukuran, harga, dan kategori, terdapat dua produk yang cocok.
- Jika ditambahkan aturan status Tersedia, hanya satu produk yang ditampilkan.
Dengan demikian, koreksi algoritmanya adalah memisahkan proses filter FW2 dan aturan ketersediaan FW3. Jika sistem hanya menampilkan barang yang tersedia, aturan tersebut harus ditulis sebagai aturan tambahan yang terhubung dengan FW3, bukan sebagai kriteria filter utama FW2.

Koreksi digunakan pada file docs/04-algorithm.md dan hasil pengujian dicatat pada docs/05-testing.md.>`

**Pilar CT:** `<Evaluation>`

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
