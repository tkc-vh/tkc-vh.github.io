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
| **Effective Date** | December 12, 2026 |
| **Signing Date** | December 12, 2026 |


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
| Nhat_ky_TKCVH_C05-2026_3000.jpg | 9031b02292995faced60c2437aae1790aade1cc5e0de3b86c433113cfe22c150 |
| Nhat_ky_TKCVH_C05-2026_3000.jpg.sig | 6cc6ee1967de776fbb18e5d2052252210bb57b0072ac58f753d0c05f98c1e9a7 |
| Nhat_ky_TKCVH_C05-2026_960.jpg | 3ad8cbaf3ad6e0653bb1d244a513c81d7663b6a9ce4bef40482d3af5b2fe9921 |
| Nhat_ky_TKCVH_C05-2026_960.jpg.sig | f4a3b606cdaa0c48ab32502f13955eea4f3c248339bb33168308bad289208b96 |
| TKCVH_Diary2026_C05VN_000_Sample.mp3 | d19ef269d1259ab8eb92df90a2a15a98b6b672a42156ce1f4ca6e76c6b46689f |
| TKCVH_Diary2026_C05VN_000_Sample.mp3.sig | 00d5650bdefa134e936f2bbb700ee51855735c42b3eb9592e028e6873e732440 |
| TKCVH_Diary2026_C05VN_A00_Opening.mp3 | cdfaab835a0229eacf0def9653e3a79e7816a6d89df8bf4416145b2523fa600e |
| TKCVH_Diary2026_C05VN_A00_Opening.mp3.sig | 05a13a49d6e26d2f08cf08b90122a232db24c82982bf23723d1f51c1f01d74cd |
| TKCVH_Diary2026_C05VN_A00_Opening.txt | a39e56b6e0987c6cf68a7c01e7c5b1f4e0a8cedabb8f901fa2cb64b95c5de7f6 |
| TKCVH_Diary2026_C05VN_A00_Opening.txt.sig | fb527584c53cf96d77ec5f80b8eaf12b54660b5e7e5aaaae0f763bcf2db21d8c |
| TKCVH_Diary2026_C05VN_P1.mp3 | a09dd8ae8e2b0afe6a87e17ad199572ec3a184192f55925124bba306e0f78cc0 |
| TKCVH_Diary2026_C05VN_P1.mp3.sig | 67e1966c4337d911bfe0b4bf6c9158b0fbd3f35d4389b0c5324bd7650aa69c05 |
| TKCVH_Diary2026_C05VN_P1.txt | e9ba20f04ffa2dbd6af385d9c6fdbf1793a75e8ad8c04a43686e5ea17752b505 |
| TKCVH_Diary2026_C05VN_P1.txt.sig | 35ae455c2dc3342d77a6aaf00569ef359f43c440ef323c2c4e3a9ee764bec7c8 |
| TKCVH_Diary2026_C05VN_P2.mp3 | 9a14e1921558873058110144f5ea5e6feea432817066b49b25464a2eba678033 |
| TKCVH_Diary2026_C05VN_P2.mp3.sig | c625d6a0416c5788b9c43e67e638894c4df70c9df4657ad619e4cb27cd36c8e1 |
| TKCVH_Diary2026_C05VN_P2.txt | 9d42057815838e22588c1a48919ac832fe5304e5f93101f06fecca5d70e5d71b |
| TKCVH_Diary2026_C05VN_P2.txt.sig | 90ecd0d6bef04dc493a7285eae2b958259bddb02df1aed77f282e5fd24ab8afc |
| TKCVH_Diary2026_C05VN_P3.mp3 | 95a9bc8a7c4505c51404b792252bc1e71f35837c4a02cf742bb9323f4ef9513a |
| TKCVH_Diary2026_C05VN_P3.mp3.sig | 9dde2548d9819a5a2155234b5420d28729666588a4b51708cea2ea51d7d52a69 |
| TKCVH_Diary2026_C05VN_P3.txt | 3406bf38ef1fdced8a43143545de4808a623d5d336d1fdbb275a3a9ec9b28118 |
| TKCVH_Diary2026_C05VN_P3.txt.sig | 0b33611f6eb102a304f47ffb3d8780f1249c05f7e33808290d721f8d7dbab00a |
| TKCVH_Diary2026_C05VN_P4.mp3 | 19aecb26cf7527f8693c1239934219ab7b2c8b3a65e884785d0738f1c490c77a |
| TKCVH_Diary2026_C05VN_P4.mp3.sig | b5ed83dc0124b5306683ed69ae8336c11ee99324cb75344cb1ec3fb00d784b41 |
| TKCVH_Diary2026_C05VN_P4.txt | 03452c51266ac84c6b261b89dbf0f7b18e2c0f908064c3c03ca5102aaf9b772b |
| TKCVH_Diary2026_C05VN_P4.txt.sig | 21393ff46c6fe716798562f0f21d43dfd8b432a11996f504ae3ca287c7c1ff12 |
| TKCVH_Diary2026_C05VN_P5.mp3 | ce7cc495be30a4f8d4b8250e1f1bc2b2392fef5548c96a69b126606ca33afaff |
| TKCVH_Diary2026_C05VN_P5.mp3.sig | 27b776bb3d242231be9275ad577f286fbbf8f3a68181a5e6a1f196c3d843d81b |
| TKCVH_Diary2026_C05VN_P5.txt | 4ae7f5595e83fe0c3d13688a82cdcba6c934325705d8dc4f77fc5850fbd708e2 |
| TKCVH_Diary2026_C05VN_P5.txt.sig | 35135f6261c4284997a644584e59a33dae2251301edaeb7a92fde35b612e27d4 |
| TKCVH_Diary2026_C05VN_Z08_Closing.mp3 | 48e54b9afdb3096dcec2f8bfd2a27d0d027a6132948b6e7f299faadf93434841 |
| TKCVH_Diary2026_C05VN_Z08_Closing.mp3.sig | aa25b27585a45f8230c3cd9906ef7556adc2da8b528875131e88d4d5dec62d0e |
| TKCVH_Diary2026_C05VN_Z08_Closing.txt | f6a77c7328c2284875bba2843aa48c743cdc8b6aa2dc75e65bdf344b38af5fd5 |
| TKCVH_Diary2026_C05VN_Z08_Closing.txt.sig | 8bf0d71af6c687da65443fc4ef0f50910cf9041b00887adfa915a6c6b9c52dd9 |
