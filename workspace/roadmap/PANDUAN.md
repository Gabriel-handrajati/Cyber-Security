# Cyber Security · Roadmap belajar

**24 bab inti + 8 spesialisasi pilihan.** Setiap topik memuat dua bab. Tiap bab memuat empat subbab, masing-masing dengan lima butir materi. Satu jalur lengkap dengan satu spesialisasi berisi 26 bab.

## Cara belajar

1. Pelajari Bab 01–08, lanjutkan ke 09–16, lalu 17–24. Coba latihan lebih dulu jika sudah punya catatan Software Engineering tentang topik yang sama. Kalau kamu bisa menjelaskan jawaban dan buktinya, cukup tautkan catatan lama.
2. Pilih satu jalur spesialisasi sesuai hasil kerja yang ingin kamu buat. Prasyarat menunjukkan bab yang perlu ditinjau. Urutan ini merupakan rancangan belajar mandiri, bukan jenjang resmi NIST atau persyaratan sertifikasi.
3. Pakai portal kampus fiktif sebagai studi kasus berulang. Gunakan data sintetis, diagram, atau lingkungan milik sendiri yang diizinkan. Jangan unggah log asli, identitas pribadi, kunci akses, atau materi privat ke repositori publik.
4. Di FigJam, buat satu bagian per topik. Sambungkan bab ke empat subbab. Gunakan lima butir di bawah setiap subbab sebagai satu blok teks. Setelah Quartz terbit, tempel URL halaman pada simpul subbab.
5. Di Obsidian, satu subbab menjadi satu catatan. Contoh jalur: `content/01. Security Foundations/01. Security Fundamentals/01.01 Security Objectives.md`. Pakai kelima butir sebagai heading H2. Nomor materi 01–20 dimulai lagi pada setiap bab.
6. Bab selesai jika kamu bisa menjelaskan empat subbab, mengerjakan latihan tanpa menyalin contoh, dan menunjukkan rujukan untuk keputusan penting. Perbaiki bagian yang belum didukung bukti.

## Peta belajar


### Beginner

Kriteria untuk lanjut — Telusuri satu login dari DNS hingga izin data. Jelaskan peran TLS dan tunjukkan bukti dari log buatan.

- **01. Security Foundations** — 01 Security Fundamentals · 02 People, Ethics & Safety
- **02. Computers & Networks** — 03 Operating Systems · 04 Network Fundamentals
- **03. Web, Data & Scripting** — 05 Web & Data Foundations · 06 Python for Security Data
- **04. Cryptography & Identity** — 07 Applied Cryptography · 08 Identity & Access Basics

### Intermediate

Kriteria untuk lanjut — Dari log simulasi, tentukan prioritas, jelaskan tindakan respons, lalu periksa hasil pemulihan.

- **05. Infrastructure Defense** — 09 Endpoint Hardening · 10 Network Defense
- **06. Secure Applications** — 11 Secure Software Lifecycle · 12 Web & API Protection
- **07. Exposure & Monitoring** — 13 Vulnerability Management · 14 Security Monitoring
- **08. Response & Recovery** — 15 Incident Response · 16 Business Continuity

### Advanced

Kriteria untuk lanjut — Pertahankan tiga prioritas keamanan portal kampus dengan bukti, pemilik, dan ukuran keberhasilan.

- **09. Governance & Privacy** — 17 Risk & Control Assurance · 18 Privacy Engineering
- **10. Security Architecture** — 19 Threat Modeling · 20 Zero Trust Architecture
- **11. Cloud & Supply Chain** — 21 Cloud Security Architecture · 22 Software Supply Chain
- **12. Security Program Design** — 23 Intelligence & Detection Strategy · 24 Integrated Security Program

### Specialization

Pilih satu pasangan bab. Sesuaikan dengan pekerjaan yang diminati di [NIST NICE](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-cybersecurity-workforce-framework-resource-center/current).

- **13. SOC & Detection Engineering** — 25 SOC Operations · 26 Detection Quality
  - Tinjau Bab 06, 14, 15, 23. Hasil akhir — Antrean kasus dan evaluasi akurasi deteksi.
- **14. Digital Forensics & Incident Response** — 27 Digital Evidence · 28 Incident Reconstruction
  - Tinjau Bab 03, 14, 15, 16. Hasil akhir — Catatan bukti dan rekonstruksi insiden.
