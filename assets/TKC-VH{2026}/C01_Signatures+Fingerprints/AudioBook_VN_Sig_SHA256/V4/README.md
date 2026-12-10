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
| **Effective Date** | December 10, 2026 |
| **Signing Date** | December 10, 2026 |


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
| 00_TKCVHDiary2026_C01VN_Opening_Credits.txt | 96bfaf94185a5d4898264a43c3561d334e19a956d0628d5aacb3f15dd8b69e52 |
| 00_TKCVHDiary2026_C01VN_Opening_Credits.txt.sig | 4db7ba79de7c94ebffa5bfbff3b019a0abe45f4ab3f4679be42bfb7fcb1c7eb7 |
| 00_TKCVHDiary2026_C01VN_Opening.mp3 | 5a93860fd7b78eb3afc0a618337bd826ab870135efb47cd3543e131cd3bb3251 |
| 00_TKCVHDiary2026_C01VN_Opening.mp3.sig | 0747a3cbb63d63097693a97df8d9389f16014c786d5a60055155ee88f449845c |
| 01_TKCVH_Diary2026_C01VN_P1.mp3 | 2c1d954d1625c7de8526ae5f54eca2815cbd9c229f1c5cd63178f6edee1606e5 |
| 01_TKCVH_Diary2026_C01VN_P1.mp3.sig | 3afdfe592e25878e5aa4c6ab905a19d7eb15b94affa629bed672e069c8db369a |
| 02_TKCVH_Diary2026_C01VN_P2.mp3 | ed3aafe452f00f68c9e20d81f9f68c4a9636c5c605c768bcb9fda651ff4e8a01 |
| 02_TKCVH_Diary2026_C01VN_P2.mp3.sig | 3e4053f023fd904e13d98ae7ed1e2d7daec29f1ddfa68005b1e63934d115c9c0 |
| 03_TKCVH_Diary2026_C01VN_P3.mp3 | 9e416be5ef0e8d9d3191ce19333c4c2929b20d72e044df7dd3cc0db19c31d742 |
| 03_TKCVH_Diary2026_C01VN_P3.mp3.sig | a057754dbdc430e55980421d71e673d5ccdc29636442f301bf9f81b9005a962a |
| 04_TKCVHDiary2026_C01VN_P4.mp3 | d19885332310347c9f96e30b8191d39f05c91352cc83014a67d2466b9c6d923b |
| 04_TKCVHDiary2026_C01VN_P4.mp3.sig | 6373254214116a42cba7f3589cd9914eef6ae0d5111fb62bddb44a5fd8f37bac |
| 05_TKCVHDiary2026_C01VN_P5.mp3 | 29af032e8a54807245a74d3895161c34451523a2babbea6599c630f02a651a96 |
| 05_TKCVHDiary2026_C01VN_P5.mp3.sig | aa74782ce441919ee57c2183adbf7973f6decb417b7cbe4f0d7574629ed90893 |
| 06_TKCVHDiary2026_C01VN_P6.mp3 | c48af6b036e50587ea02707bd79e3131739c271bde035b3a724fdedbe2262cc4 |
| 06_TKCVHDiary2026_C01VN_P6.mp3.sig | 3dfa343ceba803b1c4035fc99a3a58fa868214caee4917906e7cc4689294d040 |
| 07_TKCVHDiary2026_C01VN_P7.mp3 | ee04264bcf7138bf33db082b9460332f0f0980f6f918e602bdea40016d062303 |
| 07_TKCVHDiary2026_C01VN_P7.mp3.sig | 065591564be5ecf2da6243f6854fb03b71f03d2ce359db5bf1f4a2f0638eae62 |
| 08_TKCVHDiary2026_C01VN_P8.mp3 | 0659c2295155bcebee6ad3b9b9f7d0266c6db9541058ea8e3b25daac6487e61a |
| 08_TKCVHDiary2026_C01VN_P8.mp3.sig | 0c1fe4bd8f5c1d69904107622f50aca729607ca7c2e6fc63137627b18133869d |
| 09_TKCVHDiary2026_C01VN_Closing_Credits.txt | e2bfa346350c53ff8b72990a12a545ffc940fd28c33de0db2e5c094041e185b5 |
| 09_TKCVHDiary2026_C01VN_Closing_Credits.txt.sig | 3ebe291b2139b1f6ac5c73b623c7e9ff8dbf079e73328c814229d6485dacd1c9 |
| 09_TKCVHDiary2026_C01VN_Closing.mp3 | 0d753fedc28733e86afcb78fbded44fa146266f4c29f6064d35ab7795f099063 |
| 09_TKCVHDiary2026_C01VN_Closing.mp3.sig | 97552f858e1a9f30a68f0e509801dedad7ec5b28599b4450cfa104d9e892b721 |
| CoverC012026_2400.jpg | 6c2728d2af04d901e537f680c0030c8d84c2b999f1b8bcbe56be4799a6bda92a |
| CoverC012026_2400.jpg.sig | 841538f8df297549587b199e4ab3a63cfbacf9cba3d47be06c1224525152f3a0 |
| CoverC012026.jpg | 9dd7ea7fe728b3392740e07c9a6c790e701e5f18c6b9675c11fa78fe90f7e295 |
| CoverC012026.jpg.sig | 9c46a8fe671c073ae1af66dfae45d39722ce4b7a0e8ca209dfecb47d85216241 |
| TKCVH_Audiobook_PhapLy_Supplement.pdf | f4f29bc1231f16f626d8e643cb0b6a388600c8a94f3ecb728f7fa86c65b07226 |
| TKCVH_Audiobook_PhapLy_Supplement.pdf.sig | 578af5a7946a5a7ce4510aeb6bf8a574ea02b1722dfd1c15f99a8370500e6d87 |
| TKCVHDiary2026_C01VN_P1.txt | 63e3ee4ee568e36c100fb080188cb8b55a4c895d794ac76dc3bbb355b5075610 |
| TKCVHDiary2026_C01VN_P1.txt.sig | c5549fd3bd7c5b9cf112488fd2119758b4b0f58a91dca93153c38e1d9f811fda |
| TKCVHDiary2026_C01VN_P2.txt | 5afe1d7f37cee1194b196d77848b9e7f32dd9bdab9eb9e9b647009b08493bd17 |
| TKCVHDiary2026_C01VN_P2.txt.sig | 2a8edbee28831940d1fbe5e8aab227d12e8d862df6bcc3cbe13dcbf3b92668ef |
| TKCVHDiary2026_C01VN_P3.txt | 12c38cdce6818790fd134ddcc85915e248996ac6951a3a1654369c483bc53bc9 |
| TKCVHDiary2026_C01VN_P3.txt.sig | 770450adee1f422763a27510910e353c478e24269430c6dec9c9908c1945a730 |
| TKCVHDiary2026_C01VN_P4.txt | 14642be5aeb59c7f70268a2deebc24c2dc8461495df9d0fdbf1149e855466904 |
| TKCVHDiary2026_C01VN_P4.txt.sig | 30361cca31a7da05eaeab85226e622f76469a82095c2a360bfdad02d02302985 |
| TKCVHDiary2026_C01VN_P5.txt | 62088d08ea72385b36b9a570bcb080f7cf591780d517af8eac01ab7455f07283 |
| TKCVHDiary2026_C01VN_P5.txt.sig | 595f9206bef2c2fb89f7225d6c9cad4b2d905507dd166ff62e9a18db14be2362 |
| TKCVHDiary2026_C01VN_P6.txt | 0bc7850457903ebbd46695d234d07272529a66dc5c04a4d18e684163082d71f1 |
| TKCVHDiary2026_C01VN_P6.txt.sig | 7bdb2dd1e1bfe11f02ce684556b68fa54112ee78d652f241abf366e59d44b89c |
| TKCVHDiary2026_C01VN_P7.txt | c38d4adf0caa69408f7b03b6946dfdf158c4082d7452e7570228a92b492c487a |
| TKCVHDiary2026_C01VN_P7.txt.sig | 7f761c7cb6715a174b8a831dda5835a6498a039acc6821f0912ff0e98abb8c4d |
| TKCVHDiary2026_C01VN_P8.txt | 990524b3acc6c686d7f953e0319190ec20e287d510e95329edf2632b35fcf186 |
| TKCVHDiary2026_C01VN_P8.txt.sig | 8ae46230de5cc50d466f820d716500b6d766eabf7c5de4408ad6d8c89be01491 |
| TKCVHDiary2026_C01VN_Sample_0436.mp3 | faeb7f9b6ed25892a680961f0937f09197d8e9b861b6c412a565999cb8beaeb4 |
| TKCVHDiary2026_C01VN_Sample_0436.mp3.sig | 64bf058515a4e6615724c66be3b93b3762b53f92b534f8757f3ba889ba05b1f4 |
