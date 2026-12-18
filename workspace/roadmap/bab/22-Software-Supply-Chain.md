# Bab 22 · Software Supply Chain

Advanced / Cloud & Supply Chain  
**Prasyarat** — Bab 11, 13, 21

**Tujuan** — Menelusuri asal artefak dari pemasok sampai rilis serta menentukan kapan tim harus menunda distribusi.

**Latihan** — Buat lembar persetujuan rilis untuk aplikasi rekaan. Sertakan daftar komponen, asal build, persetujuan, dan satu alasan penolakan.

## 22.01 Supplier Dependencies

1. Pemasok langsung dan tidak langsung
2. Ketergantungan transitif
3. Komponen kritis dan penggantinya
4. Ketentuan dukungan pemasok
5. Risiko penghentian layanan

## 22.02 Component Inventory

6. Tujuan SBOM dan audiens
7. Nama, versi, dan pengenal komponen
8. Hubungan antarkomponen
9. Pencocokan advisori dengan inventaris
10. Batas informasi yang diberikan SBOM

## 22.03 Build Integrity

11. Asal kode sumber dan review
12. Isolasi lingkungan build
13. Pembatasan kredensial pipeline
14. Digest dan penandatanganan artefak
15. Provenance dan attestation SLSA

## 22.04 Consumption Policy

16. Identitas penerbit tepercaya
17. Pemeriksaan bukti sebelum distribusi
18. Penanganan bukti yang hilang
19. Penarikan artefak dan notifikasi
20. Pembaruan daftar kepercayaan

## Referensi

1. NIST SP 800-161 Rev. 1 — [Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
2. NIST SP 800-218 — [Secure Software Development Framework 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)
3. SLSA 1.2 — [Supply Chain Levels for Software Artifacts](https://slsa.dev/spec/v1.2/)
4. OWASP — [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
5. NIST SP 800-204D — [Supply Chain Security in CI/CD Pipelines](https://csrc.nist.gov/pubs/sp/800/204/d/final)
