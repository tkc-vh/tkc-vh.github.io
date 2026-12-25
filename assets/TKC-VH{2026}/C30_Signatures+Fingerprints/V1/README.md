# © 2026 Tran Khac Cuong & Dieu Tam (TKC&VH)
> *All rights reserved.*

---

## 🔐 Digital Copyright & Authenticity Record – Legal Archive

> <font face="Georgia, serif" size="4"><b>Notice:</b> This directory contains a sealed legal and technical archive used to authenticate the authorship and integrity of the <b>TKC-VH Diary Works</b>.</font>

- The archive is part of the **TKC-VH Legal Library** and is intended to serve as independent verification material for legal, technical, and archival purposes.
- The original EPUB and PDF files are **not included** in this repository. They are commercially distributed through authorized platforms.

---

## 📘 Metadata & Legal Information

| Item | Details |
| :--- | :--- |
| **Author** | Tran Khac Cuong *(Pen name: TKC-VH)* |
| **Signer** | Tran Khac Cuong *(Pen name: TKC-VH)* |
| **Effective Date** | December 25, 2026 |
| **Signing Date** | December 25, 2026 |


---

## 🔐 Cryptographic Methods Used

* **Hash Algorithm:** `SHA-256` *(Algo: RSA 4096)*
* **Digital Signature:** `OpenPGP (GPG)`
* **PGP Fingerprint:** `4099 DAAA 3202 7AAC E7BA C507 5165 E6B6 2628 1F7A`

*All signatures are **detached signatures (`.sig`)**, allowing independent verification without modifying the original files.*

---

## ✅ Verification Overview

Third parties may independently verify this archive by following these two steps:

### 📍 Step 1 — Check SHA-256 Checksum

**macOS / Linux (Terminal):**
```bash
shasum -a 256 "your_book_file.epub"
```

**Windows (PowerShell):**
```powershell
Get-FileHash "your_book_file.epub" -Algorithm SHA256
```
> *Compare the computed hash with the matching row in the table below. An exact match confirms the file matches the official release.*

---

### 📍 Step 2 — Verify GPG Signature (`.sig`)

1. **Import the public key** *(one time only)*:
   ```bash
   gpg --import "signatures/TKC-VH-public-key.asc"
   ```
2. **Verify the signature** *(example for EPUB)*:
   ```bash
   gpg --verify "your_book_file.epub.sig" "your_book_file.epub"
   ```

```text
✔️ SHA-256 match   +   ✔️ Valid GPG signature  ⇒  Author-verified original release.
```
*If both the checksum and digital signature are valid, the archive can be considered an authentic record issued by the author.*

---

## 🏛 Public Archive & Timestamp

This directory is publicly hosted on GitHub. The GitHub commit history serves as an **independent third-party timestamp**, providing additional evidentiary weight for authorship and integrity claims.

---

## ⚖️ Legal Notice

* Any modification to the original content, even a single character, will result in a different SHA-256 hash and invalidate the signatures.
* This archive does **not** grant redistribution rights for the original work. It exists solely for authentication, verification, and legal reference.

---

# 📦 File Fingerprints (SHA-256)

| File Name | Fingerprint (SHA-256) |
| :--- | :--- |
| Cover_C30-2026-epub | d0be5b0afdd868525c086ea52d4655d8bdbff7e838067a5c9d019959881bf653 |
| Cover_C30-2026-epub | 0c1fb82b5f487211b56207d3f11e5da9326f4b84ce36919af5bbda438d81ce0a |
| Cover_C30-2026-epub | c0a195bc9a66a2c1f5bdb46951879d2b8a044950b631139452cb83065d8fead2 |
| Cover_C30-2026-epub | 917a5803d6f580e9c3f7ca9c0fcdae10ba4550a990c9f9a3e3d809a72cd35dfc |
| TKCVH2026_C30_EN_V1.epub | 6c62900e10bbd9b3ba6ed9d62bbf3de1d090025ba628f2710aaa70741eb19797 |
| TKCVH2026_C30_EN_V1.epub.sig | fa6b1294c30abdf161819dfc34b91748d8055171b091c4acc99aed8d5e20e11c |
| TKCVH2026_C30_EN_V1_KDP.pdf | a61b2da16e050630717dd43296321879f4e43f6bdc5ba7152bae595bfeba72c7 |
| TKCVH2026_C30_EN_V1_KDP.pdf.sig | c8994065b4f2173533449a5ba924ec98a9f06c5ec372d13a0c08048d6d2f55f6 |
| TKCVH2026_C30_EN_V1.pdf | d7a0bb47f853b758e32b72d2e72f60b8f4c486c43e322fec8abaee61def8cc17 |
| TKCVH2026_C30_EN_V1.pdf.sig | e5d279acf8754ea0108a9b3013945b54d050eb74be1f8962a89057cec75bd2ae |
| TKCVH2026_C30_EN_V1.txt | af37cfd11822e16950f8658da52d1a4605c818d269b4c37cb9aeccd9eb792c39 |
| TKCVH2026_C30_EN_V1.txt.sig | 188bcaf1163ac40a85029c98525c1dda4dceb112b05f8ded295e33d55bd2acf8 |
| TKCVH2026_C30_VI_V1.epub | 6988b236165e72d618e3dc43215d55819014751ed02cb20af31b48fecde58b0d |
| TKCVH2026_C30_VI_V1.epub.sig | aa2726e8a051733944a753c16b0924e8b8f8541b14d5139b66ea814559ef8634 |
| TKCVH2026_C30_VI_V1.pdf | 0bdc73a7731daf271f7ca4955e97ad578febc2814caddba618328b4666db0e3c |
| TKCVH2026_C30_VI_V1.pdf.sig | 2bfc9e20ca7ba2d3ba3b843eb22ee1616ed68bcc91a1b4f00f38d8bf614c4673 |
