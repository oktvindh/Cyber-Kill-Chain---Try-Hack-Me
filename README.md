# TryHackMe: Cyber Kill Chain®

Catatan pembelajaran dan penyelesaian dari room **Cyber Kill Chain** di TryHackMe. Kerangka kerja _Cyber Kill Chain®_ dikembangkan oleh Lockheed Martin pada tahun 2011 berdasarkan konsep militer untuk memetakan tahapan serangan siber secara terstruktur.

### Indah Oktaviana 202343500255 Y7C

## Daftar Tahapan Cyber Kill Chain

1. **Reconnaissance** (Pengintaian)
2. **Weaponization** (Persenjataan)
3. **Delivery** (Pengiriman)
4. **Exploitation** (Eksploitasi)
5. **Installation** (Pemasangan)
6. **Command & Control / C2** (Kendali Jarak Jauh)
7. **Actions on Objectives** (Aksi pada Tujuan)

---

## Task 1: Introduction

- **Konsep Dasar:** _Kill chain_ adalah istilah militer yang mencakup identifikasi target, keputusan dan perintah menyerang, hingga penghancuran target.
- **Tujuan Framework:** Membantu SOC Analyst, Security Researcher, Threat Hunter, dan Incident Responder memahami pola serangan (seperti _ransomware_, kebocoran data, dan APT), mengidentifikasi celah kontrol keamanan, serta memutus rantai serangan (_break the kill chain_).
- **Tujuan Pembelajaran:** Memahami setiap fase Cyber Kill Chain beserta kelebihan dan kekurangannya agar mampu mengenali dan menghentikan tahapan serangan lawan.

---

## Task 2: Reconnaissance

Tahap riset dan perencanaan untuk mengumpulkan informasi mengenai target (infrastruktur, data karyawan, proses bisnis, serta teknologi yang terekspos).

- **OSINT (Open-Source Intelligence):** Pengumpulan informasi dari sumber terbuka seperti mesin pencari, media cetak/daring, media sosial, forum/blog, basis data publik, serta catatan WHOIS.
- **Jenis Pengintaian:**
  - **Passive Recon:** Tanpa interaksi langsung dengan target (contoh: pencarian WHOIS, _scraping_ media sosial, meninjau data kebocoran).
  - **Active Recon:** Melibatkan kontak langsung dengan target (contoh: _social engineering_, _port scanning_, _banner grabbing_, _probing_ layanan terbuka).
- **Email Harvesting & Tools:** Proses mengumpulkan alamat email dari layanan publik/berbayar/gratis untuk serangan _phishing_.
  - **theHarvester:** Mengumpulkan email, nama, subdomain, IP, dan URL dari berbagai sumber publik.
  - **Hunter.io:** Mencari informasi kontak email yang terkait dengan suatu domain.
  - **OSINT Framework:** Antarmuka berbasis web yang menyediakan kumpulan alat dan sumber daya OSINT berdasarkan kategori.

### Pertanyaan & Jawaban (Task 2)

- **What is the name of the Intel Gathering Tool that is a web-based interface to the common tools and resources for open-source intelligence?**
  > `OSINT Framework`
- **What is the definition for the email gathering process during the stage of reconnaissance?**
  > `email harvesting`

---

## Task 3: Weaponization

Tahap mengubah informasi mentah dari hasil pengintaian menjadi alat serangan yang siap pakai dengan menggabungkan _exploit_ dan _malware_ ke dalam sebuah _payload_. Aktor tingkat lanjut (seperti APT) sering membuat _malware_ khusus agar unik dan lolos dari deteksi.

- **Terminologi Utama:**
  - **Malware:** Program atau perangkat lunak yang dirancang untuk merusak, mengganggu, atau memperoleh akses tidak sah ke komputer.
  - **Exploit:** Program atau kode yang memanfaatkan kerentanan/celah pada aplikasi atau sistem.
  - **Payload:** Kode berbahaya yang dijalankan penyerang pada sistem target.
