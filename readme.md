# Instagram Clone (Bootstrap 5 & Tailwind CSS)

Proyek ini adalah **clone sederhana Instagram profile page** yang dibuat dengan dua pendekatan:
1. **Bootstrap 5** → menggunakan grid system bawaan Bootstrap.
2. **Tailwind CSS** → menggunakan utility-first framework untuk styling.

---

## 🚀 Fitur
- Tampilan **dark mode** (hitam dominan).
- **Responsive Design**:
  - Mobile → 1 grid foto
  - Tablet → 3 grid foto
  - Desktop → 4 grid foto
- Section:
  - Header dengan tombol "Pesan"
  - Profil (foto, username, bio, statistik)
  - Highlight stories (scroll horizontal)
  - Feed (grid foto dengan variasi layout)
  - Bottom menu (ikon navigasi)
  - Footer

---

## 📂 Struktur Folder
project/
│
├── bootstrap/
│ ├── index.html # Versi Bootstrap 5
│ └── assets/
│ ├── css/custom.css # Custom styling tambahan (opsional)
│ └── images # Semua gambar profil & feed
│
├── tailwind/
│ └── index.html # Versi Tailwind CSS
│
└── README.md # Dokumentasi ini


---

## 🔧 Cara Menjalankan

### 1. Versi Bootstrap
- Buka file `bootstrap/index.html` di browser.
- Menggunakan CDN:
  - [Bootstrap 5.3.3](https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css)
  - [Bootstrap Icons](https://icons.getbootstrap.com/)

### 2. Versi Tailwind
- Buka file `tailwind/index.html` di browser.
- Menggunakan CDN:
  - [Tailwind CSS CDN](https://cdn.tailwindcss.com)

---

## 📸 Preview Grid
- **Mobile (≤576px):**  
  ![Mobile](https://dummyimage.com/300x200/000/fff&text=1+Grid)

- **Tablet (≥576px):**  
  ![Tablet](https://dummyimage.com/600x400/000/fff&text=3+Grid)

- **Desktop (≥992px):**  
  ![Desktop](https://dummyimage.com/900x600/000/fff&text=4+Grid)

---

## ⚖️ Perbedaan Bootstrap vs Tailwind

| Fitur                | Bootstrap 5                         | Tailwind CSS                |
|----------------------|-------------------------------------|-----------------------------|
| Styling              | Komponen siap pakai (class semantic) | Utility-first (customizable)|
| Grid                 | `col-12 col-sm-4 col-lg-3`          | `grid-cols-1 md:grid-cols-3 lg:grid-cols-4` |
| Ikon                 | Bootstrap Icons (`bi bi-...`)       | Bisa pakai Heroicons/Lucide |
| Customisasi warna    | Variabel bawaan Bootstrap           | Full fleksibilitas dengan utility class |

---
