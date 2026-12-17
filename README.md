# Hotel Booking Cancelation Prediction

- Group: Alpha
- Dataset: Hotel Booking Demand
- Members:
  - Annisa Andez Aunillah
  - Rayhan Akmal Hidayat
  - Vincent Steven

<hr>

### Business Understanding
Pertumbuhan industri pariwisata di Portugal, khususnya sektor perhotelan, berhubungan dengan kenaikan reservasi hotel. Perusahaan mengelola 2 properti hotel: 1 Resort Hotel yang berada di Algarve, dan 1 City Hotel yang berada di Lisbon.

### Problem Statement
Tingginya lonjakan reservasi kamar yang diterima, juga diikuti dengan tantangan operasional, seperti: pembatalan reservasi kamar yang berakibat pada hilangnya penurunan tingkat okupansi kamar harian dan mengganggu perencanaan operasional.

### Stakeholders
* General Manager: peningkatan metric berupa tingkat okupansi kamar harian
* Operational: mengetahui estimasi jumlah kamar yang akan terisi, sehingga dapat mengatur jumlah tenaga kerja harian yang dibutuhkan
  
### Goal
Manajemen bermaksud untuk memahami perilaku konsumen, khususnya tamu hotel yang cenderung untuk membatalkan reservasi kamar. Sehingga, perencanaan operasional harian menjadi semakin efektif dan efisien.

### Analytic Approach
Penggunaan algoritma machine learning tepat digunakan dalam hal manajemen ingin memprediksi perilaku konsumen yang cenderung membatalkan reservasi ataupun tidak.

### Metrics
| Kondisi | Akibat |
| -- | -- |
| True Negative | Tamu hotel yang diprediksi secara benar bahwa tidak membatalkan reservasi kamar. |
| True Positive | Tamu hotel yang diprediksi secara benar bahwa akan membatalkan reservasi kamar.<br>Pihak hotel dapat menerapkan kebijakan permintaan konfirmasi ulang kepada pihak tamu. |
| False Positive | Tamu hotel yang salah diprediksi akan membatalkan reservasi kamar.<br>Jika kita tidak menerima reservasi tersebut, maka ada kecenderungan kita akan kehilangan tamu hotel potensial. Terlebih lagi, ada kemungkinan tamu hotel tersebut tidak akan melakukan reservasi kembali di kemudian hari.|
| False Negative | Tamu hotel yang diprediksi akan _check-in_, tetapi ternyata membatalkan reservasi atau _No-Show_ pada tanggal _check-in_.<br>Hal ini berakibat pada penurunan tingkat okupansi kamar, yang mana dalam jangka panjang akan mempengaruhi keputusan investor baru di masa depan, apakah mereka akan menanamkan modal pada hotel dengan tingkat okupansi kamar yang rendah.|

Dalam hal ini, False Positive memiliki dampak bisnis yang lebih besar daripada False Negative. Sehingga, metric F-score (beta = 0.5) akan digunakan, di mana pembobotan Precision 2 kali lebih tinggi daripada Recall.

### Exploratory Data Analysis (EDA)
Setelah proses *data cleaning* dan validasi (dengan mengecualikan beberapa *record* reservasi yang tidak valid), analisis menghasilkan sejumlah temuan utama terkait pola pemesanan dan pembatalan:

* Sebanyak 33% pembatalan terjadi dalam kurun waktu 30 hari sebelum kedatangan, sementara 25% lainnya dibatalkan hanya 2–3 hari setelah pemesanan dibuat.
* Tingkat pembatalan meningkat pada hari libur nasional Portugal dibandingkan hari biasa.
* Reservasi **City Hotel** umumnya berdurasi **2–3 malam**, sedangkan **Resort Hotel** didominasi reservasi akhir pekan (*weekend*).
* Pola *seasonality* jangka panjang sulit diidentifikasi secara konklusif karena keterbatasan rentang waktu dataset.
* Memesan melalui TA/TO (*Travel Agents / Tour Operators*), Customer Type Transient, atau termasuk segmen Group (mencakup 16% dari total reservasi).
* Reservasi dengan tipe deposit Non-Refund (12% dari total reservasi, dengan tingkat pembatalan 98%).
* Tamu domestik asal Portugal, tamu baru (non-repeated guest), serta tamu yang memiliki riwayat minimal 1 kali pembatalan sebelumnya.
* Tamu yang tidak melakukan perubahan pesanan (*booking changes*) dan tidak meminta fasilitas parkir (*car parking space*).

