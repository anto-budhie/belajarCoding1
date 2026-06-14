# belajarCoding1
Aplikasi iOS sederhana yang saya buat sebagai bagian dari proses belajar untuk Apple Developer Academy 2026.

javascript# Average Down Calculator 📉📈

Aplikasi iOS sederhana untuk menghitung modal yang dibutuhkan buat average down saham rugi. Dibuat sebagai project pertama saya untuk persiapan Apple Developer Academy 2026.

## Latar Belakang
Sebagai investor pemula, saya sering bingung: "Kalau saham BBCA saya minus 50%, butuh duit berapa ya biar harga rata-ratanya turun?" Ngitung manual ribet dan bikin tambah stress. 

Makanya saya bikin app ini. Biar kita bisa ngambil keputusan average down pake data, bukan pake emosi.

## Fitur Utama
- ✅ **Input Data Saham**: Masukkan jumlah lot, harga beli awal, dan harga saham sekarang
- ✅ **Hitung Target Average**: Tentukan harga average baru yang kamu mau
- ✅ **Hasil Real-time**: Langsung tau butuh beli berapa lot lagi + total modal yang dibutuhin
- ✅ **Simulasi Skenario**: Bandingin kalau average down di harga 10%, 20%, 30% lebih murah
- 🔜 **Save History**: Simpen riwayat perhitungan buat evaluasi

## Screenshot
![Tampilan Kalkulator](screenshot1.png)
![Hasil Perhitungan](screenshot2.png)
*Note: Upload 2 screenshot app kamu ke repo ini, terus ganti nama file-nya di atas*

## Teknologi yang Dipakai
- **Bahasa**: Swift 5.9
- **Framework**: SwiftUI
- **Tools**: Xcode 16, GitHub
- **Arsitektur**: MVVM sederhana

## Rumus yang DipakeHarga Average Baru = (Modal Lama + Modal Baru) / (Lot Lama + Lot Baru)javascriptApp ini ngebalik rumusnya buat cari "Lot Baru" dan "Modal Baru" yang dibutuhin.

## Status Project
🚧 **Dalam Pengembangan** - Ini project pertama saya sambil belajar Swift dari nol. Masih banyak yang bisa diimprove, tapi core function-nya udah jalan.

## Yang Saya Pelajari dari Project Ini
1. **SwiftUI Basics**: @State, @Binding, TextField, Button, List
2. **Logika Bisnis**: Convert rumus matematika ke fungsi Swift
3. **Error Handling**: Validasi input biar user gak masukin teks di kolom angka
4. **Git & GitHub**: Cara commit, push, dan bikin README yang bagus
5. **Problem Solving**: Gimana cara debug kalau hasil hitungan gak sesuai

## Cara Menjalankan Project
1. Clone repo ini: `git clone [LINK-REPO-KAMU]`
2. Buka `AverageDownCalculator.xcodeproj` pake Xcode 15+
3. Pilih iPhone 15 Simulator
4. Klik Run ▶️ atau CMD + R

## Rencana Pengembangan di Apple Academy
Kalau diterima di Apple Developer Academy, saya mau upgrade app ini dengan:
1. Integrasi API harga saham real-time
2. Desain UI/UX yang lebih humanis biar user gak panik liat rugi
3. Fitur "Apakah Sebaiknya Average Down?" berbasis data
4. Publish ke App Store biar bisa bantu investor pemula lain

## Tentang Saya
- **Nama**: [NAMA-KAMU]
- **Background**: [Isi background kamu, contoh: Lulusan Akuntansi yang lagi switch career ke tech]
- **Email**: [EMAIL-KAMU]
- **Motivasi**: "Saya percaya teknologi harus bisa nyelesaiin masalah nyata. Saya mulai dari masalah saya sendiri: bingung average down saham rugi. Apple Developer Academy adalah tempat yang tepat buat saya belajar wujudin solusi ini."

---
Dibuat sambil belajar, begadang, dan sesekali liat portofolio merah 😅. Tapi semangat! #EveryoneCanCode
