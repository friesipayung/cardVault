# Riset platform desain CardVault: Liquid Glass pada Android/Xiaomi 15

**Tanggal akses seluruh sumber: 5 Desember 2026.** Riset ini menjadi panduan visual/platform, bukan spesifikasi implementasi native. Semua butir dibedakan sebagai **Fakta sumber**, **Batas translasi**, atau **Implikasi desain**.

## Ringkasan

CardVault berjalan sebagai aplikasi Android berbasis Wails v3 + SvelteKit (konteks proyek). Estetika Liquid Glass dapat diterjemahkan sebagai bahasa visual—lapisan kontrol tipis, transparansi terkendali, konten tetap dominan—bukan menyalin API atau perilaku sistem Apple. Pada Android 15 ketika target SDK 35+, konten edge-to-edge dan inset harus ditangani eksplisit. Xiaomi 15 global tercatat memakai HyperOS 2 berbasis Android 15 pada batch awal, dengan layar 6,36 inci 2670×1200; halaman resmi yang ditemukan tidak menetapkan aturan khusus HyperOS untuk kaca/transparansi aplikasi.

## 1. Apple HIG: Liquid Glass

- **Fakta sumber:** Apple mendefinisikan Liquid Glass sebagai lapisan fungsional tersendiri untuk kontrol/navigasi yang mengambang di atas konten; konten dapat terlihat/bergulir di belakangnya. Apple melarang penggunaan Liquid Glass sebagai material umum pada lapisan konten dan menganjurkan penggunaan hemat, terutama pada kontrol custom. [A1]
- **Fakta sumber:** `regular` memburamkan dan menyesuaikan luminositas latar agar teks/kontrol terbaca; dianjurkan saat latar berpotensi mengganggu atau komponen berisi banyak teks. `clear` sangat tembus pandang, untuk mengutamakan latar visual kaya (mis. foto/video); pada latar terang Apple menyarankan mempertimbangkan lapisan peredup 35%. [A1]
- **Fakta sumber:** Appearance dapat merespons pengaturan pengguna seperti preferensi tampilan Glass, Reduce Transparency, dan Increase Contrast. [A1]
- **Fakta sumber:** Tab bar adalah navigasi antarbagian tingkat atas, bukan tempat aksi; label membantu pemahaman, jumlah tab perlu dibatasi dan hindari overflow. Pada iOS tab bar mengambang di bawah, dengan konten mengintip dari bawah materialnya. [A2]
- **Fakta sumber:** Warna Liquid Glass mengambil warna dari konten di belakang; aksen warna diterapkan hemat, khususnya pada aksi utama/status, bukan semua kontrol. [A3]
- **Batas translasi iOS→Android:** Rekomendasi visual Apple bukan standar Android dan API SwiftUI/UIKit (`.glassEffect`, system tab bar) tidak tersedia otomatis di Wails/SvelteKit. Jangan meniru bentuk tab bar iOS sebagai kewajiban atau menyebut hasilnya “native Liquid Glass”. Terapkan prinsip keterbacaan/fungsi dengan CSS/effects dalam webview, sambil mematuhi Android bars/insets dan kontrol navigasi yang sudah ada di produk.
- **Implikasi desain CardVault:** Gunakan permukaan semi-opaque sebagai aksen untuk header/navigasi dan kontrol penting saja. Area kartu, daftar, detail provider, dialog formulir, barcode/QR tetap memakai permukaan konten yang stabil/kontras; hindari kaca bening di atas teks atau kode pindai. Clear hanya layak untuk overlay atas artwork/foto, bukan layar utama berisi data.

## 2. Android 15: edge-to-edge dan system bars

- **Fakta sumber:** Aplikasi yang menargetkan Android 15 (API 35) ditampilkan edge-to-edge secara default; status bar transparan, gestural navigation bar transparan, dan konten dapat berada di belakang system bars. Insets harus diterapkan agar elemen interaktif tidak tertutup. [B1]
- **Fakta sumber:** Panduan Android membedakan system-bar insets (elemen tappable yang tak boleh tertutup), display-cutout insets, dan system-gesture insets (area swipe yang diprioritaskan sistem). Untuk konten scroll, padding/insets dan perilaku clipping perlu diuji agar item terakhir tidak tersembunyi. [B2]
- **Fakta sumber:** Tampilan tiga tombol berbeda dari navigasi gestur: Android 15 menyebut navigasi 3-button secara default 80% opaque/kontras; sejumlah API warna system bar deprecated/tidak efektif, terutama untuk gesture navigation. [B1]
- **Batas translasi iOS→Android:** “Konten mengintip di balik tab bar” dari HIG tidak berarti menaruh tombol CardVault di bawah gesture handle. Web UI Wails harus memperoleh/menangani inset melalui host Android atau mekanisme proyek yang tersedia; jangan mengasumsikan CSS `env(safe-area-inset-*)` saja otomatis mendapatkan inset Android. Perlu verifikasi pada APK/target SDK dan mode navigasi perangkat.
- **Implikasi desain CardVault:** Background dekoratif boleh full-bleed, tetapi title, tombol tambah, kontrol scan, form, dan item akhir daftar harus aman dari status bar, cutout, navigation bar, serta gesture edge. Uji mode gestur dan 3-button, portrait/landscape, keyboard terbuka, modal, halaman scan, serta scrolling.

