# Bab 26 · Detection Quality

Specialization / SOC & Detection Engineering  
**Prasyarat** — Bab 25

**Tujuan** — Mengukur mutu deteksi dengan data berlabel, menjelaskan kesalahan pengukuran, dan memutuskan kapan suatu aturan perlu ditinjau.

**Latihan** — Gunakan 30 event sintetis berlabel. Susun confusion matrix, hitung precision dan recall, lalu jelaskan biaya dua jenis kesalahan.

## 26.01 Detection Specification

1. Risiko dan perilaku yang diamati
2. Kontrak data per sumber
3. Cakupan identitas dan layanan
4. Asumsi waktu dan korelasi
5. Syarat ketersediaan data

## 26.02 Validation Dataset

6. Kelas positif dan negatif sintetis
7. Contoh aktivitas normal yang mirip
8. Kebenaran label dan proses review
9. Pemisahan data evaluasi
10. Kasus tepi dan urutan waktu

## 26.03 Quality Metrics

11. True positive dan true negative
12. Penghitungan salah deteksi dan kasus terlewat
13. Precision dan recall
14. Pengaruh kelangkaan kejadian
15. Beban peninjauan per analis

## 26.04 Detection Lifecycle

16. Versi dan pemilik deteksi
17. Persetujuan perubahan
18. Pemantauan perubahan pola data
19. Kebijakan pengecualian berbatas waktu
20. Penghentian aturan yang tidak relevan

## Referensi

1. scikit-learn — [Metrics and Scoring](https://scikit-learn.org/stable/modules/model_evaluation.html)
2. MITRE — [ATT&CK](https://attack.mitre.org/)
3. NIST SP 800-92 — [Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
4. OWASP — [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
5. NIST SP 800-61 Rev. 3 — [Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
