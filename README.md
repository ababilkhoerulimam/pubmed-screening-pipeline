<div align="center">
  <h1>PubMed Screening Assistant</h1>
  <p><strong>Proyek kuliah buat bantu nyaring abstrak PubMed</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Bahasa-Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Sumber-PubMed-blue?style=flat-square" alt="PubMed">
  </p>
  <p>Notebook ini ngolah 500 abstrak tentang imunoterapi kanker dan penyakit kardiovaskular. Kita bisa cari abstrak yang mirip dengan kata kunci, lihat topiknya, dan baca ringkasan singkatnya.</p>
</div>

## Lihat hasilnya

- [Hasil screening](data/outputs/screen_results.csv) berisi 50 abstrak dari contoh pencarian, lengkap dengan skor kemiripan, topik, dan ringkasan.
- [Hasil analisis](data/outputs/research_outputs.csv) berisi hasil pengelompokan dan ringkasan untuk 500 abstrak.
- [Ringkasan TextRank dan LSA](data/clusters/summaries.csv) bisa dipakai buat membandingkan dua cara meringkas abstrak.

## Cara jalanin

Pakai Python 3.12 di environment baru. Dari folder repo, jalankan perintah ini di PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter-notebook.exe
```

1. Jalankan [notebook pengambilan data](notebooks/pubmed_screening_assistant.ipynb) dari atas kalau mau ambil ulang data PubMed. Notebook ini mengambil, menyaring, dan membersihkan abstrak, lalu menyimpan korpus di [corpus_handover.csv](data/processed/corpus_handover.csv).
2. Kalau mau langsung pakai korpus yang ada, mulai dari [notebook analisis](notebooks/main.ipynb). Jalankan dari atas untuk membuat fitur teks, mengelompokkan abstrak, mencoba pencarian, dan membuat ringkasan. Saat pertama kali jalan, Gensim perlu mengunduh model GloVe.

Kedua notebook membaca dan menyimpan data di folder `data/`, baik dari root repo maupun dari `notebooks/`.

## Isi folder data

| Folder | Isinya |
| --- | --- |
| [data/raw](data/raw) | Hasil pencarian, daftar PMID, dan respons XML dari PubMed. |
| [data/processed](data/processed) | Korpus setelah disaring, dibersihkan, dan disiapkan buat notebook analisis. Lihat [kamus data](data/processed/README_handover.md) untuk detail kolomnya. |
| [data/features](data/features) | Matriks fitur teks, embedding, dan model yang dipakai buat bikin fitur. |
| [data/clusters](data/clusters) | Hasil clustering, topik LDA, grafik, dan ringkasan abstrak. |
| [data/outputs](data/outputs) | Tabel hasil analisis dan contoh screening. |

File `corpus_clean.csv` dipakai saat preprocessing. `corpus_handover.csv` adalah ekspor yang dibaca notebook analisis. Keduanya sama isinya di snapshot ini.

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
