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
| Cover_C24_2026_Cover_3000.jpg | 17fa60e60597e0e242f05fe29ac9f2bb4b86f1c82307a47e79fe3ff409064b36 |
| Cover_C24_2026_Cover_3000.jpg.sig | 4326efa636d67358eacf0a91b245bb7739e6d75d3ed7d1d63b13e7ca54ebed7c |
| Cover_C24_2026_Cover_999.jpg | e7ad96cdc1c332344be57de4986ba8d90de168f4662851bf0f493f7f27790afe |
| Cover_C24_2026_Cover_999.jpg.sig | b48414c372e089aea40f7f190d7d3e4adb29df4344b2e2aef81e271ed523f29b |
| TKCVH_Diary2026_C24VN_P1.mp3 | dde12a0a36cac94a7787aa5c006a2c6357b8927f04996ddf5fe8a984ec0e5be5 |
| TKCVH_Diary2026_C24VN_P1.mp3.sig | e3b3ccfc3fbe1b3be22908af167e7af1c1e1b5ad821cf2c61ca9a74a9930be53 |
| TKCVH_Diary2026_C24VN_P1.txt | a14616fa564405b71e71aff712f50070bba499eca02866e74e3adda188b82413 |
| TKCVH_Diary2026_C24VN_P1.txt.sig | 7d890d0147289a8260cfaedb018cd8f6b6daad90d4b1298c900bb30f97e3da90 |
| TKCVH_Diary2026_C24VN_P2.mp3 | 15070b0bb36e03fdc4e4e7e778e4c6fa4b2bb17f4ec393c8c6cd47d92054d3d8 |
| TKCVH_Diary2026_C24VN_P2.mp3.sig | 0bbcb624359b12f36c98008622b7f061ee8640c3e56c0b37e328a360d02bfc0f |
| TKCVH_Diary2026_C24VN_P2.txt | 5cab46db60e2ba6c451cf04f8e3e5b5ca0bf39decec80a341ce9a4444e40e865 |
| TKCVH_Diary2026_C24VN_P2.txt.sig | 61fcfc0bb4655866e9fd25f8550595fdbb0b50d6d0ba1c5243d61e2dbd4eb440 |
| TKCVH_Diary2026_C24VN_P3.mp3 | 355b8e379718a17e674aba4c4d57fc69dd1cf159ff79693db22adf481c329504 |
| TKCVH_Diary2026_C24VN_P3.mp3.sig | 389d3cebee1eb791638db97c0251e53ee609dbfe199462ad5f2f2f0805b3482f |
| TKCVH_Diary2026_C24VN_P3.txt | f1186f9b068d3454ac53e64d7e2311b52ef194c16766de8837ee03775487e931 |
| TKCVH_Diary2026_C24VN_P3.txt.sig | 4ee7ca6fdde23145d291611bc9fd2ad4c68c000919cd4610de33aee8a7be81e9 |
| TKCVH_Diary2026_C24VN_P4.mp3 | a8e0f1139298c86de8833e932e266f85eb0d89d6f96ff9349bf7b1ae6141f1ac |
| TKCVH_Diary2026_C24VN_P4.mp3.sig | 9f5d64360c29c27b9fc33786f550cc7fc93357647fc6791b4fb0f9ce96a910d3 |
| TKCVH_Diary2026_C24VN_P4.txt | d906cf5c6512d019e4cebea09548cc3038d050d20853266e9bf1d96a833dbc91 |
| TKCVH_Diary2026_C24VN_P4.txt.sig | 2c271c12108f33d86a33b403bc279e9fde4670597fdb1df4af9dd9e8996577a5 |
| TKCVH_Diary2026_C24VN_P5.mp3 | 99a875892265494fac37b7a8c14273a112dc4f2ba1d9c62cfcd73395a9438f91 |
| TKCVH_Diary2026_C24VN_P5.mp3.sig | 3afea4c4db4255dd566bd8fe9aa1964da92c94bf56ac6473477209557c32f7c7 |
| TKCVH_Diary2026_C24VN_P5.txt | 23fec88b93bad9fefc03fb8b0d4bfb1ac316ddd418d25a073482a2827e17605d |
| TKCVH_Diary2026_C24VN_P5.txt.sig | a356bc42e1d31a25465e10a40f567a825206ca5746b3a84f89f68043b6ddf114 |
| TKCVH_Diary2026_C24VN_P6.mp3 | b387f2abff61b67df5a95340d57f0e93ba8a22c4a0a4f2258db2efc5605ed2f4 |
| TKCVH_Diary2026_C24VN_P6.mp3.sig | c3f4a9371c00e88ece4bd6ebae19ddd495a21738cf4f9603b127acd92c343696 |
| TKCVH_Diary2026_C24VN_P6.txt | b14c9530ffaa8d488509f7881d2145d63e129be9f2b4d782a44ac0b4d4e47089 |
| TKCVH_Diary2026_C24VN_P6.txt.sig | d5ecea0fe6095df68927a957c3b0ac38ee2cc1d8138d273fa46aecb980f25e87 |
| TKCVH_Diary2026_C24VN_P7.mp3 | 2d88455db5b2bf258efdd0a1f4e7778b3c537742dbb4e967b28c131f151fe337 |
| TKCVH_Diary2026_C24VN_P7.mp3.sig | 0ebd49fa4e859cb1bfa9c40c669251e7137816ba7f209fa7c08941c3db040e1a |
| TKCVH_Diary2026_C24VN_P7.txt | 17d8f08836b28c6bfae5d508b131b7119b849f9f4e63eb98d1b3c9b960db136f |
| TKCVH_Diary2026_C24VN_P7.txt.sig | e8e284202f2a9d10ad70561013ce47cfb4915ecdfc243a94ef9f409a5c3da9ed |
| TKCVH_Diary2026_C24VN_P8.mp3 | 45cdd950fbb99de6a8d9212e423755d78c60deab9599849d5c1be437f8724730 |
| TKCVH_Diary2026_C24VN_P8.mp3.sig | daf26543b06abf883993fa95c45ee403a080e7e91ff6d604377a8f1d1932bf10 |
| TKCVH_Diary2026_C24VN_P8.txt | e8e7e101227585844514f0255483ebf4cd1c7e6babb67f6a875eea84feb67f2f |
| TKCVH_Diary2026_C24VN_P8.txt.sig | b90108319d44d88f013861375a6390f7cb3d23dcb5426e0f92f07e356400457c |
| TKCVH_Diary2026_C24VN_Sample.mp3 | 4d730ff09fdc0e00ba1ecb4bdfce75c7afe237ec1cca66741bb2a9f8df5e0a83 |
| TKCVH_Diary2026_C24VN_Sample.mp3.sig | 1b026f116cb1a78aca59021c53c5e8a4e43cabeba835d5fd356b61ceb124a54a |
| Update_Audiobook_C24_Metadata.sh | 5d6cd6771267aa003a5731f0e043fd50712f32d2a25f4d571423536b1d0f4458 |
| Update_Audiobook_C24_Metadata.sh.sig | 5ba920dab15993adb861d4cae3358d758e20c623f612171355dc60560003e00a |
