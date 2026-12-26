# Data perda BPHTB

File `bphtb.json` dibaca otomatis oleh aplikasi Kalkulator BPHTB. File ini bersifat publik dan hanya berisi ketentuan perda, tanpa data pengguna.

## Memasang di GitHub Pages (sekali saja)

1. Buat akun di github.com bila belum punya.
2. Buat repository baru bernama `data-perda`, pilih **Public**.
3. Pilih **Add file > Upload files**, unggah `bphtb.json` dan `README.md`, lalu **Commit changes**.
4. Buka **Settings > Pages**. Di bagian Branch pilih `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu beberapa menit, lalu buka `https://permeisetyo.github.io/data-perda/bphtb.json`. Bila isi datanya tampil, pemasangan selesai.

Jangan mengganti nama akun, nama repository, atau nama file setelah aplikasi dirilis, karena alamatnya tertanam di aplikasi.

## Memperbarui data

1. Ubah angka daerah yang berubah.
2. **Naikkan `versi`.** Bentuknya tahun, bulan, tanggal, dan nomor urut dua angka, misalnya `2027020101`. Aplikasi hanya mengambil data yang versinya lebih besar.
3. Sesuaikan `tanggal`, misalnya `2027-02-01`.
4. Simpan dengan **Commit changes**. Aplikasi mengambilnya saat dibuka berikutnya, setelah GitHub Pages selesai memperbarui.

Bila terlanjur salah, betulkan angkanya lalu naikkan `versi` lagi.

## Arti kolom

| Kolom | Isi |
| --- | --- |
| `id` | Kode daerah, huruf kecil. Jangan diganti setelah dipakai. |
| `nama` | Nama yang tampil di aplikasi |
| `kata` | Kata kunci pencarian, dipisah spasi |
| `perda`, `pasal` | Dasar NPOPTKP dan tarif |
| `npoptkp` | NPOPTKP perolehan pertama, dalam rupiah, tanpa titik |
| `npoptkp_waris` | NPOPTKP waris dan hibah wasiat keluarga |
| `tarif` | Tarif dalam persen, pakai titik untuk desimal, misalnya `2.5` |
| `tarif_waris` | Tarif khusus waris dalam persen, atau `null` bila sama |
| `hibah_wasiat_tersendiri` | `true` bila hibah wasiat tidak ikut tarif khusus waris |
| `status` | `ok` = terbaca dari perda, `cek` = perlu dicek ulang |
| `catatan` | Catatan singkat, boleh kosong (`""`) |
| `sumber` | Alamat situs JDIH resmi tanpa `https://`, harus berakhiran `.go.id`, misalnya `jdih.padang.go.id` |

Daerah baru cukup ditambahkan sebagai entri baru.

**Menarik daerah.** Bila perda suatu daerah berubah dan angka barunya belum terbaca, hapus entrinya lalu naikkan `versi`. Daerah itu keluar dari daftar aplikasi, dan pengguna yang sedang memakainya diarahkan mengisi sendiri. DKI Jakarta tidak bisa ditarik karena menjadi pilihan awal aplikasi.

## Pengaman di aplikasi

Seluruh file ditolak, dan data lama tetap dipakai, bila ada satu saja:

- NPOPTKP di bawah Rp80 juta, NPOPTKP waris di bawah Rp300 juta, atau tarif di atas 5% (batas UU HKPD);
- kolom yang hilang, `id` ganda, atau format yang salah;
- teks yang memuat `<`, `>`, `&`, atau tanda kutip.

Kesalahan yang masih dalam batas itu tidak terdeteksi, jadi angka tetap perlu dicek ke naskah perda.
