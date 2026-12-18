# Multi Museng

Aplikasi Multi Login muse.ai — banyak akun Muse dalam satu aplikasi Android, sesi tiap profil terpisah penuh.

![Multi Museng](https://raw.githubusercontent.com/yogiekw/multi-museng/main/result.jpg)

## Fitur

- Maksimal 8 profil akun muse.ai, cookie dan sesi login terpisah per profil
- Proxy per profil: HTTP dan SOCKS5, dengan atau tanpa username/password
- Koleksi proxy gratis semua negara sekali ketuk, tersimpan di katalog per negara
- Pilih proxy per negara dengan nama Bahasa Indonesia, misalnya Amerika Serikat (US)
- Otomatis tes dan pasang proxy yang RUNNING dan negaranya cocok
- Tanda status RUNNING / TIDAK RUNNING / NEGARA TIDAK COCOK
- Cek IP keluar lewat ip-info.com (negara, kota, ISP) atau api.ipify.org
- Katalog proxy: impor TXT, ekspor terenkripsi
- Unduhan masuk ke Download/MultiMuseng, termasuk unduhan blob dari chat
- PIN dan sidik jari, tema terang/gelap, ukuran teks, mode desktop
- Catatan per profil dan backup profil JSON
- Update langsung dari aplikasi lewat manifest di repo ini

## Cara pakai

1. Pasang APK terbaru dari repo ini.
2. Ketuk Tambah profil, beri nama, lalu buka profilnya.
3. Login email di halaman resmi muse.ai di dalam profil itu.
4. Untuk proxy: tahan lama kartu profil, pilih Pilih proxy per negara, ketuk negara, lalu Otomatis.
5. Untuk koleksi proxy gratis: Pengaturan, Ambil proxy gratis semua negara.
6. Untuk update: Pengaturan, Cek update.

## Keamanan

- Login selalu manual di halaman resmi muse.ai
- Aplikasi tidak menyimpan atau mengekspor cookie akun
- Tidak ada klik persetujuan otomatis dan tidak ada OTP lewat aplikasi
- Kredensial proxy tersimpan terenkripsi Android Keystore di HP pengguna
- Data profil dan sesi tersimpan lokal di HP pengguna, tanpa server Multi Museng
- Update hanya dipasang bila SHA-256 cocok dan tanda tangannya sama

## Catatan

Proxy gratis publik dioperasikan pihak tak dikenal dan banyak yang cepat mati. Jangan login pertama kali lewat proxy gratis; selalu cek tanda RUNNING dan negara cocok. Multi-akun dapat tunduk pada ketentuan layanan muse.ai.