- **15. Application & Product Security** — 29 Product Security Design · 30 API Assurance
  - Tinjau Bab 05, 11, 12, 19. Hasil akhir — Matriks ASVS dan kontrak keamanan API.
- **16. Cloud & Platform Security** — 31 Container Security · 32 Platform Guardrails
  - Tinjau Bab 09, 10, 21, 22. Hasil akhir — Review cluster dan kebijakan platform.
- **17. Governance, Risk & Compliance** — 33 Governance & Third Parties · 34 Audit & Assurance
  - Tinjau Bab 13, 17, 18, 24. Hasil akhir — Penilaian pemasok dan kertas kerja audit.
- **18. Operational Technology Security** — 35 OT Systems & Safety · 36 OT Resilience
  - Tinjau Bab 10, 15, 16, 19. Hasil akhir — Peta proses fisik dan simulasi pemulihan.
- **19. Identity & Access Management** — 37 Federation & Single Sign-On · 38 Identity Governance
  - Tinjau Bab 07, 08, 20, 21. Hasil akhir — Diagram SSO dan review perubahan akses.
- **20. AI & Data Security** — 39 AI Risk Management · 40 Secure AI Applications
  - Tinjau Bab 06, 18, 19, 22. Hasil akhir — Daftar risiko dan evaluasi asisten Obsidian.


## Pemetaan proyek akhir

Keenam fungsi [NIST CSF 2.0](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final) berjalan berdampingan. Tabel ini menunjukkan contoh bukti belajar untuk portal kampus. Gunakan [NICE](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-cybersecurity-workforce-framework-resource-center/current) untuk membandingkan tugas, pengetahuan, dan keterampilan dengan peran yang kamu minati.

| Fungsi | Bab | Pertanyaan | Bukti |
|---|---|---|---|
| Govern | 17, 18, 24 | Siapa yang memutuskan risiko mana yang diterima? | Daftar risiko, pemilik, dan alasan keputusan |
| Identify | 01, 09, 13 | Aset dan layanan mana yang paling terdampak? | Inventaris aset dan prioritas perbaikan |
| Protect | 07, 08, 10, 12 | Siapa boleh membaca atau mengubah nilai? | Matriks izin dan diagram batas akses |
| Detect | 06, 14, 23 | Bagaimana membedakan sinyal penting dari aktivitas normal? | Linimasa dan alasan eskalasi |
| Respond | 15, 24 | Siapa yang bertindak dan apa batas kewenangannya? | Tiket insiden dan catatan keputusan |
| Recover | 16, 24 | Bukti apa yang menunjukkan layanan sudah pulih? | Hasil uji pemulihan terhadap RTO dan RPO |

## Cara menggunakan sumber

Referensi tiap bab adalah titik awal riset. Buka bagian yang mendukung klaim dan periksa versi, revisi, atau penggantinya saat menulis. Rujukan lama tentang log, forensik, dan firewall dipakai untuk prinsip dasar. Untuk konfigurasi produk, gunakan dokumentasi vendor versi yang dipakai. Standar dan kerangka ini tidak otomatis menjadi kewajiban hukum di Indonesia.

## Pemakaian paket

- Simpan folder ini di luar `content/` agar kerangka dan catatan kerja tidak otomatis menjadi halaman Quartz. Contoh lokasi di repo adalah `_workspace/roadmap/`.
- Folder `figjam/` memuat peta vektor SVG. Gunakan sebagai acuan visual. Jika aplikasi menampilkan peta sebagai satu gambar, ambil blok per subbab dari `teks/` untuk ditempel sebagai teks yang bisa disunting di FigJam. Konektor, simpul, dan URL Quartz perlu dibuat di papanmu.
- Di OpenCode, buka `INDEKS.md` untuk memilih bab. Bila sudah tahu jalurnya, langsung sebut berkas di `bab/`. Beri sumber tambahan untuk subbab tersebut bila ada.

## Contoh prompt OpenCode

> Ikuti AGENTS.md. Baca hanya _workspace/roadmap/bab/01-Security-Fundamentals.md untuk struktur. Tulis catatan 01.01 Security Objectives dengan lima materi sesuai urutan sebagai H2. Gunakan portal kampus fiktif sebagai contoh. Periksa bagian sumber primer yang relevan. Akhiri dengan Referensi bernomor dan tautan ke [[References & Research Sources]]. Tandai klaim yang belum terverifikasi. Laporkan lokasi file dan bagian yang perlu ditinjau tanpa mengulang isi catatan. Jangan publikasikan.
