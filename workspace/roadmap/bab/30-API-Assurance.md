# Bab 30 · API Assurance

Specialization / Application & Product Security  
**Prasyarat** — Bab 29

**Tujuan** — Merancang kontrak akses API dan menetapkan bukti yang dibutuhkan sebelum menyetujui perubahan layanan.

**Latihan** — Tinjau kontrak fiktif API transkrip nilai versi baru. Buat tabel akses per properti, perubahan kompatibilitas, dan syarat rilis.

## 30.01 API Contract

1. Inventaris endpoint dari spesifikasi
2. Pemilik dan konsumen API
3. Skema data masukan dan keluaran
4. Klasifikasi properti sensitif
5. Kompatibilitas dan penghentian dukungan versi

## 30.02 Delegated Access

6. Batas kewenangan aplikasi klien
7. Cakupan izin atau scope
8. Penerima token atau audience
9. Masa hidup otorisasi
10. Pencabutan persetujuan pengguna

## 30.03 Resource Governance

11. Kuota per konsumen dan tenant
12. Batas ukuran respons
13. Pagination dan biaya komputasi
14. Timeout dan batas percobaan ulang
15. Perlindungan alur bisnis penting

## 30.04 Operational Assurance

16. Persyaratan logging per aksi
17. Redaksi informasi saat terjadi error
18. Indikator kualitas layanan
19. Koordinasi perubahan dengan konsumen
20. Keputusan rilis dan rollback

## Referensi

1. OWASP API Security — [Top 10 API Security Risks 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
2. OWASP ASVS 5.0.0 — [Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
3. IETF RFC 9700 — [Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
4. OWASP — [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
