# Bab 32 · Platform Guardrails

Specialization / Cloud & Platform Security  
**Prasyarat** — Bab 31

**Tujuan** — Mendesain kebijakan platform yang konsisten dan menentukan cara mengoreksi perubahan yang menyimpang dari rancangan.

**Latihan** — Buat katalog lima aturan platform cloud untuk tim aplikasi. Tampilkan contoh kebijakan, pengecualian, pemilik, dan masa berlaku.

## 32.01 Landing Zone Design

1. Pemisahan akun dan unit organisasi
2. Jaringan bersama dan batas tim
3. Identitas terpusat dan akses lokal
4. Pengumpulan log terpusat
5. Pemisahan data produksi dan pengujian

## 32.02 Infrastructure as Code

6. Kondisi yang dideklarasikan
7. Review perubahan sebelum penerapan
8. Proteksi berkas state
9. Pemilik modul dan versi sumber
10. Perbedaan konfigurasi aktual dan rencana

## 32.03 Policy as Code

11. Aturan preventif dan detektif
12. Input kebijakan dan keputusan
13. Contoh lulus dan gagal sintetis
14. Mode pemantauan sebelum penegakan
15. Persetujuan pengecualian sementara

## 32.04 Platform Assurance

16. Indikator kepatuhan per layanan
17. Prioritas perbaikan penyimpangan
18. Umpan balik untuk pemilik aplikasi
19. Pemulihan kebijakan sebelumnya
20. Evaluasi dampak terhadap pengembang

## Referensi

1. NIST SP 800-210 — [Access Control Guidance for Cloud Systems](https://csrc.nist.gov/pubs/sp/800/210/final)
2. AWS — [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
3. HashiCorp Terraform — [State](https://developer.hashicorp.com/terraform/language/state)
4. Open Policy Agent — [Policy Language](https://www.openpolicyagent.org/docs/policy-language)
5. NIST SP 800-53 Rev. 5 — [Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
