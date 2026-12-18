# Bab 37 · Federation & Single Sign-On

Specialization / Identity & Access Management  
**Prasyarat** — Bab 07, 08, 20, 21

**Tujuan** — Membedakan autentikasi dan delegasi akses serta menjelaskan batas kepercayaan dalam satu alur masuk federasi.

**Latihan** — Gambar SSO portal kampus. Tandai pihak yang memverifikasi identitas, penerima tiap token, dan tindakan saat sesi berakhir.

## 37.01 Federation Roles

1. Identity provider dan relying party
2. Hubungan kepercayaan antarpihak
3. Pengenal subjek lokal dan federatif
4. Assertion dan atribut yang dibagikan
5. Tingkat jaminan federasi atau FAL

## 37.02 OAuth Foundations

6. Resource owner dan client
7. Authorization server dan resource server
8. Pemberian hak melalui authorization code
9. Tujuan PKCE dan perlindungan redirect
10. Scope dan batas delegasi

## 37.03 OpenID Connect

11. OIDC sebagai lapisan identitas
12. Perbedaan ID token dan access token
13. Issuer, subject, dan audience
14. Validasi tanda tangan serta masa berlaku
15. Fungsi state dan nonce

## 37.04 Federated Session Design

16. Sesi lokal dan sesi penyedia identitas
17. Permintaan autentikasi ulang
18. Pembatasan pelepasan atribut
19. Perubahan kunci penyedia identitas
20. Logout dan batas pencabutan lintas aplikasi

## Referensi

1. NIST SP 800-63C-4 — [Federation and Assertions](https://csrc.nist.gov/pubs/sp/800/63/c/4/final)
2. IETF RFC 9700 — [Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
3. OpenID Foundation — [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
4. NIST SP 800-63B-4 — [Authentication and Authenticator Management](https://csrc.nist.gov/pubs/sp/800/63/b/4/final)
