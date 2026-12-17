<div align="center">

<img src="banner-netra.svg" alt="NETRA — Analisis QoS/QoE Seluler 4G & Perencanaan Drive Test" width="100%" />

<br/><br/>

[![Rilis Terbaru](https://img.shields.io/github/v/release/aldisusanto/netra-release?style=for-the-badge&color=fd831a&label=Rilis%20Terbaru&labelColor=111118)](https://github.com/aldisusanto/netra-release/releases/latest)
[![Tanggal Rilis](https://img.shields.io/github/release-date/aldisusanto/netra-release?style=for-the-badge&color=38bdf8&label=Dirilis&labelColor=111118)](https://github.com/aldisusanto/netra-release/releases/latest)
[![Total Unduhan](https://img.shields.io/github/downloads/aldisusanto/netra-release/total?style=for-the-badge&color=10b981&label=Unduhan&labelColor=111118)](https://github.com/aldisusanto/netra-release/releases)
[![Auto Update](https://img.shields.io/badge/Auto--Update-Aktif-fbbf24?style=for-the-badge&labelColor=111118)](#-pembaruan-otomatis)

<br/>

Aplikasi desktop resmi untuk analisis kualitas layanan **(QoS/QoE) seluler 4G**, pemetaan cakupan sinyal, diagnosis otomatis, prediksi **LightGBM**, dan perencanaan rute *drive test* bagi **Balai Monitor Spektrum Frekuensi Radio**.

<br/>

### [⬇️ Unduh NETRA Versi Terbaru](https://github.com/aldisusanto/netra-release/releases/latest)

</div>

---

## 💻 Unduh & Pemasangan

<table>
<tr>
<td width="50%" valign="top">

### 🪟 Windows (10 / 11 · x64)
1. Buka halaman [**Rilis Terbaru**](https://github.com/aldisusanto/netra-release/releases/latest).
2. Di bagian **Assets**, unduh salah satu:
   - `NETRA_*_x64-setup.exe` *(disarankan)*
   - `NETRA_*_x64_en-US.msi`
3. Jalankan installer hingga selesai.
4. *(Cukup pasang salah satu — `.exe` atau `.msi`.)*

</td>
<td width="50%" valign="top">

### 🍎 macOS (Apple Silicon · M1–M4)
1. Buka halaman [**Rilis Terbaru**](https://github.com/aldisusanto/netra-release/releases/latest).
2. Di bagian **Assets**, unduh:
   - `NETRA_*_aarch64.dmg`
3. Buka berkas `.dmg`, lalu seret **NETRA.app** ke folder **Applications**.
4. Jalankan **NETRA** dari Launchpad / Applications.

</td>
</tr>
</table>

---

## ✨ Apa yang Bisa Dilakukan NETRA?

<table>
<tr>
<td width="50%" valign="top">

- **📥 Olah Data QualiPoc Instan** — Impor `.sqz`, `.zip`, dan `.mf` (satuan atau banyak folder) dan ekspor laporan Excel terstruktur.
- **📊 Dasbor KPI & Regulasi** — Filter lintas kampanye (*Periode, Kab/Kota, Lokasi, Operator*) dengan acuan *Perdirjen PPI No. 7 Tahun 2024*.
- **🗺️ Peta & Cakupan 4G** — Peta offline kab/kota Indonesia, citra satelit, rute DT berwarna, perkiraan cakupan **IDW**, dan overlay **Ookla® Open Data**.
- **🔬 Diagnosis & Validasi PMT** — Deteksi *hotspot*, skor bukti tumpang tindih PCI, draf surat operator, serta validasi terhadap Excel raw PMT.

</td>
<td width="50%" valign="top">

- **🤖 Prediksi QoE (LightGBM)** — Prediksi kecepatan unduh/unggah, risiko lambat (< 10 Mbps), dan WhatsApp MOS di seluruh titik jalan.
- **🧭 Perencana Rute *Drive Test*** — 5 mode sasaran lewat jalan OSM offline (*Desa, Jalan, Paling Informatif AI, Verifikasi Temuan AI, Area Lambat Ookla*) + ekspor KML/GPX.
- **💬 Asisten NARA AI** — Tekan `⌘/Ctrl + K` untuk menanyakan panduan, data kampanye/operator, atau meminta penyusunan rute.
- **☁️ Sinkron Portal Balmon** — Sinkron dua arah cepat (paralel & incremental) dengan dukungan model QoE nasional terpusat.

</td>
</tr>
</table>

---

## 🔄 Pembaruan Otomatis

NETRA memeriksa rilis terbaru dari repositori ini secara otomatis:
- **Otomatis:** diperiksa diam-diam beberapa detik setelah aplikasi dibuka.
- **Manual:** buka menu **Tentang** (ikon `i` di sidebar kiri bawah) lalu klik **Periksa pembaruan**.
- **Pembaruan Wajib:** pada rilis penting, NETRA akan menampilkan dialog pembaruan wajib beserta catatan perubahan dan mengunduh installer langsung dari dalam aplikasi.

---

<details>
<summary><b>❓ Bantuan & Catatan Pemasangan</b></summary>

<br/>

- **Windows SmartScreen:** Jika muncul peringatan *"Windows protected your PC"*, klik **More info → Run anyway** (installer belum memakai sertifikat *code-signing* komersial).
- **macOS Gatekeeper:** Jika muncul pesan aplikasi dari pengembang tak dikenal, klik kanan **NETRA.app → Open**, atau izinkan lewat **System Settings → Privacy & Security**.
- **Peringatan versi inti berbeda:** Jika muncul notifikasi versi inti Python berbeda, copot instalasi lama (**SINYAL / NETRA**) terlebih dahulu lalu pasang ulang installer terbaru.
- **Lokasi data lokal:** Database kampanye tersimpan aman di folder `Documents/SINYAL/sinyal.db` dan tidak ikut terhapus saat memperbarui aplikasi.

</details>

---

<div align="center">

### Dibuat oleh **Aldi Susanto (NextUpCode)** · **Balmon Manado**

<sub>Batas wilayah: BPS/OCHA (CC BY 3.0 IGO) · Peta jalan: OpenStreetMap · Data kecepatan jaringan: Ookla® Open Data (CC BY-NC-SA 4.0)</sub>

<br/><br/>

<sub>Repositori ini hanya digunakan untuk distribusi rilis & pembaruan otomatis aplikasi NETRA.</sub>

</div>
