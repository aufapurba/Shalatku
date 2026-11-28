Sealed interface lebih baik daripada tiga boolean isLoading, isError, dan isSuccess 
karena hanya mengizinkan satu keadaan pada satu waktu, sedangkan tiga boolean memungkinkan 
kombinasi yang mustahil, misalnya loading dan error sekaligus. 
Dengan when tanpa else, kompiler memaksa kita menangani semua keadaan, 
sehingga menambah keadaan baru tanpa menanganinya akan gagal dikompilasi. 
Selain itu, tiap keadaan membawa datanya sendiri (daftar waktu untuk Success, pesan untuk Error), 
jadi tidak ada data yang tertinggal atau tidak sinkron.
# Tugas Meeting 17: Navigation Compose di SalatKu

Pada tugas ini aplikasi SalatKu ditambah Jetpack Navigation Compose. Tab Tracker sekarang punya NavHost sendiri dengan dua tujuan: daftar sholat (`Home`) dan layar detail (`PrayerDetail`). Bottom Navigation Bar dan `when (selected)` di `MainActivity` sengaja tidak diubah, karena itu bagian Meeting 18.

## Yang dikerjakan

**Dependency.** Ditambahkan `navigation-compose` dan `kotlinx-serialization-json` di `gradle/libs.versions.toml` dan `app/build.gradle.kts`, serta plugin `org.jetbrains.kotlin.plugin.serialization` di kedua file `build.gradle.kts`.

**Route type-safe.** File `Destinations.kt` berisi `object Home` dan `data class PrayerDetail(val name: String)`, keduanya diberi anotasi `@Serializable`. Karena itu pindah layar cukup dengan `navController.navigate(PrayerDetail(name))`, tanpa menyusun string route.

**Layar detail.** `PrayerDetailScreen.kt` menampilkan nama dan jam sholat, ditambah tombol Back. Kalau sholat dengan nama itu tidak ditemukan, yang tampil adalah teks "Prayer not found".

**NavHost di tab Tracker.** `TrackerTab.kt` berisi `TrackerTabWithDetail`, yang membuat `NavController` dan `NavHost`. Argumen dibaca di layar detail dengan `backStackEntry.toRoute<PrayerDetail>()`, lalu sholatnya dicari lewat helper `getPrayerByName`. Tombol Back memanggil `popBackStack()`.

**Perubahan di file lama.** `TrackerScreen` mendapat parameter baru `onPrayerClick`, dan teks nama sholat dibuat bisa diklik. Yang diklik hanya teksnya, bukan checkbox, supaya fitur centang tetap berjalan. Di `MainActivity`, cabang `1 ->` sekarang memanggil `TrackerTabWithDetail`.

## Hasil pengujian Task E

| No | Aksi | Hasil nyata |
|----|------|-------------|
| 1 | Buka tab Tracker | Daftar lima sholat tampil seperti sebelumnya, lengkap dengan checkbox dan tombol Clear all. |
| 2 | Tap nama sholat (Subuh) | Muncul layar detail berisi "Subuh", jam 04:35, dan tombol Back. |
| 3 | Tap Back | Kembali ke daftar Tracker. |
| 4 | Tap sholat lain (Dzuhur) | Detail menampilkan Dzuhur dengan jam 11:50, bukan data Subuh sebelumnya. |
| 5 | Dari layar detail pindah ke tab Home, lalu kembali ke tab Tracker | Tidak crash. Saat kembali ke Tracker, yang tampil adalah daftar sholat, bukan layar detail terakhir. |
| 6 | Centang sholat, lalu buka dan tutup detailnya | Status centang tetap sama setelah detail dibuka dan ditutup. |

## Catatan soal skenario 5

Saat pindah tab, cabang `when (selected)` untuk Tracker keluar dari komposisi, sehingga `NavController` di dalamnya ikut dibuang. Ketika Tracker dipilih lagi, NavHost dibuat ulang dan mulai dari `Home`. Karena itu posisi di layar detail tidak terjaga. Ini kekurangan yang memang diketahui dari NavHost bersarang, dan akan teratasi kalau navigasi tingkat atas dipindah ke satu NavController di Meeting 18.

Status centang tidak ikut hilang karena disimpan di `SalatKuViewModel`, bukan di NavHost.

## Video pengujian
Link video: https://drive.google.com/drive/folders/1n9S9evopTUS22iEPOVtZDSOcNIq0GpjC?usp=sharing