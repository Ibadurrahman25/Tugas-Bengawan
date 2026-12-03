# Misi Loiter 200 m, Trainer (ArduPlane, SITL)

Misi simulasi untuk wahana sayap tetap tipe trainer. Lepas landas, terbang 200 meter dari titik lepas landas, loiter, lalu kembali dan mendarat di titik yang sama.

Yang diserahkan dua berkas, bukan skrip kode:

- `missions/loiter-200.waypoints`, daftar perintah yang dijalankan autopilot (format QGC WPL 110).
- `missions/trainer-loiter.param`, parameter yang membuat misi itu muat di dalam batas terbang.

## Kenapa angkanya begini

Kecepatan jelajah 10,5 m/s. Pada batas kemiringan 30 derajat, jari-jari belok minimumnya sekitar 20 m. `WP_LOITER_RAD` diisi 80 m, jadi lingkaran loiter jauh di atas batas belok, bukan mepet.

Pusat loiter ada 200 m di utara titik lepas landas. Tepi luar lingkaran jatuh di 280 m dari home. Pagar lingkaran disetel 350 m, menyisakan 70 m. Angin yang mendorong pesawat keluar dari lingkaran masih punya ruang sebelum menyentuh pagar.

Ketinggian misi 40 m, plafon pagar 50 m. Selisih 10 m itu cadangan, bukan ruang yang dipakai.

Timer loiter 480 detik. Penghitung baru berjalan setelah pesawat sampai di lingkaran, bukan sejak lepas landas. Sisa waktu dua menit untuk menanjak dan kembali, sehingga total di udara sekitar 10 menit.

## Isi misi

| # | Perintah | Posisi | Alt | Keterangan |
|---|----------|--------|-----|------------|
| 0 | Home | -35.363261, 149.165230 | 584 m AMSL | Home bawaan SITL (CMAC). Bukan perintah yang diterbangkan. |
| 1 | TAKEOFF | 0, 0 | 40 m | Menanjak dari posisi saat ini. Pitch minimum 15 derajat. |
| 2 | LOITER_TIME | 200 m utara home | 40 m | 480 detik, arah searah jarum jam. |
| 3 | LAND | home | 0 | Mendarat di titik lepas landas. |

Koordinat di berkas mengikuti home bawaan SITL Mission Planner. Kalau simulasi dimulai di lokasi lain, home harus digeser. Lihat bagian di bawah.

## Menjalankan

1. Buka Mission Planner, tab Simulation, pilih model Plane. Tunggu sampai terhubung ke SITL.
2. Tab CONFIG, Full Parameter List. Load `missions/trainer-loiter.param`, lalu Write Params. Pesawat harus dalam keadaan disarm.
3. Tab PLAN. Load WP File, pilih `missions/loiter-200.waypoints`.
4. Write WPs, lalu Read WPs. Yang terbaca balik harus 3 perintah: TAKEOFF, LOITER_TIME 480 detik di 40 m, LAND di home. Kalau berbeda, yang tersimpan di flight controller yang berlaku.
5. Cek pagar. Di Full Parameter List, `FENCE_ENABLE` 1, `FENCE_RADIUS` 350, `FENCE_ALT_MAX` 50. Pagar yang hanya digambar di peta belum aktif.
6. Geser throttle ke nol, arm, lalu ganti mode ke AUTO.

## Kalau home simulasi bukan CMAC

Berkas misi ini memakai home bawaan SITL, -35.363261, 149.165230. Kalau Simulation dimulai di lokasi lain, jangan pakai koordinat ini.

Di PLAN, klik kanan peta di titik home, catat lat/lon-nya. Pusat loiter ada 200 m di utara home. Di lintang Canberra itu sekitar 0,001797 derajat lintang; geserannya berubah mengikuti lintang, jadi jangan menyalin selisih ini ke lokasi lain. Hitung ulang, atau taruh perintah LOITER_TIME manual di peta pada jarak 200 m, lalu Save WP File menimpa berkas ini.

Alt home di baris 0 (584) juga ikut lokasi. Baris perintah tetap frame 3, relatif terhadap home, jadi alt 40 dan 0 tidak perlu diubah.

## Batasan

- `LOITER_TIME` di Plane mengabaikan besar jari-jari yang ditulis di baris misi. Ukuran lingkaran hanya diatur `WP_LOITER_RAD`. Tanda di kolom arah tetap dipakai: positif searah jarum jam.
- Jangan menaruh waypoint lain di antara loiter dan land. Jarak 200 m ini yang memberi ruang untuk keluar dari lingkaran sebelum menurun.
- `RTL_ALTITUDE` disetel 40, di bawah `FENCE_ALT_MAX` 50. Tanpa ini, mode RTL bisa menanjak melewati plafon pagar.
- Berkas ini untuk simulasi. Jangan diunggah ke flight controller yang tersambung ke pesawat sungguhan tanpa diperiksa ulang terhadap lokasi lapangan.