- **Taktik Weaponization:**
  - Membuat dokumen Microsoft Office terinfeksi yang berisi _macro_ berbahaya atau skrip VBA (_Visual Basic for Applications_).
  - Menanamkan _payload_ atau _worm_ pada _USB drive_ untuk disebarkan di tempat umum.
  - Menyiapkan infrastruktur _Command and Control_ (C2) untuk menjalankan perintah atau mengirim muatan lanjutan.
  - Menyiapkan _backdoor_ untuk memintas mekanisme keamanan.
  - Menyesuaikan templat _phishing_ atau aplikasi _OAuth-consent_ agar tampak sah.

### Pertanyaan & Jawaban (Task 3)

- **What is the term for automated scripts embedded in Microsoft Office documents that can be used to perform tasks or exploited by attackers for malicious purposes?**
  > `Macro`

---

## Task 4: Delivery

Tahap penentuan dan pelaksanaan metode transmisi _payload_ atau _malware_ ke lingkungan target.

- **Metode Pengiriman:**
  - **Phishing Email:** Pengiriman email berisi tautan atau lampiran berbahaya kepada individu tertentu (_spear phishing_) maupun banyak karyawan dalam perusahaan.
  - **USB Drops:** Pengiriman fisik melalui media USB yang ditinggalkan di ruang publik (kafe, area parkir, jalan) atau dikirimkan langsung dengan logo perusahaan seolah hadiah dari pelanggan.
  - **Watering Hole Attacks:** Menargetkan kelompok tertentu dengan menyusupi situs web yang sering mereka kunjungi dan mengarahkannya ke situs berbahaya milik penyerang sehingga terjadi _drive-by download_ (misalnya pop-up ekstensi peramban palsu).

### Pertanyaan & Jawaban (Task 4)

- **What do you call an attack targeting a specific group by infecting their frequently visited website?**
  > `Watering hole attack`

---

## Task 5: Exploitation

Momen ketika kode berbahaya penyerang dieksekusi pada sistem target dengan memanfaatkan kerentanan yang ada. Setelah memperoleh akses awal, penyerang dapat melakukan eskalasi hak akses (_privilege escalation_) atau pergerakan menyamping (_lateral movement_).

- **Teknik Eksploitasi:**
  - **Malicious Macro Execution:** Eksekusi _macro_ berbahaya (misalnya dari lampiran email _phishing_) yang menjalankan _ransomware_ saat dibuka korban.
  - **Zero-Day Exploits:** Pemanfaatan celah keamanan yang belum diketahui dan belum ditambal oleh vendor perangkat lunak.
  - **Known CVEs:** Eksploitasi kerentanan publik yang sudah diketahui tetapi belum ditambal di lingkungan target.
- **Indikator Eksploitasi:**
  - Kemunculan proses (_process spawns_) yang tidak biasa.
  - Perubahan _Registry_ atau pembuatan _service_ baru.
  - Argumen _command-line_ mencurigakan pada log sistem.

### Pertanyaan & Jawaban (Task 5)

- **What is the term for a cyber attack that exploits a software vulnerability that is unknown by software vendors?**
  > `Zero-day`

---

## Task 6: Installation

Tahap pemasangan akses persisten (_persistent backdoor_) agar penyerang tetap dapat terhubung kembali ke sistem meskipun koneksi terputus, akses awal terdeteksi/dihapus, atau sistem kemudian ditambal.

- **Metode Persistensi:**
  - **Web Shell:** Skrip berbahaya (ASP, PHP, JSP) yang ditanam pada _web server_ untuk menjaga akses jarak jauh.
  - **Backdoor pada Mesin Korban:** Misalnya menggunakan _payload_ **Meterpreter** (Metasploit Framework) untuk memperoleh _interactive shell_ jarak jauh.
  - **Windows Services (MITRE ATT&CK T1543.003):** Membuat atau memodifikasi layanan Windows menggunakan alat seperti `sc.exe` dan `Reg`, sering kali menyamar menggunakan nama layanan sistem operasi atau perangkat lunak sah.
  - **Registry Run Keys / Startup Folder:** Menambahkan entri pada _run keys_ di Registry atau folder Startup (per pengguna maupun seluruh sistem) agar _payload_ otomatis berjalan setiap kali pengguna masuk (_login_).
