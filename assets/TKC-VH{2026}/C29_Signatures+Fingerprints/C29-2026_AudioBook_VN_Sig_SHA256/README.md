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
| **Effective Date** | December 7, 2026 |
| **Signing Date** | December 7, 2026 |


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
| TKCVHDiary2026_111_PhapLy_VN.mp3 | 6b4aa7780d4fc0250b94375763c7de3523a45301b1274087d03e35c5f6c9ddbc |
| TKCVHDiary2026_111_PhapLy_VN.mp3.sig | dce3dc27be0308a4ac2bd6ce93b3de110b072219723cb1123b0d1a69d0015929 |
| TKCVHDiary2026_C29VN_Part1_of_7.mp3 | 32f2e58910b9a1dcd8b210e61f772ed050f040c83e36af4dddb11cd57262a373 |
| TKCVHDiary2026_C29VN_Part1_of_7.mp3.sig | 6607204b740567794a29a33e3947b14b2285f44d21e38938d48f8fc6007187a0 |
| TKCVHDiary2026_C29VN_Part2_of_7.mp3 | 2e3a9b51e8eb8c6c3ece5d41368ea6e5cb6634e2b952bade16025c43c48b79af |
| TKCVHDiary2026_C29VN_Part2_of_7.mp3.sig | 9f4c1fd09a39d5971814172481e6bcee33ca3e2bbaa3aebc3eb6e47cb6bf5959 |
| TKCVHDiary2026_C29VN_Part3_of_7.mp3 | e349ae7e30ba68d39e98cd4ad14303ebf59443be2e479eaaceff82c39eb6e071 |
| TKCVHDiary2026_C29VN_Part3_of_7.mp3.sig | b2d00e7212817c893a005b633cbb50f39fde16d3d8c30768e46abf6531edbe89 |
| TKCVHDiary2026_C29VN_Part4_of_7.mp3 | b65ed36153c61f6f2d501c8e8f7f2dc9e09ec5eeffa8acefd8674c2167c9645d |
| TKCVHDiary2026_C29VN_Part4_of_7.mp3.sig | fd39690f688d65c2fa3dd7d82e1abdf31646de5f1b78eb808d1954300c47baaf |
| TKCVHDiary2026_C29VN_Part5_of_7.mp3 | 95ad47441121c75d9853577f7f3239edcddacb6e514f2c75bbd9d06d59b38678 |
| TKCVHDiary2026_C29VN_Part5_of_7.mp3.sig | af35cdd87624fc51703526ec88f0138dd00fbc4c483a9e79799707a85babb1f6 |
| TKCVHDiary2026_C29VN_Part6_of_7.mp3 | 81f4426e1999892d4dbeae9fb5a54e616f2d0a51a7c3f872f667a131dcf97adf |
| TKCVHDiary2026_C29VN_Part6_of_7.mp3.sig | c32e8cebbc8f09d1af75f16fcd00c762d40ebe4b870cc590f68c5910153197f7 |
| TKCVHDiary2026_C29VN_Part7_of_7.mp3 | a52b911dde8905dbcc1ef282e8e5f0f3a2e803e251e95df4e8933a915f808d35 |
| TKCVHDiary2026_C29VN_Part7_of_7.mp3.sig | dfaa9f4fc97fedd5808251b7da3b710c579b9aefab5c6df323fbcc96f2ae969f |
| TKCVHDiary2026_C29VN.txt | a74b83d211e68c4846367f9d97513c44de6378214ef8057bae8ad0919970af01 |
| TKCVHDiary2026_C29VN.txt.sig | 6bc2dd7ee116da0e219a93fc04a848306855c8ace666cffa608a79f39ce15f84 |
