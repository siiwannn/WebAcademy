<div align="center">

# WebAcademy

**Web security research notes — PortSwigger labs, rewritten for real-world hunting**

[![PortSwigger Web Security Academy](https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-FF6633?logo=portswigger&logoColor=white)](https://portswigger.net/web-security)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: ID](https://img.shields.io/badge/Bahasa-Indonesia-red.svg)](#)

</div>

---

## `~$ whoami`

Security learner dari Indonesia, fokus di **web application security** dan **bug bounty hunting**. Repository ini adalah arsip riset pribadi dari [PortSwigger Web Security Academy](https://portswigger.net/web-security) — setiap lab ditulis ulang bukan sebagai langkah demi langkah, tapi sebagai **pola serangan** yang bisa dikenali lagi di target nyata.

Fokus riset: autentikasi & sesi, kontrol akses, keamanan API, dan server-side vulnerabilities.

## `~$ cat approach.md`

Lab yang selesai tidak otomatis jadi skill. Yang membuat catatan ini berbeda:

- **Root cause dulu, payload belakangan** — kenapa celahnya ada, asumsi apa yang salah di sisi server.
- **Lab singkat, real-world dalam** — penyelesaian lab diringkas; bagian terbesar adalah bagaimana celah ini muncul di aplikasi nyata dan bagaimana mencarinya.
- **Bukti yang bersih** — pembuktian diutamakan memakai akun dan data sendiri, sesuai scope program.
- **Checklist yang bisa dipakai ulang** — setiap writeup ditutup ringkasan cepat untuk dibuka lagi sebelum hunting atau report.

## `~$ ls featured/`

Writeup pilihan untuk mulai membaca:

| Writeup | Kenapa menarik |
|---|---|
| [SSRF — Whitelist Filter Bypass](SSRF/SSRF-with-whitelist-based-input-filter.md) | Parser differential: validator dan fetcher membaca URL yang sama secara berbeda |
| [JWT — Algorithm Confusion](JWT-Attack/jwt-07-algorithm-confusion.md) | RS256 dipaksa jadi HS256, public key berubah jadi signing key |
| [API — Mass Assignment](API-TESTING/Exploiting-a-Mass-Assignment-Vulnerability.md) | Field tersembunyi di request mengubah privilege akun |
| [CSRF — SameSite Strict Bypass](CSRF/samesite-strict-bypass-client-side-redirect.md) | Client-side redirect memutarbalikkan perlindungan SameSite |

## `~$ ls notes/`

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


## `~$ cat structure.md`

```
WebAcademy/
├── API-TESTING/          # Parameter pollution, mass assignment, hidden endpoints
├── Business-Logic/       # Celah logika bisnis & alur aplikasi
├── CSRF/                 # Cross-site request forgery & SameSite bypass
├── GraphQL/              # Introspection & kebocoran field privat
├── Host-Header/          # Password reset poisoning, routing SSRF, cache poisoning
├── JWT-Attack/           # Alg confusion, JWK/JKU injection, kid traversal
├── OAuth/                # Celah alur OAuth & OpenID
├── SSRF/                 # Blacklist & whitelist filter bypass
├── Web-Cache-Deception/  # Cache normalization & path mapping
├── LICENSE
└── README.md             # File ini — indeks utama
```

## `~$ cat methodology.md`

Setiap writeup mengikuti struktur yang sama:

1. **Inti** — satu kalimat yang merangkum celahnya.
2. **Lab** — penyelesaian singkat, langsung ke payload dan alasan kenapa bekerja.
3. **Di dunia nyata** — bagaimana celah ini muncul di aplikasi beneran, dan kenapa pertahanan aslinya lebih ketat dari lab.
4. **Hunting** — tanda-tanda, parameter, dan langkah mencari celah ini di target nyata.
5. **Checklist** — ringkasan cepat sebelum report.

Tools yang dipakai: **Burp Suite** (Repeater, Intruder, Collaborator), Browser DevTools, dan JWT tooling.

## Referensi

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [Web Security Academy Learning Paths](https://portswigger.net/web-security/learning-paths)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)

## Disclaimer

Catatan ini untuk tujuan belajar dan pengujian yang sah. Gunakan hanya pada sistem yang kamu miliki atau yang secara eksplisit mengizinkan pengujian — lab, CTF, dan program bug bounty dalam scope-nya.

Koreksi dan diskusi sangat dihargai — silakan buka *issue*.

## Lisensi

Dirilis di bawah [MIT License](LICENSE).

© 2026 Rijwan Maulana
