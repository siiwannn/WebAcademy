<div align="center">

# WebAcademy

### Catatan belajar keamanan web — dari lab, untuk hunting nyata

[![PortSwigger Web Security Academy](https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-FF6633?logo=portswigger&logoColor=white)](https://portswigger.net/web-security)
[![License: MIT](https://img.shields.io/badge/Lisensi-MIT-blue.svg)](LICENSE)

</div>

Arsip catatan belajar dan writeup teknis dari **PortSwigger Web Security Academy**.

Setiap catatan ditulis dengan satu tujuan: bukan sekadar menyelesaikan lab, tapi memahami **akar masalahnya**, **kenapa eksploitasinya bekerja**, dan **bagaimana pola yang sama muncul di target nyata** saat bug bounty hunting.

> Lab adalah tempat latihan. Yang dibawa pulang adalah polanya.

---

## Untuk Siapa Catatan Ini?

Catatan ini terbuka untuk siapa pun yang sedang belajar keamanan web — pemula yang baru mulai PortSwigger, mahasiswa, maupun hunter yang ingin mengulang pola tertentu sebelum hunting.

Bahasa yang dipakai Bahasa Indonesia, dengan istilah teknis tetap dalam Bahasa Inggris agar mudah dicocokkan dengan materi aslinya. Kalau ada bagian yang membingungkan atau keliru, silakan buka *issue* — koreksi sangat dihargai.

> Catatan ini untuk tujuan belajar dan pengujian yang sah. Gunakan hanya pada sistem yang kamu miliki atau yang secara eksplisit mengizinkan pengujian, seperti lab dan program bug bounty dalam scope-nya.

---

## Cara Membaca Catatan Ini

Setiap writeup mengikuti struktur yang sama, supaya gampang dibuka lagi pas hunting:

| Bagian | Isi |
|---|---|
| **Inti** | Satu kalimat yang merangkum celahnya |
| **Lab** | Penyelesaian lab, singkat dan langsung ke payload |
| **Di dunia nyata** | Bagaimana celah ini muncul di aplikasi beneran, dan kenapa filter aslinya lebih ketat |
| **Hunting** | Langkah mencari celah ini di target nyata, dari tanda-tanda sampai bukti |
| **Checklist** | Ringkasan cepat yang bisa dicek ulang sebelum report |

---

## Fokus Pembelajaran

- **Autentikasi dan sesi** — JWT, OAuth, serta alur reset password
- **Kontrol akses** — otorisasi, IDOR, dan celah logika bisnis
- **Server-side** — SSRF, host header attacks, dan cache poisoning
- **Keamanan API** — mass assignment, parameter pollution, dan endpoint tersembunyi
- **GraphQL** — query introspection dan kebocoran field
- **Injeksi** — validasi input dan filter bypass

---

## Indeks Catatan

<details>
<summary><strong>Serangan JWT</strong> — 8 lab</summary>

- [Unverified Signature](JWT-Attack/jwt-01-unverified-signature.md)
- [Bypass `alg:none`](JWT-Attack/jwt-02-alg-none.md)
- [Weak Signing Key](JWT-Attack/jwt-03-weak-signing-key.md)
- [JWK Injection](JWT-Attack/jwt-04-jwk-injection.md)
- [JKU Injection](JWT-Attack/jwt-05-jku-injection.md)
- [KID Path Traversal](JWT-Attack/jwt-06-kid-path-traversal.md)
- [Algorithm Confusion](JWT-Attack/jwt-07-algorithm-confusion.md)
- [Algorithm Confusion (No Exposed Key)](JWT-Attack/jwt-08-alg-confusion-no-exposed-key.md)

Catatan pendukung: [Ringkasan JWT](JWT-Attack/jwt-summary.md) · [Penyalahgunaan KID](JWT-Attack/jwt-kid-abuse-notes.md)

</details>

<details>
<summary><strong>Pengujian API</strong> — 5 lab</summary>

- [Server-Side Parameter Pollution pada Query String](API-TESTING/Exploiting-Server-Side-Parameter-Pollution-in-a-Query-String.md)
- [Server-Side Parameter Pollution pada REST URL](API-TESTING/Exploiting-Server-Side-Parameter-Pollution-in-a-REST-URL.md)
- [Mass Assignment Vulnerability](API-TESTING/Exploiting-a-Mass-Assignment-Vulnerability.md)
- [Eksploitasi Endpoint API melalui Dokumentasi](API-TESTING/Exploiting-an-API-Endpoint-Using-Documentation.md)
- [Menemukan dan Mengeksploitasi Endpoint API yang Tidak Terpakai](API-TESTING/Finding-and-Exploiting-an-Unused-API-Endpoint.md)

</details>

<details>
<summary><strong>Serangan HTTP Host Header</strong> — 7 lab</summary>

- [Authentication Bypass](Host-Header/Authentication-Bypass.md)
- [Host Validation Bypass via Connection State Attack](Host-Header/Host-Validation-Bypass-via-Connection-State-Attack.md)
- [Password Reset Poisoning](Host-Header/Password-Reset-Poisoning.md)
- [Password Reset Poisoning via Hanging Markup](Host-Header/Password-Reset-Poisoning-via-Hanging-Markup.md)
- [Routing-Based SSRF via Host Header](Host-Header/Routing-Based-SSRF-via-Host-Header.md)
- [SSRF via Flawed Request Parsing](Host-Header/SSRF-via-Flawed-Request-Parsing.md)
- [Web Cache Poisoning via Ambiguous Requests](Host-Header/Web-Cache-Poisoning-via-Ambiguous-Requests.md)

</details>

<details>
<summary><strong>Web Cache Deception</strong> — 5 lab</summary>

- [Cache Server Normalization](Web-Cache-Deception/Exploiting-Cache-Server-Normalization-for-Web-Cache-Deception.md)
- [Exact Match Cache Rules](Web-Cache-Deception/Exploiting-Exact-Match-Cache-Rules-for-Web-Cache-Deception.md)
- [Origin Server Normalization](Web-Cache-Deception/Exploiting-Origin-Server-Normalization-for-Web-Cache-Deception.md)
- [Path Delimiters](Web-Cache-Deception/Exploiting-Path-Delimiters-for-Web-Cache-Deception.md)
- [Path Mapping](Web-Cache-Deception/Exploiting-Path-Mapping-for-Web-Cache-Deception.md)

</details>

<details>
<summary><strong>Celah API GraphQL</strong> — 2 lab</summary>

- [Mengakses Postingan GraphQL Privat](GraphQL/Accessing-private-GraphQL-posts.md)
- [Kebocoran Field GraphQL Privat secara Tidak Sengaja](GraphQL/Accidental-exposure-of-private-GraphQL-fields.md)

</details>

<details>
<summary><strong>Server-Side Request Forgery (SSRF)</strong> — 3 lab</summary>

- [SSRF Dasar terhadap Server Lokal](SSRF/Basic-SSRF-against-the-Local-Server.md)
- [SSRF dengan Filter Input Berbasis Blacklist](SSRF/SSRF-with-blacklist-based-input-filter.md)
- [SSRF dengan Filter Input Berbasis Whitelist](SSRF/SSRF-with-whitelist-based-input-filter.md)

</details>

<details>
<summary><strong>Autentikasi OAuth</strong> — 1 lab</summary>

- [SSRF melalui OpenID Dynamic Client Registration](OAuth/SSRF-via-OpenID-Dynamic-Client-Registration.md)

</details>

<details>
<summary><strong>Celah Logika Bisnis</strong> — 1 lab</summary>

- [Bypass Autentikasi melalui Encryption Oracle](Business-Logic/Authentication-bypass-via-encryption-oracle.md)

</details>

<details>
<summary><strong>Cross-Site Request Forgery (CSRF)</strong> — 1 lab</summary>

- [Bypass SameSite Strict via Client-Side Redirect](CSRF/samesite-strict-bypass-client-side-redirect.md)

</details>

---

## Metodologi

Setiap writeup mengikuti alur yang sama agar mudah dibandingkan dan dipelajari kembali:

1. **Identifikasi** — tentukan titik input dan perilaku aplikasi yang mencurigakan.
2. **Analisis** — pahami akar masalah dan asumsi yang salah di sisi server.
3. **Pembuktian** — buktikan dampaknya dengan cara paling bersih, utamakan akun dan data milik sendiri.
4. **Perbaikan** — rumuskan kontrol defensif yang menghilangkan akar masalah.

Penekanan ada pada penalaran dan pola yang dapat dipakai ulang saat hunting, bukan tangkapan layar langkah demi langkah.

---

## Tools

- **Burp Suite** — Repeater, Intruder, dan Collaborator
- **Browser DevTools** — inspeksi request dan penyimpanan sisi klien
- **JWT tooling** — decoding, signing, dan wordlist kustom
- **GraphQL** — query introspeksi dan eksplorasi schema

---

## Referensi

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [Web Security Academy Learning Paths](https://portswigger.net/web-security/learning-paths)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)

---

## Lisensi

Dirilis di bawah [MIT License](LICENSE).

© 2026 Rijwan Maulana
