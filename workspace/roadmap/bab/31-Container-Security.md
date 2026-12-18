# Bab 31 · Container Security

Specialization / Cloud & Platform Security  
**Prasyarat** — Bab 09, 10, 21, 22

**Tujuan** — Menilai pemisahan beban kerja serta menetapkan kontrol untuk citra, identitas, jaringan, dan data platform.

**Latihan** — Tinjau diagram cluster fiktif. Identifikasi lima keputusan keamanan dan cantumkan bukti konfigurasi yang diperlukan.

## 31.01 Container Boundaries

1. Image, container, dan registry
2. Kernel bersama dan isolasi proses
3. Namespace dan batas sumber daya
4. Mode istimewa dan risiko host
5. Siklus hidup data persisten

## 31.02 Image Governance

6. Penerbit dan sumber base image
7. Komponen minimal yang dibutuhkan
8. Versi tetap dan digest
9. Verifikasi provenance
10. Pembaruan dan penggantian image

## 31.03 Kubernetes Workloads

11. Cluster, node, pod, dan namespace
12. Service account per workload
13. RBAC dan cakupan resource
14. Pod Security Standards
15. Admission policy dan pengecualian

## 31.04 Cluster Operations

16. Kebijakan komunikasi jaringan
17. Pengelolaan Secret dan rotasi
18. Audit perubahan cluster
19. Cadangan konfigurasi kritis
20. Rencana pembaruan platform

## Referensi

1. NIST SP 800-190 — [Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
2. Kubernetes — [Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
3. SLSA 1.2 — [Supply Chain Levels for Software Artifacts](https://slsa.dev/spec/v1.2/)
4. OWASP — [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
