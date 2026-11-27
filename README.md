# 🎙️ YouTube Audio Splitter & Vocal Dataset Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amentobing/Youtube-Audio-Splitter-Vocal/blob/main/Download_Youtube_WAV_and_Splitting_Audio.ipynb)

Notebook Google Colab untuk mengunduh audio dari YouTube dalam format `.wav`, memisahkan vokal dari instrumen menggunakan **Demucs**, serta memotong (*slicing*) trek vokal menjadi segmen-segmen pendek berbasis deteksi jeda (*silence detection*) untuk kebutuhan *dataset* pelatihan model suara (RVC, TTS, SVC, dll.).

---

## ✨ Fitur Utama

* **YouTube Audio Downloader (`yt-dlp` + `FFmpeg`):** Mengunduh audio kualitas terbaik dari tautan YouTube dan mengonversinya langsung ke format `.wav` tanpa kompresi (*lossless*).
* **Anti-Bot & JS Challenge Support:** Dilengkapi dukungan `cookies.txt` dan *runtime* **Deno** untuk melewati pembatasan akses YouTube pada IP *datacenter* Google Colab.
* **AI Vocal Separation (`Demucs`):** Memisahkan trek vokal (`vocals.wav`) dan instrumen (`no_vocals.wav`) menggunakan arsitektur `htdemucs`.
* **Auto Audio Slicing (`Librosa` + RMS Slicer):** Memotong file vokal secara otomatis berdasarkan ambang batas keheningan (*silence threshold*) menjadi potongan audio pendek yang siap dilatih.
* **Integrasi Google Drive:** Menyimpan seluruh hasil ekstraksi audio, stem vokal/instrumen, maupun hasil *dataset* langsung ke Google Drive Anda.

---

## 📋 Prasyarat

1. **Akun Google & Google Drive** untuk menjalankan Colab dan menyimpan hasil output.
2. **Runtime GPU (Disarankan):** Pada Google Colab, pilih menu **Runtime > Change runtime type > T4 GPU** agar proses pemisahan vokal dengan Demucs berjalan jauh lebih cepat.
3. **File `cookies.txt` YouTube:**
   * Ekspor *cookies* YouTube dari browser menggunakan ekstensi seperti *Get cookies.txt LOCALLY* (disarankan melalui jendela *Incognito* menggunakan akun cadangan).
   * Unggah file tersebut ke Google Drive Anda dengan struktur folder:
     ```text
     MyDrive/
     └── ytdlp/
         └── cookies.txt
     ```

---

## 🚀 Cara Penggunaan

1. Klik tombol **Open In Colab** di bagian atas halaman ini.
2. Jalankan *cell* **Mount Google Drive** dan berikan izin akses ke akun Google Drive Anda.
3. Isi parameter pada *cell* **Input Form**:
   * `Mode`:
     * `Separate` — Hanya mengunduh audio YouTube dan memisahkan vokal/instrumen.
     * `Splitting` — Memisahkan vokal sekaligus memotongnya menjadi beberapa bagian kecil untuk *dataset*.
   * `url`: Masukkan tautan video YouTube target.
   * `AUDIO_NAME`: Nama folder/file output (hindari penggunaan spasi, gunakan *underscore* `_`).
4. Jalankan seluruh *cell* secara berurutan dari atas ke bawah.

---

## 📂 Struktur Output di Google Drive

Setelah proses selesai, file akan tersimpan otomatis di Google Drive Anda dengan susunan berikut:

```text
MyDrive/
├── audio/
│   └── <AUDIO_NAME>/
│       ├── <AUDIO_NAME>.wav      # Audio asli hasil unduhan YouTube
│       ├── vocals.wav            # Trek vokal hasil pemisahan Demucs
│       └── no_vocals.wav         # Trek instrumen/musik latar
└── dataset/                      # (Tersedia jika memilih Mode = "Splitting")
    └── <AUDIO_NAME>/
        ├── split_0.wav
        ├── split_1.wav
        └── ...