- **Teknik Penghindaran Deteksi:**
  - **Timestomping:** Memodifikasi atribut waktu berkas (_modify_, _access_, _create_, _change times_) untuk menyembunyikan berkas baru/perubahan dari investigator forensik dan menyamarkannya sebagai bagian dari program sah.

### Pertanyaan & Jawaban (Task 6)

- **What technique is used to modify file time attributes to hide new or changes to existing files?**
  > `Timestomping`
- **What malicious script can be planted by an attacker on the web server to maintain access to the compromised system and enables the web server to be accessed remotely?**
  > `Web shell`

---

## Task 7: Command & Control (C2)

Tahap pembukaan jalur komunikasi (disebut juga **C&C** atau **C2 Beaconing**) antara _malware_ pada host terinfeksi dengan server kendali eksternal milik penyerang untuk mengendalikan sistem target secara jarak jauh.

- **Kanal C2 yang Umum Digunakan:**
  - **HTTP (Port 80) & HTTPS (Port 443):** Menyamarkan lalu lintas berbahaya di antara lalu lintas web normal untuk menghindari _firewall_.
  - **DNS Tunneling:** Mesin terinfeksi mengirimkan permintaan DNS secara terus-menerus ke server DNS dan domain yang dikendalikan penyerang.
  - _(Catatan: IRC/Internet Relay Chat dahulu sering digunakan, tetapi kini mudah dideteksi oleh solusi keamanan modern)._

### Pertanyaan & Jawaban (Task 7)

- **What is the C2 communication where the victim makes regular DNS requests to a DNS server and domain which belong to an attacker.**
  > `DNS Tunneling`

---

## Task 8: Actions on Objectives

Tahap akhir ketika penyerang menjalankan tujuan utama serangannya dengan akses langsung (_hands-on keyboard access_) pada lingkungan korban.

- **Aktivitas yang Dilakukan Penyerang:**
  - Mengumpulkan kredensial pengguna.
  - Melakukan eskalasi hak akses (_privilege escalation_, misalnya menuju _domain administrator_).
  - Melakukan pengintaian internal (_internal reconnaissance_) terhadap perangkat lunak internal.
  - Bergerak secara menyamping (_lateral movement_) di seluruh jaringan perusahaan.
  - Mengumpulkan dan mengeksfiltrasi data sensitif.
  - Menghapus cadangan (_backups_) dan **Shadow Copy** (teknologi Microsoft Windows untuk membuat salinan cadangan atau _snapshot_ berkas/volume komputer meskipun sedang digunakan).
  - Menimpa atau merusak data (_overwrite/corrupt data_).

### Pertanyaan & Jawaban (Task 8)

- **What technology is included in Microsoft Windows that can create backup copies or snapshots of files or volumes on the computer, even when they are in use?**
  > `Shadow Copy`

---

## Task 9: Conclusion & Practical Analysis (Target Cyber-Attack 2013)

- **Ringkasan Kasus:** Serangan siber terhadap **Target** dimulai pada **27 November 2013** dan berdampak pada sekitar **40 juta akun kartu kredit dan debit** antara **27 November – 15 Desember 2013**. Target mengonfirmasi pelanggaran pada **19 Desember 2013** dan membayar denda penyelesaian sebesar **$18,5 juta**.
- **6 Item Pemetaan Kill Chain pada Static Site Lab:**
  1. `spearphishing attachment`
  2. `exploit public-facing application`
  3. `powershell`
  4. `dynamic linker hijacking`
  5. `fallback channels`
  6. `data from local system`

![alt text](image.png)

### Pertanyaan & Jawaban (Task 9)

- **What is the flag after you complete the static site?**
  > `THM{7HR347_1N73L_12_4w35om3}`