## 3. Aksesibilitas: transparansi, kontras, preferensi sistem

- **Fakta sumber:** Apple menyatakan varian Liquid Glass dapat berubah saat Reduce Transparency atau Increase Contrast aktif. [A1]
- **Batas translasi iOS→Android:** Nama dan perilaku pengaturan aksesibilitas Apple tidak dapat diasumsikan hadir atau identik pada HyperOS. Wails/SvelteKit perlu menyediakan fallback eksplisit dan, bila tersedia, menghubungkan preferensi Android/host; jangan mengandalkan blur untuk pemisahan informasi.
- **Fakta sumber:** Android Developers merekomendasikan kontras minimum 4.5:1 untuk teks di bawah 18sp (atau bold di bawah 14sp), dan 3:1 untuk teks lain yang lebih besar/bold. [C1]
- **Implikasi desain CardVault:** Sediakan mode minim-transparansi/kontras tinggi: ganti blur dengan warna solid/opaque, tingkatkan border/pemisah, pastikan label dan ikon tetap terbaca. Teks, nomor kartu/UID, status NFC, dan barcode harus kontras dalam keadaan latar paling terang/ramai. Uji pembesaran font, TalkBack/label semantik, target sentuh, serta kontras terukur, bukan sekadar penilaian visual.

## 4. Xiaomi 15 dan HyperOS

- **Fakta sumber:** Spesifikasi resmi Xiaomi Global mencantumkan layar 6,36 inci CrystalRes AMOLED, 2670×1200, 460 ppi, refresh 1–120 Hz, gamut DCI-P3, serta peak brightness 3200 nits pada 25% area layar. [D1]
- **Fakta sumber:** FAQ resmi Xiaomi menyatakan batch awal Xiaomi 15 menggunakan Xiaomi HyperOS 2 (Android 15). [D2]
- **Batas sumber:** Tidak ditemukan dalam sumber resmi yang ditinjau panduan Xiaomi yang menetapkan perilaku khusus untuk blur/transparansi WebView/Wails, API edge-to-edge berbeda dari Android, atau sistem preference bernama “reduce transparency”. Klaim tersebut tidak boleh diasumsikan. HyperOS versi/region dan update perangkat bisa bervariasi; FAQ hanya menyebut batch awal.
- **Implikasi desain CardVault:** 6,36 inci dan rasio layar tinggi mendukung layout ponsel kompak: hierarki vertikal ringkas, kontrol utama mudah dijangkau, scroll tidak terhalang kaca/tab bar. Kecerahan puncak tinggi membuat panel transparan berisiko kehilangan keterbacaan di luar ruang; pilih backing lebih opaque untuk data sensitif dan validasi langsung di Xiaomi 15/HyperOS yang digunakan.

## 5. Matriks penerapan dan verifikasi

| Area | Prinsip desain | Validasi wajib | Batas klaim |
|---|---|---|---|
| Navigasi/aksi | Lapisan translucent seperlunya; bedakan navigasi dari aksi (mis. tambah kartu) | Periksa seluruh route dan state aktif; jangan sembunyikan section | Referensi HIG hanya prinsip, bukan aturan Android |
| Kartu/data | Surface stabil, label jelas, hierarchy tanpa blur berlebihan | Kontras >=4.5:1 teks kecil; cek dengan konten terang/gelap | Kontras sumber Android, bukan jaminan otomatis |
| Edge-to-edge | Latar boleh di bawah bars; kontrol diposisikan memakai inset | Target Android 15/API 35+, gesture + 3-button, cutout, keyboard | Wails host integration harus dibuktikan di kode/build |
| Reduced transparency | Fallback opaque dan border lebih jelas | Aktifkan mode fallback dan tes rendering | Jangan menganggap Android meniru setting Apple |
| Perangkat | Optimalkan untuk layar Xiaomi 15 kompak | APK pada device aktual, semua halaman dan scan/QR/NFC | Spesifikasi Xiaomi bukan jaminan warna/brightness aplikasi |

## Sumber primer

- **[A1] Apple, Human Interface Guidelines — Materials** (termasuk Liquid Glass, regular/clear, sparing use, aksesibilitas). https://developer.apple.com/design/human-interface-guidelines/materials.md
- **[A2] Apple, Human Interface Guidelines — Tab bars.** https://developer.apple.com/design/human-interface-guidelines/tab-bars.md
- **[A3] Apple, Human Interface Guidelines — Color.** https://developer.apple.com/design/human-interface-guidelines/color.md
- **[B1] Android Developers — Behavior changes: apps targeting Android 15 or higher (window insets/system UI).** https://developer.android.com/about/versions/15/behavior-changes-15
- **[B2] Android Developers — Display content edge-to-edge in views.** https://developer.android.com/develop/ui/views/layout/edge-to-edge
- **[C1] Android Developers — Make apps more accessible.** https://developer.android.com/guide/topics/ui/accessibility/apps.html
- **[D1] Xiaomi Global — Xiaomi 15 Specs.** https://www.mi.com/global/product/xiaomi-15/specs
- **[D2] Xiaomi Global Support — Xiaomi 15 FAQ.** https://www.mi.com/global/support/faq/details/KA-536414
