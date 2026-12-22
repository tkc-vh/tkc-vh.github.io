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
| **Effective Date** | December 24, 2026 |
| **Signing Date** | December 24, 2026 |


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
| Nhat_Ky_TKC_VH_C16_2026_3000.png | c254aef638be7306f20644c6edc4a0fecfd58bffd55fa1f024934de4be7569a2 |
| Nhat_Ky_TKC_VH_C16_2026_3000.png.sig | ca4b6e21ae4e37ef6c3608eb2aa2d794ef5a46af3c1fa82138bb9af645c4770c |
| Nhat_Ky_TKC_VH_C16_2026_999.jpg | 8b501fef0130ac579bbebb478b48af8b3d0551c5cc7873898f103bd4780012ab |
| Nhat_Ky_TKC_VH_C16_2026_999.jpg.sig | fe9e5dcd7441a91b3247c2b473eb9c1be991f00782b0ad582d7a6a828df83d0e |
| TKCVH_Diary2026_C16VN_P1.mp3 | 115f081eea1bf40d6b35bbf7704c8ccdc965e70959cb6572f07123230d0b6c89 |
| TKCVH_Diary2026_C16VN_P1.mp3.sig | e0360b8260e75621c89f25d0eaa6f2001a53a1967bf819506e9246f32080e90f |
| TKCVH_Diary2026_C16VN_P1.txt | f48491377a0fc4cdff9885a21a9d12367ae7cce84a4157919e68500e6c7f2d1a |
| TKCVH_Diary2026_C16VN_P1.txt.sig | 9a104c43b3c9da8bbd574ccee09f6ef1688d382d7cd22d61ee2737af2161cd44 |
| TKCVH_Diary2026_C16VN_P2.mp3 | 56c1c6b04140f330734d34304aacc7b69fb19356de41979bfe3ab14245c7e13f |
| TKCVH_Diary2026_C16VN_P2.mp3.sig | b3b8b6ebfde14b13a377d7934b6491a5c979fdc2ac2f0e8f15b4bada55f6b453 |
| TKCVH_Diary2026_C16VN_P2.txt | a92598bdefa2a1ac671a36ce375fb8df2dc40187426b336c907afe8e16f2ef3e |
| TKCVH_Diary2026_C16VN_P2.txt.sig | f2854d3533fcc3e8cd618688d577c55cf71fb9e7a522f30a20d0f04195ef3ac1 |
| TKCVH_Diary2026_C16VN_P3.mp3 | 556f705b06dbed5d296bf1169921e78fb80a4ebbb8eda171b009e796d6088ba1 |
| TKCVH_Diary2026_C16VN_P3.mp3.sig | 4393a81ab15f4883daecfd419cc19c062f2454507fa9c3a3b32c1e6e2636d8b1 |
| TKCVH_Diary2026_C16VN_P3.txt | da19995411cde1c871367ba888698379b03924f4b747458028b114200f8718a3 |
| TKCVH_Diary2026_C16VN_P3.txt.sig | fb650a844cece17e70115c8395cb64ea1e08a69926b5b6058b495955ca374e73 |
| TKCVH_Diary2026_C16VN_P4.mp3 | 5a0e54a422d177314ac0f987cc6fff2f09b1ffa3a92c118543bc7d1b2a52bcbf |
| TKCVH_Diary2026_C16VN_P4.mp3.sig | 957172ee7a6ac2da327f0acdc112074b4055ef4ab6f1032032a3e3c6f7cdf49a |
| TKCVH_Diary2026_C16VN_P4.txt | 89cfde4916309b522ba234800e3f9a449dbacf17dd703e2d0fad88fa64d47115 |
| TKCVH_Diary2026_C16VN_P4.txt.sig | c378bb485deebac61f583eea6e619463864f4ec1b06ab82a05fe7595c604d72f |
| TKCVH_Diary2026_C16VN_P5.mp3 | 706d5c7462824da899c6248bacb6c890778c99a178393a66ffdc900ad282e067 |
| TKCVH_Diary2026_C16VN_P5.mp3.sig | cc585cce5383a4852747add1c8440df6b054bffad166188403ea11f3a0c58f03 |
| TKCVH_Diary2026_C16VN_P5.txt | cd50dc49ef2167ef845069c08646d6339e25826c4a9300a8628bb66eb4199baf |
| TKCVH_Diary2026_C16VN_P5.txt.sig | 3ac14957dfde5fda49d40b68304f27a567f831846d865025e0f1c1a7b37c7098 |
| TKCVH_Diary2026_C16VN_P6.mp3 | 81040f73462c88b0d2fe8a8b2df9ebdf2dad3b948980dfc43bc1eec055269b7c |
| TKCVH_Diary2026_C16VN_P6.mp3.sig | 0884511671b3bcf1c72b4c01ddda343c4264fd27a545f558f9e70909b2c41edb |
| TKCVH_Diary2026_C16VN_P6.txt | 544401ba6c7848a4be7292f302f26657aa412c3e6666b557893b8c6d41c27153 |
| TKCVH_Diary2026_C16VN_P6.txt.sig | e7ea74c4c5bd94395746c018add6c2157953f9987cf70c0fd84d387fe89ab9d0 |
| TKCVH_Diary2026_C16VN_P7.mp3 | 8319a44798216e9a8d98c9564d4ec36c63b1ca23925f43272b26b302db8b228b |
| TKCVH_Diary2026_C16VN_P7.mp3.sig | 22e9a83cc2d8f94c0ff6c17a29e656e6cba2694de38d5ecc5f46b92ac86135bf |
| TKCVH_Diary2026_C16VN_P7.txt | 8fb1afcea1c825e65dbec64ef2f2eacaba1b96e55647cc492b9fa1e0f00dc12d |
| TKCVH_Diary2026_C16VN_P7.txt.sig | c873a53c33b99c49dc21af4a1961579531162bbeec31c7e4ef4950ea720fa614 |
| TKCVH_Diary2026_C16VN_P8.mp3 | 08b2079cfbe6624aff52ee90658cd639b06b49dca77e45535f4dc88cc700449a |
| TKCVH_Diary2026_C16VN_P8.mp3.sig | 96cd1cf2c4696b80b9e7bfb2b2de1f831c9818e332375344cea081e47c4e1a0e |
| TKCVH_Diary2026_C16VN_P8.txt | 9c2f5299889e25aacd97a28a0fd05c45a1341f07612be237497968c2211e4b4b |
| TKCVH_Diary2026_C16VN_P8.txt.sig | 72be8ba9e32c35dbab5adb5add5eab662571be9ab70d7d034a9f44fc8eccae09 |
| TKCVH_Diary2026_C16VN_Sample.mp3 | da9d3e09fd934c7743fda577a2053bf70314837673cda62ab9f26513f6e83b60 |
| TKCVH_Diary2026_C16VN_Sample.mp3.sig | 156efd5625ea64c04ea814d8d636865799add11412dbefa60ab55a38242f2403 |
| Update_Audiobook_C16_Metadata.sh | 01c3c1eccd3a5d1d7e05a976a0006889922a042bb0573d959802df1744b589c7 |
| Update_Audiobook_C16_Metadata.sh.sig | 5ddc918dd7f1fbcaa6b8cbcd685a0a46b3d3289409a7f2525ae1853bee207485 |
