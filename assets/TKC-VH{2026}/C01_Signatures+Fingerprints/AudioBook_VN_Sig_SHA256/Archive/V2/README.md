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
| **Effective Date** | December 8, 2026 |
| **Signing Date** | December 8, 2026 |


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
| Cat_phan_Cuoi | b5786f4a982f0fcae283031a1309a649367f428ef4a034be574f7d83d0324381 |
| Cat_phan_Cuoi.sig | 7153a371746d341b35d3648b53620f68ff1584fcd43bace129dfb9ec522370cd |
| CoverC012026_2400.jpg | 6c2728d2af04d901e537f680c0030c8d84c2b999f1b8bcbe56be4799a6bda92a |
| CoverC012026_2400.jpg.sig | 025e901363e04469948ed1d2bff1acd2a47ee94838a57f7fafbbfacfc1c29ec2 |
| CoverC012026.jpg | 9dd7ea7fe728b3392740e07c9a6c790e701e5f18c6b9675c11fa78fe90f7e295 |
| CoverC012026.jpg.sig | e34c14267bb7a34f35eb219d31b3d78db983e7e532cd65bc6d639b665bea416d |
| Doi_AnhBia.txt | 5ff3bca4ec8fee074adaa91413a06044ecedccb82f7371ecf049ca07cdbfa58d |
| Doi_AnhBia.txt.sig | 6d49997d1a561c95c1c2441068fee3f2b4fd077aeb1fa8bf1dade247005bb553 |
| MetaData.txt | c867b69769716068da4a541ba823cfade6b93cab1d86161490a48202e7855297 |
| MetaData.txt.sig | 5022bcde3a9616ecc93f6c5b44e1a17490619fbcd7cbc1163532e5555122dde9 |
| Mota.txt | dc7a3c9786965e4a5579e970594f012202a75df5cbecf3ce335e4e7b1404abf8 |
| Mota.txt.sig | d4ff68af33d3ec9f2bdf7e40eaed3cb7aefcd45a6445c63d726f6d6f74007964 |
| TKCVHDiary2026_C01VN_000_Sample.mp3 | b2e5dab3eb7dccc5663e0dc6ee05e689d473a0817367f2a847d530f95916cd30 |
| TKCVHDiary2026_C01VN_000_Sample.mp3.sig | 6b0b3c2f086e4e253ec17fdde564bdc8a3d324ef392e569b1c21e85d0683b602 |
| TKCVHDiary2026_C01VN_P1.mp3 | fef6a66f31d1e94c2114d6b3b2d554bf7a6387193e500cd7bcb48b7971e0680b |
| TKCVHDiary2026_C01VN_P1.mp3.sig | ae28997af385c84734a6bc93f28601bb9b9283c0f32d5028900628740d2550a2 |
| TKCVHDiary2026_C01VN_P1.txt | 63e3ee4ee568e36c100fb080188cb8b55a4c895d794ac76dc3bbb355b5075610 |
| TKCVHDiary2026_C01VN_P1.txt.sig | c31c3935f9062be02dc22d06f99d0a187c8f052dca1f7508b69a5eba3caeacf0 |
| TKCVHDiary2026_C01VN_P2.mp3 | fbc764e5d08a9d563ec07f4736327707897dcb91d983e45a2e2afe4daede38c8 |
| TKCVHDiary2026_C01VN_P2.mp3.sig | 0029dd5e6dd871d1c898b94236e0169733f19f610dba6b652f418db888987271 |
| TKCVHDiary2026_C01VN_P2.txt | 5afe1d7f37cee1194b196d77848b9e7f32dd9bdab9eb9e9b647009b08493bd17 |
| TKCVHDiary2026_C01VN_P2.txt.sig | 15af8a7d2af85a7b33d76a7a53a0a9b0def1a28647b89ca7118135ba59124add |
| TKCVHDiary2026_C01VN_P3.mp3 | 20a0dd4b0ea502cb0448fc4916d75f6fac2519292364767915f7d37a0cbb599c |
| TKCVHDiary2026_C01VN_P3.mp3.sig | 20377b7ad9f539ecfc5c688c1496645ef69e1e5613e5dc6924fabc44751eb98c |
| TKCVHDiary2026_C01VN_P3.txt | 12c38cdce6818790fd134ddcc85915e248996ac6951a3a1654369c483bc53bc9 |
| TKCVHDiary2026_C01VN_P3.txt.sig | 9865525614337ea750098c477695b8235b0d83321be2d7f9d233a89136b3936d |
| TKCVHDiary2026_C01VN_P4.mp3 | 58c21b8ba857c7e30998b2d6ea7c9a61545ba0ad955adf314435fdd9102631bc |
| TKCVHDiary2026_C01VN_P4.mp3.sig | bf7a02177121b3cc2bc4e809114abbaccc4b737b709e3501c3f5800830f9cb7c |
| TKCVHDiary2026_C01VN_P4.txt | 14642be5aeb59c7f70268a2deebc24c2dc8461495df9d0fdbf1149e855466904 |
| TKCVHDiary2026_C01VN_P4.txt.sig | 86a620ed65320281f5da4252540fa1d6764c93b3dabe7e460d03d1ccf28352d6 |
| TKCVHDiary2026_C01VN_P5.mp3 | 384b39ed71186ce922e38ac9806ea5c2e57b6df38c1e5eb1fa00111a0699e973 |
| TKCVHDiary2026_C01VN_P5.mp3.sig | 353def5dba8a0e85c58ff973504b89261529a913a8af565b4e20a086e829da6d |
| TKCVHDiary2026_C01VN_P5.txt | 62088d08ea72385b36b9a570bcb080f7cf591780d517af8eac01ab7455f07283 |
| TKCVHDiary2026_C01VN_P5.txt.sig | c82be908ef02dc28a1c0fb8c60a5a6fec8db56a2fd186148fd8f4d878b0700ee |
| TKCVHDiary2026_C01VN_P6.mp3 | 53eab7266980665d8a54819d0fc772498c5bf368e315e91c50f8cf9ce83cf1aa |
| TKCVHDiary2026_C01VN_P6.mp3.sig | 6838b84c1d3d168134ade6a4e4032d7175dab1e27db65e9343b755656b6475a6 |
| TKCVHDiary2026_C01VN_P6.txt | 0bc7850457903ebbd46695d234d07272529a66dc5c04a4d18e684163082d71f1 |
| TKCVHDiary2026_C01VN_P6.txt.sig | cf95741eedeee9318b710c4bce3bbf869fa16eb4d35e67b2753627253e3bf716 |
| TKCVHDiary2026_C01VN_P7.mp3 | edeca595eb8c11cf736ac17cd0a3eb23b9d202dd9af42e2f3af78ba0381e7a24 |
| TKCVHDiary2026_C01VN_P7.mp3.sig | 2210f8ad0e4380fad0cd69a70404375e2cff69b7c8592774ffc98a2a00c93911 |
| TKCVHDiary2026_C01VN_P7.txt | c38d4adf0caa69408f7b03b6946dfdf158c4082d7452e7570228a92b492c487a |
| TKCVHDiary2026_C01VN_P7.txt.sig | 1ef584ad64fef7afe117179610fbbd9f1513f04b793242217ea36a5aefbf3c0c |
| TKCVHDiary2026_C01VN_P8.mp3 | 134dd7a75514da200b42558aa36cdb78d70f0da184e2cbe5c40ecbc3d81f9b5c |
| TKCVHDiary2026_C01VN_P8.mp3.sig | c72be559a35085c231e8daf0fab8bed238b2d6394949e59b8b132bb545046f22 |
| TKCVHDiary2026_C01VN_P8.txt | 990524b3acc6c686d7f953e0319190ec20e287d510e95329edf2632b35fcf186 |
| TKCVHDiary2026_C01VN_P8.txt.sig | 9bec4f30c20956586ac3643a11ccc4cdcb7ac02b07fb6c4bb9b3689a10d4d901 |
| TKCVHDiary2026_C01VN.py | b8f215b40f5fd09902aa76e208414420978e3478893ef98ad38b943024452ddd |
| TKCVHDiary2026_C01VN.py.sig | 889d5f1bddcc9e081f4ec21474f1b5c15467819d8977676ade32405e10157917 |
