# CSRF: SameSite Strict bypass via client-side redirect

- **Platform:** PortSwigger Web Security Academy
- **Level:** Practitioner
- **Kategori:** CSRF
- **Akun lab:** `wiener:peter`
- **Tujuan:** ubah email korban lewat CSRF, pakai exploit server

---

## 1. Ringkasan singkat

Cookie session memakai `SameSite=Strict`, jadi CSRF langsung dari exploit server gagal (cookie ditahan).
Bypass: pakai **client-side redirect** di halaman konfirmasi komentar sebagai *gadget*, sehingga request berbahaya dikirim oleh **halaman LAB sendiri** (same-site) dan cookie ikut terkirim.

**Satu kalimat inti:**
> Cookie Strict cuma dikirim kalau request dikirim dari halaman situs itu sendiri. Lab ini membuat halaman LAB sendiri yang mengirim request jahatnya.

---

## 2. Recon

### a. Endpoint target
`POST /my-account/change-email`
- Tidak ada CSRF token → potensi CSRF.

### b. Cek SameSite
Lihat **response** `POST /login` di Burp (HTTP history), cari header:

```
Set-Cookie: session=...; Secure; HttpOnly; SameSite=Strict
```

> Catatan: atribut SameSite tidak kelihatan di halaman. Adanya di header `Set-Cookie`, jadi harus dilihat lewat Burp.

### c. Endpoint ganti email menerima GET?
Di Burp Repeater: klik kanan request → **Change request method**. Kirim.
Hasil: email tetap berubah → endpoint menerima GET (ini syarat teknik ini).

---

## 3. Cari gadget

Post komentar di blog. Alurnya:

1. Redirect ke `/post/comment/confirmation?postId=x`
2. Setelah beberapa detik, JavaScript memindahkan ke `/post/x`

File yang mengatur: `/resources/js/commentConfirmationRedirect.js`

Logikanya kira-kira:

```js
redirectOnConfirmation = (blogPath) => {
    setTimeout(() => {
        const url = new URL(window.location);
        const postId = url.searchParams.get("postId");
        window.location = blogPath + '/' + postId;
    }, 3000);
}
```

**Masalah:** `postId` dari URL langsung ditempel ke path redirect tanpa validasi.

Tes path traversal:

```
/post/comment/confirmation?postId=1/../../my-account
```

Browser menormalisasi `/post/1/../../my-account` menjadi `/my-account`.
Artinya: kita bisa mengontrol tujuan redirect, dan redirect-nya dilakukan oleh **JS milik LAB**.

---

## 4. Exploit

Di exploit server (body):

```html
<script>
    document.location = "https://YOUR-LAB-ID.web-security-academy.net/post/comment/confirmation?postId=1/../../my-account/change-email?email=pwned%40web-security-academy.net%26submit=1";
</script>
```

Poin penting:
- `%26` = `&` yang di-encode, supaya `submit=1` tetap menjadi bagian dari nilai `postId`. Kalau `&` mentah, `submit=1` dianggap parameter milik URL konfirmasi.
- `%40` = `@`
- Test ke diri sendiri dulu. Sebelum **Deliver to victim**, ganti email di payload supaya tidak sama dengan email akunmu.

---

## 5. Kenapa ini bisa berhasil

Browser menentukan same-site / cross-site dari **halaman yang memulai request** dibanding **tujuan request**.

| Langkah | Halaman yang terbuka | Tujuan | Cookie Strict |
|---|---|---|---|
| 1. Exploit server → `/post/comment/confirmation` | exploit-server | LAB | ditahan (tidak masalah, halaman ini publik) |
| 2. JS LAB → `/my-account/change-email?...` | **LAB** | LAB | **dikirim** (same-site) |

Langkah 1 cuma untuk **masuk ke halaman LAB**. Setelah itu langkah 2 dikirim oleh halaman LAB sendiri, jadi dianggap same-site.

**Analogi:** kartu akses cuma ditunjukkan kalau kamu sudah di dalam gedung. Kita bikin korban masuk gedung dulu lewat pintu publik, lalu "orang dalam" (JS milik LAB) yang menyuruhnya ke ruangan sensitif.

### Kenapa harus GET?
Redirect lewat `window.location` hanya bisa membuat navigasi **GET**. Kalau endpoint hanya menerima POST, gadget redirect tidak bisa dipakai.

### Kenapa server-side redirect biasa tidak cukup?
Redirect sisi server (HTTP 302) tidak membuat navigasi baru. Browser tetap menganggap rantai request dimulai dari situs attacker, jadi cookie Strict tetap ditahan.
Client-side redirect berbeda: halaman target dimuat dulu, lalu JS-nya memulai navigasi **baru** dari situs target.

---

## 6. Catatan konsep

### same-site vs cross-site
- **Site** = domain utama (misal `target.com`). Subdomain dan port **tidak dihitung**.
- `blog.target.com` → `target.com` = **same-site**
- `evil.com` → `target.com` = **cross-site**

### same-origin (bonus, beda topik)
- **Origin** = skema + host + port, harus sama persis.
- Same-origin selalu same-site, tapi same-site belum tentu same-origin.
- SameSite cookie memakai konsep **site**. Same-Origin Policy / CORS memakai konsep **origin**.

### Nilai SameSite

| Nilai | Cookie dikirim dari situs lain? |
|---|---|
| `Strict` | Tidak pernah, termasuk klik link |
| `Lax` | Hanya navigasi GET tingkat atas (pindah halaman). POST/fetch/iframe/gambar ditahan |
| `None` | Selalu dikirim (wajib `Secure`) |

- Atribut tidak ditulis: Chrome memperlakukan seperti `Lax` (browser lain bisa beda, selalu cek `Set-Cookie`).
- **Top-level navigation** = browser pindah halaman (klik link, `document.location`), bukan request di latar belakang.

---

## 7. Checklist hunting (dunia nyata)

1. Ada **CSRF token** dan divalidasi benar? (hapus, ubah, pakai token akun lain)
2. Atribut **SameSite** cookie apa? (`Set-Cookie` di response login)
3. Endpoint aksi sensitif menerima **GET**?
4. Kalau `Strict`: cari **gadget** di dalam situs (client-side redirect, open redirect sisi klien, dll.)
5. Kalau `Lax` / kosong dan aksi bisa lewat GET: navigasi GET lintas situs mungkin sudah cukup, tanpa gadget
6. Kalau `None`: tidak ada proteksi dari SameSite, CSRF token jadi satu-satunya pertahanan
7. Tes PoC dari **domain berbeda** (exploit server). Jangan dari console tab target, karena itu same-site dan hasilnya menyesatkan

---

## 8. Mitigasi

- Pakai **CSRF token** yang divalidasi di server. SameSite hanya lapisan tambahan.
- Jangan izinkan aksi yang mengubah state lewat **GET**.
- **Validasi input** di JS redirect (misal `postId` harus angka), jangan langsung ditempel ke path.
- Hindari redirect client-side yang tujuannya dikontrol dari URL.

---

## 9. Pelajaran

- `SameSite=Strict` **bukan pengganti** CSRF token.
- Gadget di dalam situs target bisa "meminjam" status same-site.
- Yang dicek browser: **dari halaman mana request dimulai**, bukan ke mana tujuannya.
- Lihat bukti sendiri di Burp: request cross-site langsung **tanpa** header `Cookie`, request dari gadget **dengan** header `Cookie`.

---

## Referensi

- PortSwigger Web Security Academy: CSRF dan SameSite cookies
