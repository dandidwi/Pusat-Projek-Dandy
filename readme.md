⚡ Vibe Coding Portfolio & Lab

Landing page statis modern & minimalis untuk showcase proyek-proyek hasil vibe coding dan eksperimen AI. Dideploy menggunakan GitHub Pages dan dikelola murni menggunakan data JSON (projects.json).

📖 Panduan Utama Pengelolaan (Maintenance)

Hampir seluruh perubahan proyek, grup, dan PIN TIDAK PERLU merubah file index.html. Kamu hanya perlu mengedit file projects.json.

1. Cara Menambahkan Proyek Baru (Proyek Normal)

Buka file projects.json, cari grup yang sesuai (atau buat grup baru), lalu tambahkan objek proyek di dalam array "projects":

{
  "title": "Nama Proyek Kamu",
  "description": "Deskripsi singkat mengenai proyek ini.",
  "tags": ["Tag1", "Tag2"],
  "demoUrl": "https://username.github.io/nama-proyek/",
  "repoUrl": "https://github.com/username/nama-proyek",
  "isProtected": false
}


2. Cara Menambahkan Proyek Baru (Terproteksi PIN)

Jika proyek berada di dalam sub-folder lokal/landing page dan butuh PIN untuk diakses:

{
  "title": "Internal System Dashboard",
  "description": "Aplikasi internal berakses khusus.",
  "tags": ["Supabase", "Tailwind"],
  "demoUrl": "./secret-project/",
  "repoUrl": "",
  "isProtected": true,
  "pin": "2026"
}


Catatan Repo Private: Jika repositori GitHub-nya bersifat private dan tidak ingin menampilkan tombol GitHub Repo, kosongkan nilai "repoUrl": "" atau isi nilai false.

3. Cara Menambahkan Grup / Kategori Baru

Untuk membuat kategori baru di halaman utama, tambahkan objek grup baru di dalam array paling luar file projects.json:

[
  {
    "groupName": "📱 Mobile & Cross-Platform",
    "projects": [ ... ]
  },
  {
    "groupName": "🚀 Grup Baru Kamu",
    "projects": [
      {
        "title": "Proyek Pertama di Grup Baru",
        "description": "Penjelasan singkat.",
        "tags": ["Web"],
        "demoUrl": "https://...",
        "repoUrl": "https://...",
        "isProtected": false
      }
    ]
  }
]


🔑 Tempat & Cara Lupa/Reset Password (PIN)

Jika kamu lupa PIN atau ingin mengganti PIN pada proyek terproteksi:

Buka file projects.json.

Cari nama proyek yang PIN-nya ingin diganti.

Ubah nilai pada properti "pin" ke PIN baru pilihanmu:

"isProtected": true,
"pin": "PIN_BARU_DISINI"


Simpan (Ctrl + S) lalu lakukan git commit & push ke GitHub. PIN akan otomatis ter-reset ke yang baru!

🛡️ Memasang Guard Lock di Sub-Folder Rahasia

Setiap kali kamu membuat folder proyek rahasia baru (misal ./folder-rahasia/), pastikan menambahkan skrip pemicu pengecekan PIN ini di bagian atas <head> pada file index.html milik folder rahasia tersebut:

<script>
  // Sesuaikan URL di bawah dengan demoUrl yang ada di projects.json
  const isAllowed = sessionStorage.getItem('access_granted_./folder-rahasia/');
  
  if (!isAllowed) {
    alert('Akses Ditolak! Masukkan PIN dari halaman utama.');
    window.location.href = '../index.html'; // Tendang balik ke landing page
  }
</script>


💻 Menjalankan Secara Lokal

Buka folder ini di VS Code.

Pastikan ekstensi Live Server sudah terinstall.

Klik kanan pada file index.html -> Open with Live Server.

Buka di browser (http://127.0.0.1:5500/index.html).