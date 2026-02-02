Eksperimen 1:
- Cookies: [masih ada / hilang] *Masih ada*
- LocalStorage: [masih ada / hilang] *Masih ada*
- SessionStorage: [masih ada / hilang] *hilang*

Eksperimen 2:
Berapa counter nilai di tab baru? 3
Berapa counter nilai di tab lama? 5
Kesimpulan: SessionStorage adalah tab-isolated

Eksperimen 3:
- Cookies: 306542 KB
- LocalStorage: 306,542 MB
- SessionStorage: 306,542 MB

Eksperimen 4:
1. LocalStorage cocok untuk preferensi yang harus persist dan tidak perlu dikirim ke server.
2. SessionStorage perfect untuk data form sementara yang harus hilang saat tab ditutup.
3. Cookies dengan HttpOnly adalah satu-satunya yang bisa melindungi token dari XSS dan dikirim ke server.
4. LocalStorage cocok untuk shopping cart yang persist tanpa perlu ke server.

Pertanyaan refleksi:
1. Mengapa session token TIDAK boleh disimpan di LocalStorage? *Karena token sifatnya rahasia dan sementara, jadi jangan sampai orang tahu*
2. Apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage? *Datanya terisolasi per tab dan otomatis terhapus saat tab ditutup, sehingga mencegah bentrok data, menjaga privasi, dan menghindari data form lama yang tidak relevan*
3. Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa? LocalStorage, karena datanya perlu persist walaupun browsernya ditutup dan cocok untuk menyimpan state sederhana.

Deliverables:
1.  a. ![alt text](image.png)
    b. ![alt text](image-1.png)
2.  a. ![alt text](image-2.png)
    b. ![alt text](image-3.png)
3.  a. ![alt text](image-4.png)
    b. ![alt text](image-5.png)
    c. ![alt text](image-6.png)
    d. ![alt text](image-7.png)
4. DI ATAS
5. Gunakan LocalStorage saat data perlu disimpan jangka panjang dan tetap ada meskipun browser ditutup (misalnya preferensi tema dark mode), SessionStorage saat data hanya dibutuhkan selama satu sesi atau alur sementara seperti multi-step form karena otomatis hilang saat tab ditutup, dan Cookies saat data perlu dikirim ke server pada setiap request seperti autentikasi atau tracking, meskipun kapasitasnya kecil dan harus lebih hati-hati soal keamanan.