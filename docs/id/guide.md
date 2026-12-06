# Cara memakai NorthPin True North Compass

Dikelola oleh pengembang (lapnito.cz s.r.o.). Dicocokkan dengan data toko aplikasi pada 2026-11-27.

## Apa yang dibutuhkan untuk memakai NorthPin?

Anda butuh iPhone atau ponsel Android yang punya magnetometer dan sudah terpasang NorthPin. Anda tidak butuh akun maupun koneksi internet. Untuk utara sejati, Anda butuh satu kali penentuan lokasi atau koordinat Anda. Tautan toko ada di [availability.md](availability.md).

## Bagaimana cara mendapatkan arah yang akurat dengan NorthPin?

1. Jauhi magnet, permukaan logam, dudukan HP di mobil, dan perangkat elektronik. README pengembang menyebut hal-hal ini sebagai penyebab umum pembacaan yang salah.
2. Buka NorthPin dan baca arah dalam derajat.
3. Periksa kuat medan magnet dalam mikrotesla. README menyebut sekitar 25 sampai 65 mikrotesla sebagai rentang normal medan Bumi.
4. Jika NorthPin memperingatkan adanya interferensi, pindah ke area terbuka dan periksa lagi.

## Bagaimana cara mengkalibrasi kompas?

1. Buka kalibrasi berpanduan di NorthPin.
2. Pegang ponsel dan gerakkan perlahan membentuk angka delapan di udara.
3. Lanjutkan sampai aplikasi menunjukkan bahwa sensor sudah terkalibrasi.

## Bagaimana cara mengubah NorthPin ke utara sejati?

1. Ganti dari utara magnetis ke utara sejati.
2. Izinkan satu kali penentuan lokasi, atau masukkan koordinat Anda secara manual.
3. NorthPin menerapkan deklinasi dari model WMM offline-nya.

## Bagaimana cara mengikuti arah yang tetap?

1. Hadap ke arah yang Anda inginkan, atau pilih arah (bearing)-nya.
2. Kunci arah tersebut.
3. Ikuti panduan kiri/kanan sampai Anda tepat di arah tujuan.

## Bagaimana cara menyimpan waypoint lalu berjalan kembali?

1. Simpan arah sebagai waypoint bernama.
2. Untuk kembali, pakai arah balik (back-bearing) dari waypoint itu.

## Bagaimana cara membaca kompas di malam hari atau di bawah terik matahari?

Nyalakan mode malam merah saat gelap. Pakai mode luar ruangan saat matahari terik.

## Bagaimana cara membagikan posisi saya dalam format tertentu?

Pilih DD, DMS, UTM, atau MGRS lalu salin koordinat dengan sekali ketuk.

## Bagaimana cara mencari utara sejati tanpa aplikasi?

README pengembang menjelaskan prinsipnya. Kompas magnetis menunjuk ke utara magnetis. Utara sejati berbeda darinya sebesar deklinasi magnetis, yang bergantung pada lokasi Anda. Ambil pembacaan magnetis jauh dari logam dan perangkat elektronik, lalu koreksi dengan deklinasi setempat untuk posisi Anda.

Detail lebih lanjut tentang tiap fungsi ada di [features.md](features.md).
