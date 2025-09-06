# Proyek Agen Properti Cerdas dengan RAG, n8n, dan IBM WatsonX

Proyek ini mendemonstrasikan pembuatan dan penerapan agen AI percakapan (chatbot) yang mampu memberikan rekomendasi properti secara akurat dan relevan. Agen ini dibangun menggunakan arsitektur RAG (*Retrieval-Augmented Generation*), diorkestrasi melalui platform *low-code* n8n, dan didukung oleh model AI dari IBM WatsonX serta basis data vektor Pinecone.

Pengguna dapat berinteraksi dengan agen ini secara langsung dan intuitif melalui **bot Telegram**.

## Arsitektur & Teknologi Utama

-   **Orkestrasi Workflow**: [n8n](https://n8n.io/)
-   **Platform Hosting**: n8n di-host pada **IBM Cloud Code Engine** dengan spesifikasi `2 vCPU` & `8 GB RAM`.
    -   URL Instance: [property-agent.1zzgzv4qdgkh.us-south.codeengine.appdomain.cloud](https://property-agent.1zzgzv4qdgkh.us-south.codeengine.appdomain.cloud)
-   **Antarmuka Pengguna**: Bot Telegram **[@propertyagent1_bot](https://t.me/propertyagent1_bot)** yang dibuat menggunakan [@BotFather](https://t.me/BotFather).
-   **Model AI (LLM & Embeddings)**: [IBM WatsonX](https://www.ibm.com/watsonx), menggunakan model `ibm/granite-3-2-8b-instruct` untuk *Large Language Model* (LLM).
-   **Basis Data Vektor**: [Pinecone](https.pinecone.io/)
-   **Sumber Data**: Scraping dari situs Lamudi, menggunakan scraper khusus yang tersedia di [lamudi-scrape](https://github.com/septiandi71/lamudi-scrape).
-   **Struktur Data**: CSV (`corrected_scraping_final.xlsx - Properties.csv`)

---

## Alur Kerja Proyek (Project Workflow)

Proyek ini terbagi menjadi dua alur kerja (workflow) utama di dalam n8n, yang dijelaskan dalam file `Property Agent RAG Final.json`.

### Bagian 1: Alur Ingesti Data (Data Ingestion)

Tujuan dari alur ini adalah untuk memproses data mentah dari file CSV, mengubahnya menjadi format vektor, dan menyimpannya ke dalam basis data Pinecone agar siap untuk dicari oleh agen AI.

![Data Ingestion Flow](https://i.imgur.com/gK9p5zV.png)

1.  **Pengambilan Data**: Proses dimulai dengan membaca file `corrected_scraping_final.xlsx - Properties.csv`.
2.  **Pra-pemrosesan & Penggabungan Teks**: Setiap baris data dari CSV diproses untuk membuat kolom baru `combined_text` yang menggabungkan semua informasi penting menjadi satu paragraf kaya konteks.
3.  **Pembagian Teks (Text Splitting)**: Teks gabungan dipecah menjadi potongan-potongan (chunks) yang lebih kecil menggunakan *Recursive Character Text Splitter*.
4.  **Pembuatan Embeddings**: Setiap potongan teks diubah menjadi vektor embedding menggunakan model dari **IBM WatsonX**.
5.  **Penyimpanan ke Basis Data Vektor**: Vektor embedding diunggah dan disimpan ke dalam indeks **Pinecone**.

### Bagian 2: Alur Agen AI (AI Agent)

Alur ini diaktifkan ketika pengguna mengirimkan pesan ke bot Telegram. Tujuannya adalah untuk memahami pertanyaan pengguna, mencari informasi relevan, dan menyusun jawaban yang akurat.

![AI Agent Flow](https://i.imgur.com/yS4tF3C.png)

1.  **Pemicu Telegram (Telegram Trigger)**: Workflow dimulai saat ada pesan masuk dari pengguna ke bot **@propertyagent1_bot**.
2.  **Pemahaman Kueri**: Pesan pengguna diterima oleh node Agen AI.
3.  **Pencarian Berbasis RAG**: Agen mengubah pertanyaan pengguna menjadi vektor, lalu mencari properti yang paling relevan di dalam basis data **Pinecone**.
4.  **Generasi Jawaban**: Informasi relevan dari Pinecone diserahkan kepada **IBM WatsonX (LLM)** bersama dengan prompt yang telah dirancang. AI kemudian berperan sebagai "Jeny" dan menyusun jawaban yang natural.
5.  **Pengiriman Respon**: Jawaban akhir dikirimkan kembali kepada pengguna melalui bot Telegram.

---

## Struktur Data

Data properti disimpan dalam format CSV dengan kolom-kolom kunci sebagai berikut:
-   `nama_rumah`
-   `deskripsi_lengkap`
-   `harga`
-   `luas_bangunan` & `luas_tanah`
-   `kamar_tidur` & `kamar_mandi`
-   `fasilitas_detail`
-   `lokasi_detail` & `kota`
-   `url`

---

## Cara Menggunakan

1.  **Prasyarat**: Pastikan Anda memiliki akun aktif untuk n8n, Pinecone, IBM Cloud (untuk akses WatsonX), dan token API untuk bot Telegram dari @BotFather.
2.  **Impor Workflow**: Impor file `Property Agent RAG Final.json` ke dalam kanvas n8n Anda.
3.  **Konfigurasi Kredensial**: Di dalam n8n, konfigurasikan kredensial (API Keys) untuk node-node yang terhubung ke Pinecone, IBM WatsonX, dan Telegram.
4.  **Jalankan Ingesti Data**: Nonaktifkan alur Agen AI, lalu jalankan alur Ingesti Data secara manual dengan mengunggah file `corrected_scraping_final.xlsx - Properties.csv`. Tunggu hingga proses selesai.
5.  **Aktifkan Agen AI**: Setelah data berhasil diunggah, aktifkan workflow Agen AI.
6.  **Mulai Percakapan**: Buka aplikasi Telegram dan mulai percakapan dengan agen melalui username: **[@propertyagent1_bot](https://t.me/propertyagent1_bot)**.