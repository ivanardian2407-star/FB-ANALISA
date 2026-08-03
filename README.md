# Noorman's F&B Control

Aplikasi analisa penjualan & budget F&B Hotel Noorman's Semarang. Satu berkas `index.html`,
tanpa server, tanpa database — semua data sudah tertanam di dalamnya.

## Isi

| Berkas | Keterangan |
|---|---|
| `index.html` | Aplikasi lengkap beserta datanya |
| `README.md` | Berkas ini |

## Menjalankan di komputer sendiri

Klik dua kali `index.html`. Selesai.

## Menaikkan ke Vercel

**Cara cepat (tanpa Git):**

1. Buka https://vercel.com/new
2. Pilih **Deploy** → seret folder ini ke area unggah
3. Vercel mengenali `index.html` sebagai situs statis; tidak perlu pengaturan apa pun
4. Setelah selesai, alamatnya berbentuk `https://nama-proyek.vercel.app`

**Lewat Git (disarankan bila ingin memperbarui data tiap bulan):**

```bash
git init
git add .
git commit -m "F&B Control 2026"
git remote add origin <URL repositori Anda>
git push -u origin main
```

Lalu di Vercel: **Add New → Project → Import** repositori tersebut. Framework Preset: **Other**.
Kosongkan Build Command dan Output Directory.

## Menelusuri transaksi (tab Detail Transaksi)

Untuk melacak satu transaksi sampai ke baris itemnya:

1. Atur **Dari** dan **Sampai** — bebas, tidak harus sebulan penuh. Tombol
   *Ikuti rentang bulan* mengembalikannya mengikuti deretan bulan di kepala halaman.
2. Ketik di kotak pencarian: nomor bill, nama item, ArtNo, atau nama klien banquet.
3. Saring menurut cara bayar: Tunai, QRIS, Kartu Kredit/Debit, atau Charge / Ledger.
4. **Klik satu baris bill** untuk membuka rinciannya — jam tiap item, ArtNo, qty,
   harga satuan, jumlah, baris compliment dan diskon, serta baris pembayarannya.

Tersedia **Ekspor Excel** berisi tiga sheet: *Bill* (satu baris per bill), *Detail Item*
(satu baris per item), dan *Metode Pembayaran*. Juga ada unduhan CSV.

Bill bertanda **Charge / Ledger** tidak punya baris pembayaran di kasir — ditagihkan ke
rekening kamar atau ke perusahaan lewat city ledger. Dari 4.502 bill Januari–Juli,
2.569 dibayar di kasir dan 1.933 masuk ledger. Untuk seluruh bill yang dibayar di kasir,
nilai pembayaran cocok persis dengan total bill.

## Rekap harian per item (tab Record Transaksi)

Tabel matriks: satu baris per item, satu kolom per tanggal, ditambah kolom Total.
Kolom Sabtu dan Minggu diberi latar krem, dan titik berarti tidak ada penjualan hari itu.

Kontrolnya: pilih **Bulan**, ganti isi sel antara **jumlah porsi** dan **nilai penjualan**,
saring kategori, saring **jenis pembayaran** (Tunai, QRIS, Kartu Kredit/Debit, Charge / Ledger),
atau cari nama item / ArtNo. Centang *Tampilkan item tanpa penjualan* bila
ingin melihat seluruh master item termasuk yang nol. Tersedia ekspor Excel dan CSV — baris
judul dan kolom nama item dibekukan agar enak digulir.

Saringan jenis pembayaran bekerja dengan mencocokkan **salah satu** cara bayar pada bill tempat
item itu dijual. Bill yang dilunasi dengan dua cara sekaligus muncul di kedua saringan, jadi
penjumlahan antar cara bayar bisa sedikit melebihi total keseluruhan. Saringan yang sama dipakai
di tab Detail Transaksi, sehingga angka kedua tab selalu sama.

