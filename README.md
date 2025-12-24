# 🔌 UAS Elektronika Daya

Repository ini berisi dokumentasi, simulasi, dan analisis untuk **Ujian Akhir Semester (UAS) Mata Kuliah Elektronika Daya**, yang mencakup analisis switching semikonduktor daya serta perancangan dan analisis inverter berbasis **Sinusoidal Pulse-Width Modulation (SPWM)**.

Fokus utama dari proyek ini adalah memahami keterkaitan antara **perilaku switching**, **teknik modulasi**, dan **desain filter keluaran** dalam menghasilkan sistem konversi daya dengan kinerja dan kualitas tegangan yang baik.

---

## 📌 Cakupan Proyek

### 🔹 Task 1 – Analisis Switching MOSFET
Task ini membahas karakteristik switching MOSFET menggunakan rangkaian gate driver tipe totem-pole. Analisis dilakukan melalui simulasi dan pengujian hardware untuk mengevaluasi tegangan gate, tegangan drain-source, serta implikasinya terhadap rugi-rugi switching.

### 🔹 Task 2 – Inverter Berbasis SPWM
Task ini membahas analisis inverter satu fasa dan tiga fasa berbasis SPWM. Kajian dilakukan pada domain waktu dan domain frekuensi (FFT) untuk mengevaluasi kualitas tegangan keluaran. Selain itu, dilakukan perancangan filter LC orde dua guna meredam harmonisa switching dan menghasilkan tegangan keluaran yang mendekati sinusoidal.

---

## 🛠 Tools yang Digunakan
- **LTspice** – Simulasi switching MOSFET  
- **PLECS** – Simulasi inverter, SPWM, FFT, dan filter LC  

---

## 📁 Struktur Repository
- `Task-1_Switching-MOSFET/` → Analisis switching MOSFET  
- `Task-2_Inverter-SPWM/` → Analisis inverter dan desain filter  
- `References/` → Datasheet dan referensi pendukung  

Setiap task dilengkapi dengan file simulasi, hasil visualisasi (domain waktu dan frekuensi), serta laporan pendukung.

---

## 🎯 Tujuan Pembelajaran
- Memahami karakteristik switching perangkat semikonduktor daya  
- Menganalisis pengaruh topologi inverter dan SPWM terhadap kualitas daya  
- Merancang filter keluaran berbasis kriteria teknis yang realistis  

---

## 👤 Author
**Guntur Sulistyo**  
Teknik Elektro – Universitas Gadjah Mada

---

## 📄 Catatan
Repository ini disusun sebagai bagian dari tugas akademik dan ditujukan untuk keperluan pembelajaran.
