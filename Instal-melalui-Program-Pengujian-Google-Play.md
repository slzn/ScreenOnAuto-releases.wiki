# Instal melalui Program Pengujian Google Play

*Bahasa lain: [English](Install-via-the-Google-Play-Testing-Program) | [繁體中文](透過-Google-Play-測試計畫安裝) | [Português (Brasil)](Instalar-pelo-programa-de-testes-do-Google-Play) | [Español](Instalar-mediante-el-programa-de-pruebas-de-Google-Play) | [Deutsch](Über-das-Google-Play-Testprogramm-installieren) | [Français](Installer-via-le-programme-de-test-Google-Play) | [Italiano](Installare-tramite-il-programma-di-test-di-Google-Play) | [Türkçe](Google-Play-Test-Programı-Üzerinden-Yükleme) | [العربية](التثبيت-عبر-برنامج-اختبار-Google-Play) | [한국어](Google-Play-테스트-프로그램으로-설치) | [Русский](Установка-через-программу-тестирования-Google-Play) | [Tiếng Việt](Cài-đặt-qua-chương-trình-thử-nghiệm-Google-Play) | [日本語](Google-Play-テストプログラムでインストール) | [ไทย](ติดตั้งผ่านโปรแกรมทดสอบของ-Google-Play)*

*🌐 [Versi web panduan ini](https://screenonauto.lzn.idv.tw/docs/id/join-the-beta-test/)*

Instal ScreenOnAuto melalui daftar penguji beta Google Play — **cara yang disarankan di semua versi Android**, dan satu-satunya cara di Android 14 ke atas tanpa dongle AAWireless.

> [!NOTE]
> Cara ini menginstal **aplikasi ScreenOnAuto resmi yang lengkap**. Daftar penguji
> beta Google hanyalah cara aplikasi ini dikirimkan untuk diinstal (dan yang membuatnya
> berjalan dengan benar di Android Auto) — ini **bukan** versi uji coba atau versi yang
> belum selesai.

## Cara Kerjanya

- Pendaftaran berlangsung dalam **putaran 30 menit**, masing-masing dengan jumlah tempat terbatas. Halaman pendaftaran menampilkan hitung mundur secara langsung.
- Saat pendaftaran sebuah putaran ditutup, daftar penguji di Google Play diperbarui. Beberapa menit kemudian, semua yang mendapat tempat memiliki **waktu instal 25 menit**.
- **Tidak ada daftar tunggu**: jika sebuah putaran penuh, coba saja putaran berikutnya.
- **Tidak ada email** yang dikirim — semuanya berlangsung di halaman pendaftaran.

## Cara Bergabung

1. Di ponsel, buka halaman pendaftaran lalu **masuk dengan akun Google yang dipakai Play Store di ponsel Anda** — aplikasi hanya terlihat oleh akun tersebut:

   🟢 **[Buka halaman pendaftaran](https://screenonauto.lzn.idv.tw/join/?lang=id)**
2. Ketuk **Daftarkan saya di putaran ini**. Halaman akan menghitung mundur ke waktu instal Anda — biarkan tetap terbuka; tombol instal akan muncul di sana secara otomatis.
3. Saat waktu instal Anda dibuka, ketuk **Jadi penguji** dan terima undangannya. Halaman kemudian menampilkan tautan unduhan: ketuk tautan itu dan instal **ScreenOnAuto** seperti biasa. Jika Play Store tidak menampilkan aplikasinya, lihat **Jika Play Store Tidak Menampilkan Aplikasi** di bawah.
4. **Setelah menginstal**, buka **Android Auto → Sesuaikan peluncur** dan pastikan Anda melihat **dua** entri ScreenOnAuto (layar penuh dan Legacy). Entri ketiga, **Pengontrol Media**, hanya muncul di versi Android Auto yang lama — di versi baru entri ini memang tidak ada, dan itu tidak masalah. Lihat [Verifikasi di Android Auto](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.id.md#verifikasi-di-android-auto) untuk daftar lengkapnya dan apa yang harus dilakukan jika salah satu dari kedua entri itu tidak ada.
5. Selesai — lihat **[Cara Menggunakan](Cara-Menggunakan)** untuk memulai pencerminan di mobil.

### Jika Play Store Tidak Menampilkan Aplikasi

1. Tutup Play Store lalu ketuk lagi tautan unduhan — aplikasi biasanya muncul setelah beberapa kali percobaan.
2. Masih belum ada? Play Store bisa butuh 5–10 menit untuk memperbarui. Tunggu beberapa menit (selama waktu instal Anda) lalu coba lagi.
3. Masih belum muncul? Dalam 5 menit terakhir waktu instal Anda, ketuk **Perpanjang sampai …** di halaman pendaftaran agar waktu instal tetap terbuka untuk satu putaran lagi. Anda bisa memperpanjang di setiap putaran.

Setelah terinstal, lanjutkan dengan langkah 4 di atas.

## Perlu Diketahui

- **Melewatkan waktu instal?** Daftar saja di putaran lain — tidak ada batasnya.
- **Setelah waktu instal berakhir**, aplikasi yang sudah terinstal tetap berjalan normal.
- **Pembaruan:** setelah waktu instal berakhir, Play Store tidak lagi menawarkan pembaruan kepada Anda. Untuk memperbarui, daftar di putaran lain lalu ketuk lagi **Jadi penguji** selama waktu instal Anda, kemudian tautan unduhan — halaman Play Store akan menampilkan **Update** alih-alih **Instal**.
- **Alamat email Anda** hanya dipakai untuk menambahkan Anda ke daftar penguji putaran Anda, dan dihapus begitu waktu instal putaran itu berakhir.
- Jawaban lainnya ada di FAQ pada [halaman pendaftaran](https://screenonauto.lzn.idv.tw/join/?lang=id).

## Catatan

- **Google Play adalah cara yang disarankan.** Cara lain yang mungkin juga berhasil: memasang manual dengan KingInstaller di Android 13 ke bawah, atau menginstal APK langsung dengan dongle AAWireless (lihat [README](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.id.md#instalasi)).
- Build yang diinstal dari Play dan APK yang dipasang manual memakai **sertifikat penandatanganan
  yang berbeda**, sehingga tidak bisa saling memperbarui di perangkat yang sama. Untuk berpindah
  saluran, copot dulu yang sudah terpasang.
