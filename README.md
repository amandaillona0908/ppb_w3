# 🎂 Happy Birthday Card App

> Aplikasi Android berbasis **Jetpack Compose** yang menampilkan kartu ucapan ulang tahun personal dengan foto background, teks bergaya, dan shadow effect.

## 👩‍🎓 Identitas

| Field | Detail |
|-------|--------|
| **Nama** | Amanda Illona Farrel |
| **NRP** | 5025221056 |
| **Mata Kuliah** | Pemrograman Perangkat Bergerak (C) |
| **Tugas** | Tugas 3 — Happy Birthday Card |

## ✨ Fitur Aplikasi

- 🎂 Menampilkan pesan **"Happy Birthday, Illona!"** dengan emoji
- 🖼️ Background berupa **foto custom** (`illona`) dengan opacity 80%
- 🌑 **Overlay gelap** tipis untuk meningkatkan keterbacaan teks
- ✍️ Teks utama berukuran besar (**50sp**) dengan **drop shadow** hitam
- 📝 Teks pengirim (**"From JJ & Nilam"**) di pojok kanan bawah
- 📐 Layout menggunakan `Box` + `Column` dengan **Jetpack Compose**

## 🛠️ Tech Stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)

## 💡 Yang Dipelajari

- Menggunakan `Box` untuk menumpuk elemen (gambar, overlay, teks)
- Menerapkan `TextStyle` dengan `Shadow` untuk efek bayangan teks
- Mengatur `ContentScale.Crop` pada `Image` agar foto mengisi layar penuh
- Menggunakan `Arrangement.SpaceBetween` pada `Column` untuk posisi teks atas-bawah
- Menerapkan `alpha` pada `Image` dan `Color.copy(alpha)` untuk transparansi layer

---

<p align="center">
  ✨ Dibuat untuk memenuhi tugas <strong>Pemrograman Perangkat Bergerak</strong> ✨
</p>
