# Mini Project Machine Learning — Praktikum 12

Repositori ini dibuat untuk memenuhi **Praktikum 12: Model dan Framework Machine Learning Berbasis Python** pada mata kuliah **Pembelajaran Mesin (INF10037)**, Program Studi Pendidikan Informatika, Universitas PGRI Sumatera Barat[cite: 1, 8].

## Tujuan
* Mempelajari pola estimator–transformer pada Scikit-Learn (`Pipeline`, `GridSearchCV`, dan penyimpanan model dengan `joblib`)[cite: 1, 2].
* Memahami tensor dan diferensiasi otomatis (`tf.GradientTape`) pada TensorFlow serta perbandingan `Sequential`, `Functional`, dan `Subclassing` API pada Keras[cite: 1, 3, 4].
* Memahami *training loop* eksplisit pada PyTorch (*feedforward*, *loss*, *backpropagation*, pembaruan bobot)[cite: 1, 5].
* Mengemas model machine learning ke dalam aplikasi web sederhana menggunakan Streamlit / Gradio beserta informasi prediksi dan keterbatasannya[cite: 2, 6, 7, 8].

## Struktur Repositori
* `README.md` — dokumentasi proyek, instalasi, cara menjalankan, sumber data, dan keterbatasan model[cite: 8].
* `requirements.txt` — daftar pustaka Python yang digunakan[cite: 8].
* `notebook/` — notebook eksplorasi dan pelatihan model (`per12_framework_ML.ipynb` / `P12_NIM_Nama.ipynb`)[cite: 8, 11].
* `app_streamlit.py` — kode aplikasi web berbasis Streamlit[cite: 6, 8].
* `model_titanic.joblib` — pipeline praproses dan model terlatih[cite: 6, 8].

## Instalasi
Pasang pustaka yang diperlukan melalui terminal / Anaconda Prompt:

```bash
pip install -r requirements.txt
