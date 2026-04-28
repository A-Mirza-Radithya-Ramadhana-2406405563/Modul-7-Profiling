## Performance result (sebelum optimasi)

### All-student
![All Student](images/all-student-before.png)

### All-student-name
![All Student Name](images/all-student-name-before.png)

### Highest-gpa
![Highest GPA](images/highest-gpa-before.png)

### All-student (CLI)
![All Student CLI](images/all-student-before-CLI.png)

### All-student-name (CLI)
![All Student Name CLI](images/all-student-name-before-CLI.png)

### Highest-gpa (CLI)
![Highest GPA CLI](images/highest-gpa-before-CLI.png)


---

## Performance result (setelah optimasi)

### All-student
![All Student After](images/all-student-after.png)

### All-student-name
![All Student Name After](images/all-student-name-after.png)

### Highest-gpa
![Highest GPA After](images/highest-gpa-after.png)

### All-student (CLI)
![All Student After CLI](images/all-student-after-CLI.png)

### All-student-name (CLI)
![All Student Name After CLI](images/all-student-name-after-CLI.png)

### Highest-gpa (CLI)
![Highest GPA After CLI](images/highest-gpa-after-CLI.png)

## Kesimpulan Performance Test

Setelah dilakukan optimasi, hasil pengujian ulang menggunakan JMeter menunjukkan adanya peningkatan performa.

Rata-rata waktu response menurun pada endpoint yang diuji, terutama pada proses pengambilan data student dan pencarian highest GPA. Error rate tetap **0.00%**, sehingga request berhasil diproses tanpa kegagalan.

Kesimpulannya, optimasi berhasil meningkatkan performa aplikasi karena response time menjadi lebih cepat dan proses query menjadi lebih efisien.

## Refleksi

### 1. Perbedaan JMeter vs IntelliJ Profiler
JMeter digunakan untuk **performance testing dari sisi eksternal**, yaitu mensimulasikan banyak user dan mengukur response time, throughput, dan error rate.  
Sedangkan IntelliJ Profiler digunakan untuk **analisis internal aplikasi**, seperti penggunaan CPU, memory, dan method mana yang paling berat.

---

### 2. Peran Profiling dalam Identifikasi Masalah
Profiling membantu menemukan **bottleneck di dalam kode**, seperti:
- method yang memakan waktu paling lama
- proses looping yang tidak efisien
- query database yang berulang

Dengan profiling, saya bisa mengetahui bagian mana dari kode yang menyebabkan performa lambat.

---

### 3. Efektivitas IntelliJ Profiler
IntelliJ Profiler cukup efektif karena:
- menampilkan method yang paling berat (hotspot)
- memudahkan analisis performa di level kode  
  Sehingga lebih mudah menemukan sumber masalah dibanding hanya melihat hasil testing.

---

### 4. Tantangan dalam Testing dan Profiling
Tantangan yang dihadapi:
- hasil tidak selalu konsisten
- sulit membaca data profiling yang cukup kompleks
- perbedaan hasil antara testing dan kondisi nyata

Cara mengatasinya:
- melakukan testing berulang
- menggunakan konfigurasi yang konsisten
- fokus pada pola hasil, bukan satu percobaan saja

---

### 5. Manfaat IntelliJ Profiler
- Mengetahui bagian kode yang lambat
- Membantu optimasi lebih tepat sasaran
- Mempercepat proses analisis performa
- Memberikan visualisasi penggunaan resource

---

### 6. Perbedaan Hasil JMeter dan Profiling
Jika hasil berbeda:
- saya membandingkan dari sisi eksternal (JMeter) dan internal (Profiler)
- mengecek faktor lain seperti database atau konfigurasi
- melakukan pengujian ulang

JMeter menunjukkan performa secara keseluruhan, sedangkan profiler menunjukkan penyebabnya di dalam kode.

---

### 7. Strategi Optimasi dan Menjaga Fungsionalitas
Strategi optimasi yang dilakukan:
- mengurangi proses looping yang tidak perlu
- menghindari query berulang untuk setiap data
- langsung mengambil data menggunakan repository (`findAll()`)
- memindahkan proses pencarian tertentu ke query repository (misalnya highest GPA)

Untuk memastikan tidak merusak fungsionalitas:
- melakukan testing ulang setelah optimasi
- membandingkan hasil output sebelum dan sesudah
- memastikan data yang dihasilkan tetap sama

---