### Model
Algoritma model terpilih adalah Extreme Gradient Boost Classifier (XGBoost). \
Model XGBoost merupakan salah satu algoritma model tree dengan tipe boosting, di mana prediksi yang dihasilkan merupakan hasil dari setiap pohon keputusan (tree) yang terbentuk. Setiap tree belajar dari kesalahan prediksi yang dibuat oleh tree sebelumnya. Walaupun terdapat potensi terjadinya _overfitting_, regularization telah dilakukan pada model terpilih. \
Model XGBoost yang terpilih, terdiri dari 1653 *decision tree* dengan 52 fitur hasil transformasi dari 23 kolom. Pemesanan diprediksi batal jika tamu memiliki probabilitas pembatalan ≥ 0.661. Threshold ini dipilih berdasarkan total biaya kesalahan terendah, sehingga model lebih berhati-hati dalam memprediksi tamu yang akan membatalkan pemesanan kamar.

Dari 52 fitur yang digunakan model, berikut 13 fitur dengan pengaruh terbesar terhadap risiko pembatalan berdasarkan plot SHAP. \
**Fitur yang paling menaikkan risiko pembatalan** adalah `is_domestic`, `dep_type_Non Refund`, `lead_time`, `prev_cancel`, `market_seg_Online TA`, dan `cust_type_Transient`. \
**Fitur yang paling menurunkan risiko pembatalan adalah** `booked_agent_0`, `tot_spc_req`, `dep_type_No Deposit`, `req_park_spaces`, `book_change`, `cust_type_Transient-Party`, dan `market_seg_Offline TA/TO`. \
**Fitur yang pengaruhnya paling kecil adalah** `dist_channel_TA/TO`, `booked_agent_9`, `adults`, `meal_BB`, `rsv_room_A`, `market_seg_Direct`, `meal_SC`, `rsv_room_D`, `continent_America`, `rsv_room_F`, `babies`, `meal_FB`, `rsv_room_H`, `rsv_room_L`, `hotel_City Hotel`, dan `hotel_Resort Hotel`.

Dengan metric F-score (beta = 0.5) pada Data Test adalah 83.08%,\
model terpilih telah memiliki performa yang cukup baik dalam memprediksi kelas True Positive (Canceled) dengan tingkat Precision 90% yang dapat diterima.

### Rekomendasi 
* Model dilakukan deployment dalam 2 minggu setelah persetujuan dari Stakeholders. Evaluasi dilakukan setelah 3 bulan, dan diharapkan dapat meningkatkan tingkat okupansi kamar sekitar 5-8%.
* Tamu hotel yang memiliki probabilitas pembatalan 66.1%, Front Office mengirimkan permintaan konfirmasi _Check-in_ minimal 30 hari sebelum arrival date. Apabila tidak ada konfirmasi _Check-in_ yang  diterima, Front Office mengirimkan kembali konfirmasi pada 1 minggu sebelum arrival date.
* Informasi dari konfirmasi tersebut, digunakan pihak operasional untuk melakukan perencanaan perekrutan tenaga kerja harian. Diharapkan dengan diterapkan nya model Machine Learning, biaya dapat diturunkan 5-10% per bulan.
* Tamu yang diprediksi membatalkan dan tidak memberikan konfirmasi check-in, maka kamar tersebut dijual kembali, namun hanya ketika tingkat okupansi kamar berada di bawah 90%.

### Limitasi Model
Beberapa fitur numerik seperti `previous_cancellations`, `previous_bookings_not_canceled`, `booking_changes`, dan `total_of_special_requests` melalui proses *scaling* berdasarkan distribusi data historis. Jika terdapat data baru dengan nilai ekstrem di luar rentang historis tersebut, akurasi prediksi model dapat menurun.\
Pola pembatalan reservasi dapat berubah seiring waktu akibat dinamika pasar maupun kebijakan hotel, sehingga performa model berpotensi menurun jika tidak diperbarui secara berkala.

### Pengembangan Model 
* Dataset yang dianalisis mencakup periode **1 Juli 2015 – 31 Agustus 2017**. Penambahan rentang data historis diperlukan agar model dapat mempelajari pola musiman (*seasonality*) pembatalan pada bulan-bulan tertentu secara lebih akurat.
* Evaluasi dan remodeling setiap **3-6 bulan sekali** menggunakan data reservasi terbaru agar prediksi relevan dengan perilaku tamu terkini.


#### Link Dashboard:
https://datastudio.google.com/reporting/d63ebd23-d324-4f18-95cb-3044977c620e/page/p_egzcn6b59dcoba

#### Link Model Deployment:
https://hotel-booking-demand-predictor.streamlit.app/





