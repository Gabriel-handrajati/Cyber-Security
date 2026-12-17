# Cyber Security

## Penulisan materi

- Ikuti arahan dan cakupan materi pengguna. Tulis catatan Markdown di `content/` dalam bahasa Indonesia yang jelas. Pertahankan istilah teknis, contoh, batasan, dan pengecualian penting.
- Gunakan Caveman hanya untuk respons chat dan laporan kerja. Tulis materi belajar dengan kalimat lengkap.
- Baca hanya sumber, bagian catatan, dan indeks yang relevan. Edit bagian yang diperlukan. Laporkan perubahan dan kendala secara singkat tanpa menyalin ulang catatan ke chat.

## Sumber dan referensi

- Setiap rangkuman baru atau yang diperbarui wajib diakhiri dengan satu bagian `## Referensi` setelah `## Topik Terkait` jika bagian tersebut ada. Ikuti pola repo [Software-Engineering](https://github.com/Gabriel-handrajati/Software-Engineering).
- Gunakan materi pengguna sebagai dasar. Verifikasi definisi, standar, rekomendasi, dan klaim teknis penting menggunakan sumber primer tepercaya yang relevan. Jika ada perbedaan, jelaskan konteks atau versi yang berbeda kepada pengguna.
- Utamakan NIST untuk standar dan panduan keamanan, CISA untuk advisori, IETF/RFC Editor untuk protokol, OWASP untuk keamanan aplikasi, MITRE ATT&CK untuk taktik dan teknik, serta dokumentasi resmi vendor untuk fitur produk. Gunakan publikasi ilmiah yang ditelaah sejawat untuk temuan riset.
- Buka dan periksa isi sumber sebelum mengutip. Pastikan tautan langsung menuju dokumen yang mendukung materi. Periksa versi, status revisi, dan dokumen pengganti. Jangan mengandalkan cuplikan pencarian, forum, blog tanpa otoritas, atau jawaban AI sebagai bukti.
- Cantumkan hanya sumber yang benar-benar digunakan. Gunakan daftar bernomor dengan nama penerbit, judul bertautan, tahun jika tersedia, serta nomor dokumen, versi, atau bagian spesifik bila relevan. Jangan mengarang metadata atau URL.
- Jika bukti belum tersedia, tandai klaim sebagai perlu verifikasi dan laporkan kekurangannya. Jangan menyatakan catatan sudah terverifikasi.
- Pelihara daftar umum di `content/References & Research Sources.md`. Buat jika belum ada saat menulis rangkuman pertama. Kelompokkan sumber berdasarkan topik dan hindari duplikasi. Akhiri setiap rangkuman dengan tautan ke daftar umum seperti contoh berikut.

### Contoh format untuk materi Zero Trust

```markdown
## Referensi

1. NIST, [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) (2020).

Daftar rujukan umum: [[References & Research Sources]].
```

Sesuaikan referensi dengan isi rangkuman. Jangan menyalin contoh ke topik yang tidak berkaitan.


## Curriculum Structure

Follow the user-defined FigJam roadmap.

Hierarchy:
1. Domain
2. Topic
3. Chapter
4. Subchapter
5. Learning Material

Rules:
- Preserve the original curriculum hierarchy.
- Preserve topic names, numbering, and sequence.
- Each topic and chapter uses a separate folder.
- Each subchapter uses one Markdown file.
- Each learning material uses an H2 heading.
- Preserve chapter learning objectives.
- Cover every listed learning material.
- Never silently skip, merge, or reorder materials.
- Do not modify the curriculum without approval.
- Process only the requested scope.
- Reuse verified references when applicable.
- Maintain consistent terminology across chapters.