# Personal Portfolio

Nama: Naurah Claradinda Aulia Pane
NPM: 2506657163
Kelas: PBP-A

Link website: https://naurah-claradinda-myportofolio.pws.cs.ui.ac.id/

---

# Tugas 1

## Deskripsi Proyek
Website portofolio pribadi yang saya buat menggunakan Django, HTML, dan CSS dengan Visual Studio Code sebagai code editor. Website ini berisi informasi mengenai profil, skills, project, dan experience saya.

## Konsep Ide
Saya menggunakan konsep handmade scrapbook untuk memberikan kesan yang lebih personal, playful, dan tidak terlalu formal. Saya juga menambahkan beberapa elemen dekoratif seperti background bergaris, efek lakban, gambar, dan floating love agar tampilannya lebih sesuai dengan konsep yang saya inginkan.

## Teknologi yang Digunakan
- Python
- Django
- HTML
- CSS
- Visual Studio Code

## Design & Resources
- W3Schools — referensi syntax HTML & CSS (https://www.w3schools.com/)
- Google Fonts (Lexend) — font utama website
- Inspirasi background dan photo editing dari Instagram Hiraeyq

## Cara Menjalankan Website
1. Clone repository
2. Masuk ke folder project: `cd myportofolio-naurah`
3. Aktifkan virtual environment: `env\Scripts\activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Jalankan server: `python manage.py runserver`
6. Buka website melalui browser

## Struktur Halaman
- Profile
- Skills
- Projects
- Experience

## Weekly Progress
**31 Agustus 2026**
- Mengikuti Tutorial 0 sesuai langkah yang diberikan.
- Membuat project awal dan requirements.txt.

**1 September 2026**
- Menyelesaikan Tutorial 1.

**3 September 2026**
- Menyelesaikan beberapa bagian tutorial yang masih belum selesai.
- Memasukkan credential dari ITF.

**5 September 2026**
- Mencari konsep dan tema untuk website portofolio.
- Mulai membuat dan mengembangkan tampilan website.

**6-7 September 2026**
- Melakukan beberapa perubahan pada bio, foto, background, card, hero section, footer, responsive layout, dan menambahkan efek floating.
- Melakukan beberapa penyesuaian tampilan melalui beberapa commit di GitHub.

## AI Disclosure & Usage
Saya menggunakan Claude sebagai alat bantu selama proses pembuatan website. Penggunaan AI membantu saya ketika lupa atau belum memahami cara membuat suatu efek menggunakan CSS.

Contohnya, saya bertanya mengenai cara membuat background pink stripes, memperbesar foto, memberikan padding dan dekorasi pada bagian bio, serta membuat efek floating love yang bergerak di layar. Setelah mendapatkan contoh kode dari AI, saya pelajari dan sesuaikan kembali dengan struktur website yang saya buat.

Berikut beberapa contoh percakapan yang saya gunakan selama proses pembuatan website:

**Prompt:** "Bagaimana cara agar backgroundnya pink stripes?"
**Claude:**
```css
background-image: repeating-linear-gradient(90deg, #f5a3b8, #f5a3b8 40px, #f291a9 40px, #f291a9 80px);
```

**Prompt:** "Bagaimana agar foto saya lebih besar?"
**Claude:** `width: 65vw;`

**Prompt:** "Cara agar di belakang bio saya ada padding, lalu luarnya ada stripes dan lakban?"
**Claude:** `.bio { border: 2px dashed var(--teal); }`, lalu di `.bio::before`, bagian `background-color: #c5d9d8;`

**Prompt:** "Saya mau ada efek love-love terbang di layar."
**Claude:** Menambahkan class `floating-decor` di bagian body dan menambahkan `@keyframes`.

Namun, kode dari AI tidak selalu bisa langsung digunakan karena terkadang tidak sesuai dengan struktur kode yang saya miliki. Karena itu, saya tetap mencoba, mengecek hasilnya, dan melakukan perubahan sendiri. Salah satu contohnya adalah ketika tampilan website pada mobile mengalami masalah saat layar dimiringkan. Saya memperbaikinya sendiri dengan menyesuaikan ukuran gambar menggunakan media query.

Dari proses tersebut, saya menyadari bahwa AI lebih cocok digunakan sebagai alat bantu dan referensi. Saya tetap perlu memahami HTML dan CSS agar bisa menentukan apakah saran yang diberikan sesuai dengan kebutuhan website saya.

## Pertanyaan Reflektif

1. Saya menggunakan elemen semantik HTML5, seperti `<section>` dan `<article>`. Saya menggunakan `<section>` untuk memisahkan bagian utama seperti profile, skills, projects, dan experience. Di dalam beberapa section saya menggunakan `<article>`, contohnya pada bagian projects yang memiliki beberapa project berbeda. Saya tidak menggunakan `<aside>` karena tidak ada informasi tambahan yang perlu dipisahkan dari konten utama.

2. Saat membuat website responsive, tantangan yang saya temukan adalah mengatur ulang posisi dan ukuran elemen ketika berpindah dari desktop ke mobile. Misalnya, bagian skills dan experience yang awalnya terdiri dari beberapa kolom saya ubah menjadi satu kolom pada mobile. Begitu juga dengan projects yang awalnya menggunakan dua kolom menjadi satu kolom. Saya mengevaluasinya dengan melihat bagian mana yang terlalu sempit, terlalu besar, atau menyebabkan tampilan melebar. Salah satu masalah yang saya temukan adalah adanya elemen yang menyebabkan halaman bisa bergeser ke samping, sehingga saya perlu menyesuaikan ukuran beberapa elemen dan menggunakan `overflow-x: hidden`.

3. Karena website saya masih berupa static web, informasi di dalamnya masih harus diubah langsung melalui kode. Jika ingin menambahkan project atau mengubah informasi profile, saya perlu mengubah bagian HTML secara manual. Pada iterasi berikutnya, saya ingin membuat website yang lebih dinamis, misalnya dengan menggunakan database dan Django untuk menyimpan data project, skills, dan experience. Dengan begitu, informasi dapat ditambahkan atau diperbarui tanpa harus mengubah struktur halaman secara langsung.

---

# Tugas 2

## Deskripsi Proyek
Melanjutkan proyek portofolio pada Tugas 1, saya menerapkan pola Model-View-Template (MVT) pada Django untuk menampilkan data secara dinamis. Pada Tutorial 2, saya membuat model `Experience` beserta halaman `/experience/`. Pada tugas ini, saya menambahkan model `Project` beserta halaman `/projects/`, sehingga data project yang sebelumnya statis di halaman utama kini dapat dikelola melalui Django Admin dan ditampilkan secara dinamis.

## Struktur Halaman
- Profile (statis, berisi bio, skills)
- Projects → MVT (dinamis, diambil dari model `Project`)
- Experience → MVT (dinamis, diambil dari model `Experience`)

## Weekly Progress

**9 September 2026**
- Menyelesaikan Tutorial 2 (implementasi MVT: model `Experience`, view, template, routing).
- Menurunkan versi Django ke 5.2 agar kompatibel dengan PostgreSQL di PWS.
- Membuat superuser dan mengisi data Experience melalui Django Admin di production.

**10-13 September 2026**
- Mengerjakan Individual Assignment 2 dengan menambahkan model `Project` beserta view, template, routing, dan unit test terpisah.
- Memasukkan data project (Agrifarm, NUSA-CROP, E-Learnau, dan game Godot) melalui Django Admin.
- Menyesuaikan tampilan halaman Projects dan Experience agar konsisten dengan desain di halaman Profile, termasuk background, warna tombol, dan efek floating.

## AI Disclosure & Usage
Pada Tugas 2, saya juga menggunakan Claude untuk membantu memahami alur MVT (Model-View-Template) pada Django, termasuk cara membuat model baru, menghubungkan view dengan template melalui context, serta menuliskan unit test yang sesuai. Contohnya, saya bertanya bagaimana cara membuat model `Project` dengan field yang sesuai, serta bagaimana menampilkan data tersebut menggunakan `{% for %}` dan menangani kondisi ketika data masih kosong dengan `{% empty %}`. AI juga membantu saya memahami penyebab error seperti `NoReverseMatch` dan `CSRF verification failed` yang saya temui saat proses deployment ke PWS, dengan menjelaskan penyebabnya sehingga saya bisa memperbaikinya sendiri.

Selain itu, AI membantu saya memahami perbedaan antara database lokal (SQLite) dan production (PostgreSQL), khususnya mengapa data yang saya masukkan di satu environment tidak otomatis muncul di environment lain. Pemahaman ini penting agar saya tidak bingung ketika data yang saya tambahkan di lokal tidak langsung terlihat di website production.

## Pertanyaan Reflektif

### Tugas 2

1. Ketika pengguna membuka halaman Projects, browser mengirim permintaan GET ke alamat `/projects/`. Permintaan ini pertama kali diterima oleh `urls.py` pada level proyek (`portofolio/urls.py`), yang mengarahkan semua path selain `/admin/` ke `main.urls` melalui `include()`. Selanjutnya, `main/urls.py` mencocokkan path `projects/` dengan salah satu `urlpatterns` yang sudah didaftarkan, lalu memanggil fungsi view yang bersangkutan, yaitu `show_projects`. Di dalam view, Django mengambil seluruh data dari model `Project` menggunakan `Project.objects.all()`, memasukkannya ke dalam dictionary `context`, kemudian me-render template `projects.html` dengan context tersebut. Template inilah yang menerjemahkan data dari context menjadi HTML menggunakan tag `{% for %}`, sehingga setiap objek `Project` ditampilkan sebagai satu card, dan hasil akhirnya dikirim kembali ke browser pengguna.

2. Data sebaiknya disimpan dalam model karena model merepresentasikan struktur data yang konsisten dan bisa dikelola tanpa perlu menyentuh kode HTML. Jika data ditulis langsung di template, setiap kali saya ingin menambah atau mengubah project, saya harus mengedit file HTML secara manual, sama seperti pada Tugas 1 saat website masih berupa static web. Dengan model, saya cukup menambahkan data lewat Django Admin atau shell, dan perubahan tersebut otomatis muncul di halaman tanpa perlu mengubah struktur template. Ini juga membuat aplikasi lebih mudah dikembangkan ke depannya, misalnya jika suatu saat saya ingin menambahkan fitur pencarian atau filter berdasarkan tech stack, karena data sudah terstruktur di database, bukan tersebar di berbagai bagian HTML.

3. `makemigrations` digunakan untuk membuat berkas migrasi, yaitu instruksi terjadwal yang mencatat perubahan pada model (seperti penambahan field atau model baru) tanpa langsung menerapkannya ke database. Sementara itu, `migrate` digunakan untuk benar-benar menerapkan instruksi dari berkas migrasi tersebut ke database yang sedang digunakan. Contoh nyata yang saya alami adalah ketika saya menambahkan model `Project` baru dengan field seperti `title`, `description`, `tech_stack`, `code_url`, dan `demo_url`. Setelah menuliskan model tersebut di `models.py`, saya menjalankan `python manage.py makemigrations` untuk membuat berkas migrasi yang mendeskripsikan tabel baru ini, lalu menjalankan `python manage.py migrate` agar Django benar-benar membuat tabel tersebut di database SQLite (lokal) maupun PostgreSQL (production).

---

# Tugas 3

## Deskripsi Proyek
Melanjutkan proyek portofolio pada Tugas 2, saya melakukan refactoring seluruh halaman HTML agar melakukan extend terhadap satu template dasar (`base.html`), sehingga navbar dan footer tidak perlu ditulis ulang di setiap halaman. Saya juga menerapkan mekanisme form dan data delivery penuh (create, update, delete, dan JSON) untuk bagian Experience, melengkapi fitur yang sudah lebih dulu diterapkan pada Projects di Tutorial 3.

Sebagai tambahan keamanan, saya menerapkan proteksi password sederhana pada form create, update, dan delete, setelah data project saya sempat dihapus oleh orang lain karena portofolio belum memiliki sistem autentikasi.

## Struktur Halaman
- Profile (statis, berisi bio, skills)
- Projects → MVT + Form (create, delete, search, JSON)
- Experience → MVT + Form (create, **update**, delete, JSON)

## Weekly Progress

**14-16 September 2026**
- Menyelesaikan Tutorial 3 (skeleton `base.html`, form & delete Project, JSON delivery).
- Menambahkan proteksi password sederhana untuk fitur create/delete setelah data project sempat dihapus orang lain.

**17-19 September 2026**
- Mengerjakan Individual Assignment 3 dengan menambahkan fitur create, update, dan delete untuk Experience.
- Membuat `ExperienceForm` dan halaman form terpisah untuk tambah/edit Experience.
- Menambahkan endpoint JSON untuk Experience dan menerapkan deserialize di `show_experience`.
- Menambahkan gambar (thumbnail) pada halaman Experience dan Projects melalui Google Drive.

## AI Disclosure & Usage
Pada Tugas 3, saya menggunakan Claude untuk membantu memahami konsep skeleton template (`extends base.html`), pembuatan form update yang menggunakan instance dari data yang sudah ada, serta cara kerja serialize dan deserialize JSON di Django. Saya juga bertanya bagaimana membuat modal konfirmasi sederhana menggunakan elemen HTML `<dialog>` tanpa perlu library JavaScript tambahan, serta cara menambahkan proteksi password pada form create dan delete agar tidak sembarang orang bisa mengubah data portofolio saya.
Berikut beberapa contoh percakapan yang saya gunakan selama proses pengerjaan Tugas 3:

**Prompt:** "kok abis hapus proyek malah pop up muncul disini bukan pas masukin pw"  
**Claude:** Menjelaskan cara membuat modal `<dialog>` otomatis terbuka kembali saat password salah, dengan menambahkan atribut `{% if password_error %}open{% endif %}` pada tag dialog.

**Prompt:** "gimana biar form update bisa ambil data yang udah ada buat diedit"  
**Claude:** Menjelaskan penggunaan parameter `instance=experience` saat membuat `ExperienceForm`, sehingga form otomatis terisi dengan data lama dan `form.save()` akan mengupdate data yang sama, bukan membuat baru.

**Prompt:** "kok pas tambah proyek gak ada pop up masukin password"  
**Claude:** Menemukan bahwa field password belum ditambahkan sama sekali di form Tambah Project, sehingga `request.POST.get("edit_password")` selalu bernilai kosong dan validasi selalu gagal.

Saya tetap memeriksa setiap kode yang diberikan dan menyesuaikannya dengan struktur project saya sendiri, terutama karena beberapa bagian model saya (seperti tipe `id`) berbeda dari contoh di tutorial.

## Pertanyaan Reflektif

### Tugas 3

1. Kita menggunakan `ModelForm` alih-alih form HTML manual karena `ModelForm` otomatis menghasilkan field input sesuai struktur model, termasuk validasi tipe data (misalnya `URLField` otomatis validasi format URL). Ini menghemat waktu dan mengurangi resiko kesalahan dibanding menulis validasi manual satu per satu. `{% csrf_token %}` wajib ditambahkan karena Django membutuhkan token ini untuk memverifikasi bahwa request POST benar-benar berasal dari form yang di-render oleh server, bukan dari pihak ketiga yang mencoba mengirim request palsu (Cross-Site Request Forgery). Tanpa token ini, form akan ditolak dengan error 403 Forbidden.

2. JSON lebih disukai karena strukturnya lebih ringkas dibanding XML (tidak perlu closing tag untuk setiap elemen), sehingga ukuran datanya lebih kecil dan lebih cepat diproses. JSON juga native dengan JavaScript, bahasa yang paling umum dipakai di sisi frontend, sehingga proses parsing menjadi sangat mudah. Hampir semua bahasa pemrograman modern juga sudah punya dukungan bawaan untuk JSON, membuatnya jadi pilihan standar untuk REST API saat ini.

3. Ketika fungsi view dipanggil untuk mengembalikan data dalam bentuk JSON, alurnya dimulai dari query ke database menggunakan `Model.objects.all()` atau `.filter()`, yang menghasilkan queryset berisi objek-objek Python (instance model Django). Objek-objek ini tidak bisa langsung dikirim sebagai response HTTP karena bukan format teks yang bisa dibaca browser atau aplikasi lain. Di sinilah proses serialization diperlukan: `serializers.serialize("json", queryset)` mengubah objek Python tadi menjadi string JSON yang terstruktur. Hasil string ini kemudian dibungkus dalam `HttpResponse` dengan `content_type="application/json"` supaya browser/client tahu bahwa isinya adalah data JSON, bukan HTML biasa.

# Tugas 4

## Deskripsi Proyek

Melanjutkan proyek portofolio pada Tugas 3, pada Tugas 4 saya menambahkan sistem autentikasi dan otorisasi menggunakan fitur bawaan Django. Pengguna sekarang dapat melakukan register, login, dan logout. Saya juga menyimpan informasi `last_login` pada cookie dan menampilkannya pada halaman Profile.

Pada bagian Projects, saya menerapkan empat tingkat hak akses, yaitu pengunjung yang belum login, pengguna biasa, Editor, dan superuser. Pengunjung yang belum login hanya dapat melihat project. Pengguna biasa dapat melihat project dan menggunakan fitur star/unstar. Editor memiliki hak pengguna biasa serta dapat mengubah data project. Sementara itu, superuser sebagai pemilik portofolio memiliki akses penuh untuk membuat, mengubah, dan menghapus project.

Role Editor dibuat menggunakan Django Group. Pemeriksaan hak akses dilakukan pada sisi server menggunakan `@login_required`, pengecekan `is_superuser`, serta pengecekan keanggotaan group. Jika pengguna mencoba mengakses fitur yang tidak sesuai dengan hak aksesnya, sistem akan memberikan HTTP 403 Forbidden.

Saya juga menambahkan fitur star pada Project menggunakan `ManyToManyField` yang terhubung dengan model User. Pengguna yang sudah login dapat memberikan atau membatalkan star pada project. Jumlah star juga ditampilkan pada setiap kartu project.

Selain itu, endpoint JSON pada `/api/projects/` diperbarui menggunakan `use_natural_foreign_keys` sehingga data pengguna yang memberikan star ditampilkan menggunakan username, bukan ID pengguna.

## Struktur Halaman

**Profile**
Halaman Profile berisi informasi pribadi, bio, skills, serta status login terakhir pengguna.

**Projects**
Halaman Projects menggunakan MVT dan Form. Fitur yang tersedia meliputi:

* create
* update
* delete
* search
* JSON
* star/unstar
* pembatasan hak akses berdasarkan role

**Experience**
Halaman Experience menggunakan MVT dan Form dengan fitur create, update, delete, dan JSON.

**Login / Register / Logout**
Pengguna dapat membuat akun baru, melakukan login, dan logout menggunakan sistem autentikasi bawaan Django.

## Weekly Progress

### 22–24 September 2026

Menyelesaikan Tutorial 4 yang mencakup register, login, logout, cookie `last_login`, serta pembatasan fitur create dan delete Project untuk superuser.

Saya juga menambahkan fitur star menggunakan `ManyToManyField`, sehingga pengguna yang sudah login dapat memberikan atau membatalkan star pada Project.

Selain itu, saya memperbaiki serializer JSON agar menggunakan `use_natural_foreign_keys`, sehingga data `starred_by` menampilkan username pengguna, bukan ID pengguna.

### 25–26 September 2026

Mengerjakan Individual Assignment 4 dengan menambahkan role Editor menggunakan Django Group.

Saya menambahkan view `update_project` dan template edit agar Editor dapat mengubah data Project, tetapi tetap tidak dapat melakukan create dan delete.

Saya juga menyesuaikan `projects.html` agar tombol Tambah, Edit, Hapus, dan Star hanya muncul sesuai dengan hak akses masing-masing pengguna.

Setelah itu, saya melakukan pengujian terhadap beberapa kondisi, yaitu pengunjung tanpa login, pengguna biasa, Editor, dan superuser. Saya juga memastikan bahwa pengguna yang tidak memiliki hak akses akan mendapatkan HTTP 403 ketika mencoba mengakses fitur tersebut secara langsung melalui URL.

## AI Disclosure & Usage

Pada Tugas 4, saya menggunakan Claude sebagai alat bantu untuk memahami dan mengimplementasikan beberapa fitur Django. Fitur yang saya pelajari dengan bantuan AI meliputi autentikasi bawaan Django, penggunaan cookie untuk menyimpan `last_login`, penerapan role menggunakan Django Group, penggunaan `PermissionDenied`, serta fitur star menggunakan `ManyToManyField`.

Saya juga menggunakan AI untuk memahami cara menggunakan satu template form untuk kebutuhan tambah dan edit Project sehingga tidak perlu membuat template yang berbeda untuk setiap fungsi.

Beberapa contoh pertanyaan yang saya gunakan selama proses pengerjaan Tugas 4 antara lain:

**Prompt:** “Bagaimana alur autentikasi bawaan Django menggunakan `AuthenticationForm` dan `UserCreationForm`, dan bagaimana cara menggunakannya pada fitur login dan register?”

**Prompt:** “Bagaimana cara membuat role Editor menggunakan Django Group sehingga Editor dapat mengubah Project tetapi tidak dapat membuat atau menghapus Project?”

**Prompt:** “Bagaimana cara membuat fitur star pada Project menggunakan `ManyToManyField` yang terhubung dengan User?”

**Prompt:** “Bagaimana cara membuat satu `projects_form.html` yang dapat digunakan untuk tambah dan edit Project?”

Saya tetap memeriksa dan menyesuaikan kode yang diberikan dengan struktur project saya sendiri. Penyesuaian dilakukan pada nama variabel, URL, template, model, dan bagian lain yang berbeda dengan contoh dari AI. Setelah diterapkan, kode juga saya jalankan dan uji untuk memastikan fitur dapat bekerja sesuai dengan kebutuhan tugas.

Dengan demikian, AI saya gunakan sebagai alat bantu untuk memahami konsep dan mencari solusi ketika mengalami kendala, sedangkan hasil akhirnya tetap saya sesuaikan dan uji pada project yang saya kerjakan.

## Pertanyaan Reflektif

Pertanyaan reflektif untuk pekan ini dihilangkan sesuai instruksi tugas.

# Tugas 5

## Deskripsi Proyek

Melanjutkan proyek portofolio pada Tugas 4, saya menerapkan pola JavaScript dari Tutorial 5, seperti AJAX, debouncing, modal, toast, dan proteksi XSS pada bagian Experience. Pada tutorial, pola tersebut hanya diterapkan pada Projects.

Data Experience sekarang ditampilkan menggunakan `fetch()` dari endpoint JSON dengan `JsonResponse`. Fitur pencarian dapat dilakukan tanpa reload dengan debouncing 300ms. Penambahan Experience dilakukan melalui modal (Popover API) dan dikirim menggunakan Fetch API. Data divalidasi kembali di server melalui `create_experience_ajax`, termasuk pengecekan `is_superuser` dan token CSRF.

Saya juga menambahkan toast untuk kondisi berhasil dan gagal. Untuk proteksi XSS, saya menggunakan escaping pada JavaScript sebelum data dimasukkan ke `innerHTML`, serta `strip_tags` pada `clean_title` dan `clean_description` di `ExperienceForm`.

## Struktur Halaman

* Profile → bio, skills, dan status login terakhir
* Projects → MVT + AJAX, search debounce, tambah via modal, star, hak akses, dan proteksi XSS
* Experience → MVT + AJAX, search debounce, tambah via modal, hak akses, dan proteksi XSS
* Login / Register / Logout

## Weekly Progress

**29 September 2026**

* Menyelesaikan Tutorial 5 pada Projects, termasuk toast, AJAX, search, modal tambah proyek, Fetch API, dan proteksi XSS.
* Menghapus sisa penggunaan `edit_password` pada create/update/delete Projects dan menggantinya dengan pengecekan role dari Tugas 4.

**30 September 2026**

* Menerapkan pola AJAX dari Projects ke Experience.
* Menambahkan AJAX untuk menampilkan dan mencari Experience.
* Menambahkan modal tambah Experience dan view `create_experience_ajax` dengan validasi `ModelForm` dan response JSON 201/400/403.
* Menambahkan proteksi XSS pada JavaScript dan `ExperienceForm`.
* Menguji hak akses pengunjung, pengguna biasa, editor, dan superuser.

## AI Disclosure & Usage

Pada Tugas 5, saya menggunakan Claude untuk membantu menerapkan pola AJAX dari Tutorial 5 ke bagian Experience, seperti `fetch`, debouncing, modal, toast, dan proteksi XSS.

Saya juga bertanya tentang cara menangani primary key Experience yang menggunakan UUID, karena berbeda dengan Project yang menggunakan integer saat membuat URL edit dan delete secara dinamis di JavaScript.

Beberapa contoh penggunaan AI:

**Prompt:** "ttp g muncul masih sm kek tdi"
Terkait validasi XSS pada Experience yang tidak berjalan.

**Claude:** Menemukan bahwa `clean_title` masih berada di `ProjectForm`, bukan `ExperienceForm`, sehingga validasi pada Experience belum berjalan.

**Prompt:** "eh btw ini ini kegdean jg nih, samain aj kek project gw lupa cssny"
Terkait ukuran tombol pada kartu Experience.

**Claude:** Menambahkan selector `.experience-card > form .button` agar tombol Hapus mengikuti ukuran tombol lainnya.

Saya tetap memeriksa dan menyesuaikan kode yang diberikan dengan struktur project saya, terutama karena Experience menggunakan UUID sebagai primary key.

## Pertanyaan Reflektif

### Tugas 5

**1. Mengapa debouncing digunakan pada pencarian AJAX?**

Debouncing menunda request sampai pengguna berhenti mengetik selama waktu tertentu, misalnya 300ms. Tanpa debouncing, setiap huruf dapat mengirim request baru. Hal ini membuat request menjadi terlalu banyak dan dapat membebani server. Dengan debouncing, request hanya dikirim setelah pengguna selesai mengetik.

**2. Mengapa menggunakan `await` pada `fetch()`?**

`await` digunakan untuk menunggu sampai `fetch()` selesai sebelum response diproses. Karena `fetch()` berjalan secara asynchronous, tanpa `await` kode berikutnya dapat berjalan sebelum data dari server diterima. Dengan `await`, alurnya menjadi `kirim request → tunggu response → proses data`.

**3. Apa itu XSS dan mengapa perlu escaping?**

XSS adalah serangan dengan memasukkan kode HTML atau JavaScript berbahaya ke halaman web. Data dari Django template biasanya sudah di-escape otomatis, tetapi data yang dimasukkan ke `innerHTML` melalui JavaScript perlu di-escape secara manual. Karena itu, pada project ini saya menggunakan escaping di JavaScript dan `strip_tags` pada `ExperienceForm` sebagai proteksi tambahan.

# Tugas 6

## Deskripsi Proyek

Melanjutkan Tutorial 7 (DRF untuk Projects), pada Tugas 6 saya menerapkan pola yang sama pada bagian **Experience**. Experience memiliki API di `/api/v1/experience/` dengan `ExperienceSerializer`, permission class `IsPortfolioOwnerOrEditorOrReadOnly`, dan API view berbasis fungsi dengan `@api_view` serta `SessionAuthentication`.

Hak akses keempat peran dari Tugas 4 tetap berlaku di API. Pengunjung hanya dapat membaca. Pengguna biasa dapat membaca dan memberi star. Editor dapat PUT/PATCH tetapi tidak dapat membuat atau menghapus. Pemilik portofolio (superuser) dapat membuat, mengubah, dan menghapus.

Karena Experience belum memiliki relasi star dari Tugas 4, saya menambahkan `starred_by` (`ManyToManyField` ke User) beserta migrasinya. Halaman Experience kini menampilkan, mencari, menambah, mengedit (modal edit baru), memberi star, dan menghapus data lewat API tanpa reload. Pesan error 400 dan 403 ditampilkan lewat toast, dan setiap request yang mengubah data membawa header `X-CSRFToken`.

## Endpoint

| Method | URL | Keterangan | Akses |
|---|---|---|---|
| GET, POST | `/api/v1/experience/` | Daftar (dengan `?title=`) dan tambah | Baca: semua. Tambah: superuser |
| GET, PUT, PATCH, DELETE | `/api/v1/experience/<uuid>/` | Detail, ubah, hapus | Baca: semua. Ubah: Editor dan superuser. Hapus: superuser |
| POST | `/api/v1/experience/<uuid>/star/` | Star/unstar | Pengguna yang login |

## Struktur Halaman

* Profile
* Projects → AJAX lewat API Tutorial 7
* Experience → AJAX lewat API baru (tampil, cari, tambah, edit, star, hapus)
* Login / Register / Logout

## Weekly Progress

**2-3 November 2026**

* Menyelesaikan Tutorial 7: `ProjectSerializer`, `IsPortfolioOwnerOrReadOnly`, API view daftar, detail, dan star, integrasi AJAX di halaman Projects, serta 13 test dengan `APITestCase`.
* Menyesuaikan kode tutorial dengan model saya (primary key integer, field `code_url`, `demo_url`, dan `thumbnail`) dan memperbarui test lama.

**3-4 November 2026**

* Menambahkan `starred_by` pada Experience dan migrasinya.
* Membuat `ExperienceSerializer` dan memindahkan logika star ke mixin bersama agar tidak duplikat.
* Menambahkan permission class yang mengizinkan Editor melakukan PUT/PATCH, serta API view dan URL untuk Experience.
* Mengubah halaman Experience agar memakai API, menambahkan modal edit, dan menampilkan error API lewat toast.
* Menulis test untuk setiap peran, validasi, star, dan CSRF.

## AI Disclosure & Usage

Pada Tugas 6, saya menggunakan Claude sebagai pemandu langkah demi langkah. Bagian yang dibantu AI meliputi struktur serializer, permission class, API view, penulisan test `APITestCase`, dan integrasi `fetch()` di halaman. Saya mengirim error yang muncul, lalu memperbaikinya bersama.

Contoh prompt yang saya gunakan:

**Prompt:** (menempel error) `ModuleNotFoundError: No module named 'rest_framework'`
**Claude:** Menjelaskan bahwa environment yang aktif belum memiliki DRF dan meminta saya memeriksa `requirements.txt`.

**Prompt:** (menempel hasil `python manage.py test main`)
**Claude:** Menjelaskan bahwa error `Missing staticfiles manifest entry` berasal dari konfigurasi static saya, lalu menyarankan `override_settings` pada test.

Kode dari AI tidak selalu langsung cocok. Contohnya, tutorial memakai UUID dan field `project_url`, sedangkan model saya memakai id integer dan `code_url`/`demo_url`. Saya menyesuaikannya sendiri. Saya juga menjalankan setiap uji secara manual (Browsable API, Console, dan halaman web) untuk memastikan perilakunya benar, termasuk memastikan bahwa data proyek asli saya tidak berubah saat pengujian.

Keterbatasan yang saya temui: AI dapat menyarankan langkah yang kurang sesuai dengan kondisi laptop saya, misalnya perintah untuk PowerShell padahal saya memakai Command Prompt, atau contoh yang tidak sesuai dengan struktur project saya. Karena itu, saya tetap perlu membaca pesan error dan memahami alurnya.

## Pertanyaan Reflektif

### Tugas 6

1. REST (Representational State Transfer) adalah gaya arsitektur untuk API. Resource diidentifikasi oleh URL berbentuk kata benda (misalnya `/api/v1/experience/<id>/`), aksi dinyatakan lewat HTTP method (GET, POST, PUT, PATCH, DELETE), tiap request berdiri sendiri (stateless), dan hasilnya memakai status HTTP yang bermakna, misalnya 201 untuk data baru, 204 setelah hapus, 400 untuk input salah, 403 untuk ditolak, dan 404 untuk tidak ditemukan. Mengembalikan JSON saja belum cukup. Endpoint lama saya seperti `/projects/<id>/delete/` dan `/experience/add-ajax/` memang mengembalikan JSON, tetapi aksinya ditaruh di URL dan memakai POST untuk hampir semuanya, sehingga tidak mengikuti konvensi resource dan method. PUT mengganti seluruh resource sehingga semua field wajib dikirim (di test saya, PUT tanpa field lengkap menghasilkan 400), sedangkan PATCH hanya mengubah field yang dikirim. PATCH cocok ketika Editor hanya memperbaiki judul pengalaman, dan PUT cocok ketika seluruh isi data diganti dengan versi baru.

2. Serializer menerjemahkan objek model menjadi tipe data yang dapat dikirim sebagai JSON, dan sebaliknya memvalidasi data masuk sebelum disimpan. Dibandingkan merakit dictionary manual dengan `JsonResponse` seperti pada Tutorial 5, serializer lebih unggul karena satu definisi dipakai untuk output dan input, field ditulis eksplisit sehingga data sensitif tidak ikut bocor, validasi dan pembersihan teks terpusat di `validate_<field>` (termasuk `strip_tags`), format error 400 seragam, field hasil perhitungan seperti `star_count` dan `is_starred` dibuat read-only, dan konversi tipe seperti UUID dan tanggal ditangani otomatis. Di proyek ini, logika star juga cukup ditulis sekali lewat mixin dan dipakai oleh dua serializer.

3. Autentikasi memeriksa siapa pengguna (di proyek ini `SessionAuthentication` membaca sesi login dari cookie), sedangkan otorisasi memeriksa apa yang boleh dilakukan pengguna itu (di sini permission class seperti `IsPortfolioOwnerOrEditorOrReadOnly`). Hak akses harus diperiksa di server karena menyembunyikan tombol hanya mengubah tampilan. Siapa pun tetap dapat mengirim request langsung lewat `fetch()` di Console, Browsable API, atau alat lain. Saya membuktikannya dengan mengirim DELETE tanpa login dari Console dan test yang memeriksa isi database tidak berubah. Server menolak dengan 403, sedangkan tombolnya sendiri tidak pernah terlihat.

4. Dengan `SessionAuthentication`, browser otomatis menyertakan cookie sesi pada setiap request ke domain tersebut, termasuk request yang dipicu oleh situs lain. Tanpa token CSRF, situs jahat dapat membuat browser korban yang sedang login mengirim POST, PATCH, atau DELETE tanpa sepengetahuan korban. Token di header `X-CSRFToken` membuktikan bahwa request berasal dari halaman yang dapat membaca cookie `csrftoken` milik situs yang sama, sesuatu yang tidak dimiliki situs lain. Test dengan `force_authenticate` tidak cukup karena metode itu melewati proses autentikasi sesi, sehingga pemeriksaan CSRF tidak ikut berjalan. Test tersebut tetap lolos meskipun perlindungan CSRF rusak. Karena itu saya memakai `APIClient(enforce_csrf_checks=True)` dan `.login()` untuk membuktikan bahwa POST tanpa token ditolak (403) dan POST dengan token berhasil (201).
