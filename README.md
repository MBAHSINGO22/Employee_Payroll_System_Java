# 📝 Employee Payroll System Java

## 📖 Deskripsi Proyek
Proyek pembelajaran Java yang mengimplementasikan sistem penggajian untuk karyawan tetap dan kontrak menggunakan konsep *inheritance*.  
Proyek ini berfokus pada:

- 📊 **Karyawan.java**: Kelas induk untuk merepresentasikan karyawan dengan atribut NPP, nama, jumlah anak, dan metode untuk menghitung tunjangan anak.  
- 🔍 **KaryawanTetap.java**: Kelas turunan untuk karyawan tetap dengan atribut gaji pokok dan metode untuk menghitung pendapatan total.  
- 🔍 **KaryawanKontrak.java**: Kelas turunan untuk karyawan kontrak dengan atribut upah harian dan jumlah hari masuk, serta metode untuk menghitung pendapatan total.  
- 🛠️ **MainKaryawan.java**: Kelas utama untuk menguji sistem dengan membuat objek karyawan tetap dan kontrak, serta menampilkan data dan total pendapatan masing-masing.  

## 🧠 Teknologi
- Java

## 📂 Struktur File
```
Employee_Payroll_System_Java/
├── src/Modul_7/
├── MainKaryawan.java       # 🛠️ Kelas utama untuk pengujian
├── Karyawan.java           # 📊 Kelas induk untuk data karyawan
├── KaryawanTetap.java      # 🔍 Kelas turunan untuk karyawan tetap
├── KaryawanKontrak.java    # 🔍 Kelas turunan untuk karyawan kontrak
```

## 🟢 Catatan  
- Program menggunakan data statis untuk membuat satu karyawan tetap dan satu karyawan kontrak.  
- Pendapatan karyawan tetap dihitung dari gaji pokok ditambah tunjangan anak (Rp100.000 per anak).  
- Pendapatan karyawan kontrak dihitung dari upah harian × jumlah hari masuk ditambah tunjangan anak.  

## 📈 Contoh Output
```
Data Karyawan Tetap:
NPP: 235314099
Nama: Eugenius
Gaji Total: 5200000

Data Karyawan Kontrak:
NPP: 235314098
Nama: Fransisco
Upah Total: 4100000
```

## 👨‍💻 Pengembang
- **MBAHSINGO22** 🔗 [GitHub](https://github.com/MBAHSINGO22)