Pengelompokan baris memakai **outlet dan kategori** (Food, Beverage, Other) dengan subtotal
per grup. Pembagian seksi menu seperti *Kick of Kecombrang Taste*, *Quick Bites*, atau
*Appetizer* tidak tersimpan di jurnal POS, jadi tidak bisa dipakai sebagai grup di sini.
Bila seksi menu itu perlu, ArtNo tiap item ada di kolom keempat hasil ekspor Excel, sehingga
bisa dipetakan sendiri di spreadsheet.

## Ekspor & impor Excel (tab Penjualan Item)

**Ekspor Excel** menghasilkan satu berkas `.xlsx` berisi empat sheet, mengikuti filter yang
sedang aktif (rentang bulan, outlet, kategori, kata kunci pencarian):

| Sheet | Isi |
|---|---|
| Rekap Item | Item, outlet, kategori, ArtNo, terjual, jumlah bill, harga rata-rata, revenue, % total, cost/unit, estimasi cost dan margin |
| Revenue per Bulan | Satu baris per item, satu kolom per bulan |
| Qty per Bulan | Jumlah terjual per item per bulan |
| Keterangan | Periode, basis nilai, filter yang dipakai, dan cara mengimpor kembali |

**Impor Excel** menerima berkas hasil ekspor tadi (sudah disunting sekalipun), maupun rekap
buatan sendiri. Yang wajib ada: kolom **ArtNo** dan **Outlet**, ditambah salah satu dari

- kolom bulan berjudul nama bulan — `Januari`, `Februari`, … — berisi nilai revenue, atau
- kolom **Bulan** tersendiri, ditambah kolom **Revenue** dan/atau **Terjual**

Dua pengaman berjalan otomatis:

- Baris rekap untuk bulan yang **jurnal transaksinya sudah dimuat** akan dilewati, karena
  menambahkannya berarti menghitung dua kali. Aplikasi menyebutkan bulan mana yang dilewati.
- Impor ulang rekap untuk periode yang sama **mengganti** angka lama, bukan menumpuknya.

Rekap tidak memuat nomor bill dan jam transaksi, jadi tab Pola Waktu dan angka rata-rata per
bill tidak mencakup baris hasil impor rekap. Untuk analisa penuh, muat jurnal transaksinya.

## Menambah data bulan berikutnya

1. Buka tab **Data & Upload**
2. Seret berkas rekapan Agustus — bisa `.csv`, `.xlsx`, atau `.txt` hasil *save as text* dari POS
3. Angka langsung masuk; pilih bulannya di deretan bulan paling atas
4. Klik **Unduh dataset gabungan (JSON)**

Unggahan bersifat sementara — hilang saat halaman ditutup. Agar permanen untuk semua orang,
buka `index.html` dengan editor teks, cari `const DATA = {`, dan ganti objek JSON itu dengan isi
berkas hasil unduhan tadi. Simpan, `git push`, Vercel akan otomatis memperbarui.

Kolom yang dikenali: Date, Bill-No, ArtNo, Description, Department, Qty, Amount, Time.
Baris pembayaran (Cash, Credit Card, QRIS) dibuang otomatis; baris compliment dan diskon
dipisahkan sendiri, tidak dihitung sebagai pendapatan.

## Catatan angka

Dua sumber angka disajikan terpisah karena memang mengukur hal berbeda:

- **POS** — jurnal transaksi kasir De'Jawis, Room Service, Banquet (1 Jan – 31 Jul 2026)
- **Laporan keuangan** — baris budget dan aktual dari Budget vs Achievement F&B

Rekonsiliasi POS ke net revenue sudah diuji cocok sampai rupiah terakhir terhadap berkas
*Sales vs Cost Analysis* per 31 Juli 2026:

```
(gross POS − compliment − diskon) ÷ 1,21 = net revenue
```

Selisih terhadap baris *Food De'Jawis Restaurant* di laporan budget wajar, karena baris itu juga
menyerap pendapatan sarapan dan alokasi paket kamar yang tidak melewati kasir outlet.
