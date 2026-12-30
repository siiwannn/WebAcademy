# SSRF with Whitelist-Based Input Filter

> **Inti dalam satu kalimat:** whitelist bisa ditipu kalau validator dan fetcher membaca URL yang sama dengan cara berbeda (*parser differential*).

| | |
|---|---|
| **Kategori** | Server-Side Request Forgery (SSRF) |
| **Level** | Practitioner |
| **Fitur lab** | Stock check (`stockApi`) |
| **Target lab** | `http://localhost/admin`, hapus user `carlos` |

---

## Lab-nya (singkat aja)

Whitelist hanya mengizinkan hostname `stock.weliketoshop.net`. Payload yang lolos:

```
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

Tiga trik yang bekerja sekaligus:

1. **`@` (embedded credentials)** — semua sebelum `@` dibaca sebagai username, bukan hostname. Validator melihat hostname `stock.weliketoshop.net` → lolos.
2. **`#` (fragment)** — semua setelah `#` diabaikan. Setelah decode, URL terbaca `http://localhost:80#...`, jadi fetcher benar-benar request ke `localhost`.
3. **Double encoding** — `#` → `%23` → `%2523`. Filter menolak `#` mentah, tapi `%2523` lolos dan baru menjadi `#` setelah decode berikutnya.

```
Validator  →  hostname = stock.weliketoshop.net  →  lolos whitelist
Fetcher    →  hostname = localhost               →  request ke internal
```

Selesai. Sisanya di bawah ini yang penting buat hunting beneran.

---

## Di Dunia Nyata Kayak Gimana?

Lab sengaja dibuat terlihat. Di target nyata, filter biasanya jauh lebih ketat:

- Embedded credentials (`@`) sering ditolak mentah-mentah.
- URL di-decode berkali-kali **sebelum** divalidasi, jadi double encoding ketahuan.
- Redirect dari domain whitelist ke alamat internal ikut diperiksa.
- Representasi IP alternatif dan DNS rebinding ikut diblokir.

Jadi payload lab jarang langsung bekerja. Yang dibawa pulang bukan payload-nya, tapi **polanya**:

> Cari tempat di mana validator dan fetcher bisa tidak sepakat soal URL yang sama, lalu uji perbedaan itu satu per satu.

---

## Hunting SSRF Real — Step by Step

### 1. Cari fitur yang fetch URL dari input user

Yang paling sering jadi pintu masuk:

- Import dari URL
- Webhook / callback
- Preview link
- Upload gambar dari URL
- PDF generator dari URL
- Test connection / integrasi pihak ketiga

### 2. Tandai parameternya di HTTP history

Parameter yang patut dicurigai:

```
url · uri · callback · webhook · imageUrl · fetch · proxy · redirect · host · endpoint
```

Tidak harus namanya persis begitu. Kuncinya: **nilai parameter itu dipakai server untuk membuat request keluar.**

### 3. Buktikan dulu pakai domain sendiri

Sebelum menyentuh alamat internal apa pun, buktikan server benar-benar fetch URL dari inputmu:

```
https://xxxx.oastify.com/
```

Pakai Burp Collaborator atau webhook.site. Ada hit masuk = SSRF terkonfirmasi, tanpa menyentuh sistem internal siapa pun. Ini bukti paling bersih buat triager.

### 4. Baca scope sebelum melangkah lebih jauh

Banyak program melarang pengujian ke localhost / cloud metadata. Kalau scope melarang, berhenti di bukti Collaborator — itu sudah cukup untuk report yang valid.

Bukti yang disiapkan:

- Request yang dikirim
- Respons dari server
- Log hit di Collaborator (waktu + alamat asal)

### 5. Kalau ada whitelist/filter, uji perbedaannya

Ubah **satu hal** setiap percobaan, catat responsnya (diblokir / lolos / error beda):

| Variasi | Yang diuji |
|---|---|
| `http://target@domain-whitelist/` | Embedded credentials diterima? |
| Fragment `#`, single & double encode | Decode dilakukan berapa kali? |
| Redirect dari domain whitelist | Tujuan redirect diperiksa? |
| Host alternatif (IP, subdomain) | Whitelist memeriksa string atau hasil resolve? |

Respons yang *berbeda* adalah petunjuk. Dari situ baru susun kombinasi, bukan asal tembak semua payload.

---

## Checklist Cepat

- [ ] Fitur fetch URL dari input user ketemu
- [ ] Parameter calon SSRF ditandai dari HTTP history
- [ ] SSRF dibuktikan pakai domain sendiri (Collaborator)
- [ ] Scope program dibaca sebelum menyentuh alamat internal
- [ ] Variasi bypass dicoba satu per satu, respons dicatat
- [ ] Bukti rapi: request + respons + log hit

---

## Pelajaran yang Dibawa Pulang

- Whitelist hostname tidak cukup kalau parsing URL-nya bisa ditipu.
- Bagian sebelum `@` adalah kredensial, bukan hostname.
- Fragment `#` membuat sisa URL diabaikan fetcher.
- Double encoding mengeksploitasi perbedaan jumlah decode antara filter dan backend.
- Defense yang benar: parse URL sekali dengan parser yang sama seperti fetcher, tolak embedded credentials, decode dan normalisasi penuh sebelum validasi, periksa juga tujuan redirect.
- Buat hunting: buktikan dengan domain sendiri dulu, hormati scope, dan kejar perbedaan parser — bukan hafalan payload.
