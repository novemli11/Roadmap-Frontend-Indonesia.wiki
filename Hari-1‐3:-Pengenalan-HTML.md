# 1. Pengertian dan Peran HTML dalam Web Development

HTML (Hypertext Markup Language) adalah bahasa markup yang digunakan untuk membuat struktur dan mengatur konten sebuah halaman web. Pengertian dan peran HTML dalam pengembangan web sangatlah penting karena HTML merupakan tulang punggung dari sebuah situs web. Berikut adalah penjelasan lebih lanjut mengenai pengertian dan peran HTML dalam pengembangan web:

### Pengertian HTML:

HTML adalah singkatan dari Hypertext Markup Language.
- Hypertext merujuk pada teks yang memiliki tautan atau hyperlink, yang memungkinkan pengguna untuk berpindah antara dokumen atau bagian dokumen.
- Markup Language adalah bahasa yang digunakan untuk menambahkan struktur dan format pada teks. Dalam konteks HTML, markup mengacu pada tag-tag atau elemen-elemen yang digunakan untuk menentukan bagaimana sebuah dokumen web akan ditampilkan.

### Peran HTML dalam Web Development:

1. **Struktur Dasar:** HTML digunakan untuk menentukan struktur dasar dari sebuah halaman web, termasuk elemen-elemen seperti header, footer, sidebar, dan konten utama.

2. **Konten:** HTML digunakan untuk menambahkan konten teks, gambar, audio, video, tabel, dan elemen-elemen lainnya ke dalam halaman web.

3. **Hyperlink:** HTML memungkinkan pembuatan hyperlink yang menghubungkan satu halaman web dengan halaman web lainnya, atau bahkan ke bagian-bagian tertentu dari halaman yang sama.

4. **Interaktivitas:** Meskipun HTML sendiri tidak memiliki kemampuan untuk membuat aplikasi web interaktif, namun HTML bekerja sama dengan CSS dan JavaScript untuk menciptakan elemen-elemen interaktif seperti formulir, tombol, dan widget lainnya.

5. **Kompatibilitas:** HTML adalah standar yang diakui secara luas di seluruh web, yang berarti halaman web yang ditulis dengan HTML akan dapat diakses oleh berbagai perangkat dan browser yang berbeda.

6. **SEO (Search Engine Optimization):** Struktur yang jelas dan terstruktur dalam HTML membantu mesin pencari untuk memahami konten sebuah halaman web, yang dapat meningkatkan peringkat halaman tersebut dalam hasil pencarian.

HTML merupakan dasar dari setiap halaman web, dan pemahaman yang baik tentang HTML sangat penting bagi seorang pengembang web untuk membangun situs web yang efektif dan berkualitas.

# 2. Struktur Dasar Dokumen HTML

Struktur dasar dokumen HTML adalah kerangka dasar yang digunakan untuk membangun halaman web. Struktur ini terdiri dari serangkaian elemen HTML yang membentuk landasan bagi konten dan tata letak halaman web. Berikut adalah struktur dasar dokumen HTML:

### 1. Deklarasi Dokumen HTML
```html
<!DOCTYPE html>
```
Deklarasi ini memberitahu browser bahwa halaman menggunakan versi terbaru dari HTML.

### 2. Elemen `<html>`
```html
<html lang="en">
  <!-- Isi dokumen HTML -->
</html>
```
Elemen `<html>` adalah elemen utama yang mengapit seluruh konten halaman web. Atribut `lang` menentukan bahasa dokumen (contoh: "en" untuk bahasa Inggris).

### 3. Elemen `<head>`
```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Judul Halaman</title>
  <!-- Tag meta, link, style, dan script lainnya -->
</head>
```
Elemen `<head>` berisi informasi meta dan referensi eksternal yang diperlukan oleh halaman web. Ini termasuk deklarasi karakter, pengaturan viewport, judul halaman, serta referensi ke stylesheet (CSS) dan script JavaScript eksternal.

### 4. Elemen `<body>`
```html
<body>
  <!-- Konten halaman web -->
</body>
```
Elemen `<body>` berisi semua konten yang ingin ditampilkan pada halaman web, seperti teks, gambar, tautan, formulir, dan elemen-elemen lainnya.

### Contoh Struktur Dasar Dokumen HTML Lengkap:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Judul Halaman</title>
  <!-- Referensi stylesheet (CSS) dan script JavaScript -->
</head>
<body>
  <!-- Konten halaman web -->
</body>
</html>
```

Struktur dasar ini adalah kerangka yang biasa digunakan untuk setiap halaman web. Dengan memahami struktur ini, Anda dapat memulai untuk membangun konten halaman web yang lebih kompleks dan terstruktur.

# 3. Elemen Dasar HTML: `<html>`, `<head>`, `<title>`, `<body>`

Elemen dasar HTML seperti `<html>`, `<head>`, `<title>`, dan `<body>` membentuk kerangka dasar dari sebuah halaman web. Setiap elemen memiliki peran penting dalam menentukan struktur dan konten halaman. Berikut adalah penjelasan singkat tentang masing-masing elemen:

### 1. `<html>`
Elemen `<html>` adalah elemen utama yang mengapit seluruh konten halaman web. Ini memberi tahu browser bahwa dokumen tersebut adalah dokumen HTML. Elemen ini memiliki atribut `lang` yang dapat digunakan untuk menentukan bahasa dokumen. Contoh penggunaan:
```html
<!DOCTYPE html>
<html lang="en">
  <!-- Konten halaman web -->
</html>
```

### 2. `<head>`
Elemen `<head>` berisi informasi meta dan referensi eksternal yang diperlukan oleh halaman web. Ini tidak ditampilkan secara langsung pada halaman web, tetapi berisi elemen-elemen seperti `<title>`, `<meta>`, `<link>`, dan `<script>`. Contoh penggunaan:
```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Judul Halaman</title>
  <!-- Referensi stylesheet (CSS) dan script JavaScript -->
</head>
```

### 3. `<title>`
Elemen `<title>` menentukan judul atau nama halaman web yang akan ditampilkan di bilah judul browser atau tab. Ini juga digunakan oleh mesin pencari sebagai judul halaman dalam hasil pencarian. Contoh penggunaan:
```html
<title>Judul Halaman</title>
```

### 4. `<body>`
Elemen `<body>` berisi semua konten yang ingin ditampilkan pada halaman web, seperti teks, gambar, tautan, formulir, dan elemen-elemen lainnya. Ini adalah bagian yang akan dilihat oleh pengguna ketika mereka mengunjungi halaman web. Contoh penggunaan:
```html
<body>
  <!-- Konten halaman web -->
</body>
```

Dengan menggunakan elemen-elemen dasar HTML ini secara bersama-sama, Anda dapat membuat halaman web yang terstruktur dan informatif.