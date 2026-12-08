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


---

# Tugas Meeting 18: Pola Navigasi Multi-Layar

Navigasi tingkat atas SalatKu sekarang memakai satu `NavHost` yang menggerakkan `NavigationBar` dan layar detail sekaligus. Mekanisme lama `when (selected)` beserta `rememberSaveable` sudah dihapus, begitu juga `TrackerTabWithDetail` dari Meeting 17.

## Yang dikerjakan

**Task A: lima route.** `Destinations.kt` berisi `Home`, `Tracker`, `Tasbih`, `Log` (semuanya `object`), dan `PrayerDetail(name)` (`data class`), semuanya `@Serializable`. Nama `Log` tidak bentrok dengan `android.util.Log` karena kelas itu tidak di-import di project ini, jadi namanya dipertahankan dan tidak perlu alias atau pergantian nama.

**Task B: satu NavHost tingkat atas.** `ShalatkuApp` dipindah ke `AppNavigation.kt`. `NavigationBar` menandai item aktif dengan `hasRoute` dan disembunyikan saat tujuan sekarang adalah `PrayerDetail`. Pindah tab dilakukan lewat `navigateToTopLevel`, yang memakai `popUpTo(Home) { saveState = true }`, `launchSingleTop = true`, dan `restoreState = true`. Keempat tab dan `PrayerDetail` terdaftar sebagai `composable<T>` di NavHost yang sama.

**Task C: NavHost bersarang dihapus.** `TrackerTab.kt` yang berisi `TrackerTabWithDetail` dihapus, dan `getPrayerByName` dipindah ke `AppNavigation.kt`. `PrayerDetail` sekarang menjadi tujuan di NavHost tingkat atas, bukan di dalam isi tab Tracker.

**Tambahan: tab Log.** Project sebelumnya baru punya tiga tab, jadi dibuat `LogScreen.kt` sederhana yang menampilkan status salat hari ini (sudah atau belum) dari `donePrayers`. `MainActivity.kt` kini hanya memanggil `ShalatkuApp()`. Fungsi `ShalatkuApp` dipindah ke file lain karena import ikon `Home` di `MainActivity` bentrok dengan route `Home`.

## Hasil pengujian back-stack (Task D)

| No | Aksi | Hasil nyata |
|----|------|-------------|
| 1 | Buka aplikasi | Home tampil dan item Home terpilih di Navigation Bar. |
| 2 | Tap Tracker, lalu Tasbih, lalu Home | Layar berganti sesuai tab yang diketuk dan item terpilih mengikuti. |
| 3 | Di Tracker, tap baris sholat | Layar detail menampilkan sholat itu dan Navigation Bar hilang. |
| 4 | Tap Back | Kembali ke Tracker dan Navigation Bar muncul lagi. |
| 5 | Tap sholat yang berbeda | Detail menampilkan sholat yang baru, bukan yang sebelumnya. |
| 6 | Tap tab Tracker berulang kali, lalu tekan Back sistem | Langsung kembali ke Home, tidak ada entri Tracker berulang di back stack. |
| 7 | Centang sholat di Tracker, pindah ke Home, kembali ke Tracker | Status centang tetap tersimpan. |

Status centang di skenario 7 bertahan karena disimpan di `SalatKuViewModel`, bukan di layar atau NavHost.

## Justifikasi pola navigasi (Task E)

Navigation Bar masih tepat untuk SalatKu sekarang karena jumlah tujuan tingkat atasnya ada 4 (Home, Tracker, Tasbih, Log), masih di dalam rentang 3-5 pada tabel, dan keempatnya dibuka sering, hampir setiap hari, sehingga perlu mudah dijangkau di layar HP. Kalau versi proyek kelompok tumbuh menjadi 7-8 bagian, baris yang berlaku bergeser ke Navigation Drawer (5+ item), karena jumlahnya melewati batas atas Navigation Bar (5) sebanyak 2-3 item. Dalam kasus itu saya tidak akan menaruh semuanya di bar, melainkan menyisakan Home, Tracker, Tasbih, dan Log di Navigation Bar dan memindahkan bagian yang jarang dibuka, misalnya Settings, Help, dan Archive, ke Drawer. Pembagian ini berdasarkan frekuensi penggunaan, bukan sekadar jumlah: bagian harian tetap satu ketukan dari layar mana pun, sedangkan bagian yang dibuka sesekali tidak perlu memakai ruang permanen di bar.

## Video pengujian

Link video: https://drive.google.com/drive/folders/1ldcQISMxVx7VYUUe13i5RpRuhbQuUUT2?usp=sharing

---

# Tugas Meeting 19: Coroutines dan Pemuatan Data Asinkron

Daftar waktu sholat sekarang bisa dimuat secara asinkron dengan simulasi jaringan, memakai suspend function, `viewModelScope.launch`, `Dispatchers.IO`, `coroutineScope` dengan `async`, pembatalan `Job`, dan penanganan error.

## Yang dikerjakan

**Task A: repository.** `data/PrayerRepository.kt` berisi tiga suspend function, yaitu `getPrayers()` (delay 2 detik), `getPrayersWithFailure()` (delay 1 detik lalu melempar `IOException`), dan `getReminder()` (delay 1 detik). Ketiganya berjalan di `Dispatchers.IO` lewat `withContext`.

**Task B: state.** `SalatKuUiState` mendapat tiga field baru dengan nilai awal aman: `isLoading`, `errorMessage`, dan `reminder`.

**Task C: ViewModel.** `SalatKuViewModel` menyimpan `loadJob` dan menambah `loadPrayers(shouldFail)` serta `cancelLoading()`. `loadPrayers` memanggil `loadJob?.cancel()` sebelum memulai load baru. Pemuatan daftar sholat dan reminder berjalan paralel lewat `coroutineScope { async { ... }; async { ... } }`, dibungkus `try/catch` yang hanya menangkap `IOException` supaya `CancellationException` tidak ikut tertelan.

**Task D: UI.** `HomeScreen` mendapat tombol Load, Load (fail), dan Cancel, indikator loading, pesan error berwarna merah, dan teks reminder. Fungsi `loadPrayerTimes()` dan tombol Refresh yang sudah ada tetap dipertahankan, dan `AppNavigation.kt` menyambungkan semua callback baru ke ViewModel.

## Hasil pengujian

| No | Aksi | Hasil nyata |
|----|------|-------------|
| 1 | Tap Load | Indikator loading tampil sekitar 2 detik, lalu hilang dan teks reminder muncul. Daftar sholat tampak sama karena data simulasinya sama dengan data awal. |
| 2 | Tap Load lalu langsung Cancel | Indikator loading langsung hilang. Daftar sholat dan reminder tidak berubah. |
| 3 | Tap Load (fail) | Sekitar 1 detik kemudian muncul pesan "Error: No connection". Daftar sholat tidak terhapus. |
| 4 | Tap Load dua kali cepat | Hanya satu hasil yang ditampilkan karena load pertama dibatalkan oleh load kedua. |
| 5 | Putar layar saat loading | Indikator loading tetap tampil setelah layar berputar, karena state disimpan di ViewModel yang sama. |

## Video pengujian

Link video: https://drive.google.com/drive/folders/1FCWo0OqMpwnT4o1RaJI-dW6rk2rYlxyW?usp=sharing