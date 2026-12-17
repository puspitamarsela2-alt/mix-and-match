# Fashion Mix & Match

Mini game berbasis HTML, CSS, dan JavaScript. Jalankan dengan mengunggah seluruh isi folder ini ke Vercel (atau hosting statis lain).

## Isi
- `index.html` — aplikasi game.
- `assets.json` — daftar desain; menambahkan desain baru cukup menambahkan entri baru di sini dan file PNG ke folder kategori terkait.
- `assets/` — gambar PNG transparan dari PDF sumber 49 halaman.

## Cara menjalankan
1. Ekstrak ZIP.
2. Pastikan `index.html`, `assets.json`, dan folder `assets` berada dalam satu folder utama.
3. Unggah folder project ke GitHub lalu import repository ke Vercel, atau deploy folder ini melalui layanan hosting statis.
4. Buka URL hasil deploy.

## Kategori aset
`TOPS`, `PANTS`, `SKIRTS`, `DRESSES`, `SLEEVE_DECORATIONS`, `SHOES`, `HAIR_ACCESSORIES`, `HATS` (topi), `GLASSES`, `NECKLACES`, dan `ACCESSORIES_REVIEW` (item yang perlu dicek kategorinya). `BASE_POSE` berisi model utama.

## Sistem game
- Spin memilih satu tema secara acak dari Casual & Chic, Feminine & Trendy, atau Elegant & Glamour.
- Tantangan berdurasi 60 detik. Tombol Selesaikan Style memberi 3 poin untuk tema yang belum pernah mendapat poin pada sesi tersebut.
- Free Play terbuka setelah satu tantangan diselesaikan; semua item dapat dipilih tanpa tema dan timer.
- Ulang Kembali mereset skor dan progres sesi, lalu pemain harus Spin lagi.
- Save menyimpan outfit terakhir di `localStorage` browser, bukan mengunduh gambar. Data tersimpan pada browser/perangkat yang sama.

## Menambah desain baru
1. Simpan gambar PNG transparan ke folder kategori yang sesuai, misalnya `assets/TOPS/`.
2. Buka `assets.json`, tambahkan objek baru dengan format:

```json
{
  "id": "top_50",
  "name": "Atasan baru",
  "category": "TOPS",
  "src": "assets/TOPS/top_50.png",
  "page": 50
}
```

3. Pastikan `id` unik dan nama kategori sama persis dengan kategori yang tersedia. Deploy ulang.

## Catatan penyesuaian gambar
Posisi overlay awal dibuat berdasarkan proporsi base pose dari PDF. Karena beberapa halaman sumber memiliki ukuran/crop berbeda, beberapa pakaian atau aksesori mungkin masih perlu penyesuaian posisi dan skala di CSS pada class `.overlay` (top, pants, skirt, dress, sleeve, shoes, hair, glasses, necklace). Item di folder `ACCESSORIES_REVIEW` ditampilkan sebagai lapisan umum dan perlu diklasifikasikan sebelum dipakai.

## Mengatur posisi per gambar
Jika satu gambar masih bergeser, tambahkan `pos` pada entri itu di `assets.json` (persen terhadap area model):

```json
"pos": { "x": 14, "y": 16, "w": 72, "h": 30 }
```
`x` geser kanan, `y` geser turun, `w` lebar, `h` tinggi. Item topi lama harus diubah ke `"category": "HATS"`.
