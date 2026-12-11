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
| **Effective Date** | December 11, 2026 |
| **Signing Date** | December 11, 2026 |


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
| C04-2026-COVER300.jpg | 9f2577585143b3dd0c2875eca02f077f144bcbd145ce880e3bbfdde6fc774b19 |
| C04-2026-COVER300.jpg.sig | 7070b3fbb9c8ce60391f242e5179ede0fa70d593ec4fc4167b2f8a26c8361be0 |
| C04-2026-COVER.jpg | a5d22a7a1dd90bfded06b1a15b28be9d5d5570e21c7f32e637aeb59ace69487d |
| C04-2026-COVER.jpg.sig | d69083b7d8202312f1817ff17047dc75865ce14e3b284fa116a2c6b38e596315 |
| TKCVH_Diary2026_C04VN_000_Sample.mp3 | d489156db56440258ea4479b72271ec4a789fd81594ee06290ea2ba0018acadb |
| TKCVH_Diary2026_C04VN_000_Sample.mp3.sig | ddefddef7c8bad0aac545450d8ad58236f4059f0b32ab08ee7a4c6ff6ebc9a91 |
| TKCVH_Diary2026_C04VN_A00_Opening.mp3 | e0bcb2366bcd9b088f9a5b83ff76c8c989ed21b5af5f8665cfa1c47c9de9aa57 |
| TKCVH_Diary2026_C04VN_A00_Opening.mp3.sig | 5101cc4ae8090b5dc7083b9ee7ce894c42bc552542945f0550f039ad71418433 |
| TKCVH_Diary2026_C04VN_A00_Opening.txt | bf4eea81ae7f178e5e4936697ec2a6e01f00e2cafc84e8634c46ba1249d35e96 |
| TKCVH_Diary2026_C04VN_A00_Opening.txt.sig | 35b00b78d62192fb26e9697d2a9c5e1036a682d74aa124f275680a096cee8045 |
| TKCVH_Diary2026_C04VN_P1.mp3 | 093c301708b05dfbb302722b305e5dcda00c1f641dc68b04b170ff8050e0b5fa |
| TKCVH_Diary2026_C04VN_P1.mp3.sig | a899d52ef786ad177d39919cf12ad7eff72853e8cebc2ded0b7ca4e19f841ea5 |
| TKCVH_Diary2026_C04VN_P1.txt | 00b4cc9b35507c1912f5e5ece6ccc9ee120fa8e2a3d027309b5a1c741d1125cf |
| TKCVH_Diary2026_C04VN_P1.txt.sig | a83aa66c1098a2b1fe57454d17f01ba4e439e3ce8e7f54dc6db59f200c3b6117 |
| TKCVH_Diary2026_C04VN_P2.mp3 | 947c5fe6f621d7c5d476df96ed0d6b6b0e7155aae61861cb47c49ed35f435280 |
| TKCVH_Diary2026_C04VN_P2.mp3.sig | fb9454fe6f6d56b44853215d67399e21445844e73ceafe8cb57b5a6255d15965 |
| TKCVH_Diary2026_C04VN_P2.txt | 9f17d7c71212227aa4d1f92253d4e12382481fd59a867186613c22364b0484b9 |
| TKCVH_Diary2026_C04VN_P2.txt.sig | 298b3b0d788f5903a69bb8d690abf859c64d2b1341f89c7a0e59ff8764e4f707 |
| TKCVH_Diary2026_C04VN_P3.mp3 | 23e3bcbc7fe3d6624b10b77d31fda70b81a4afc23ab66285fa1e6b1e68b52f34 |
| TKCVH_Diary2026_C04VN_P3.mp3.sig | 446a1dab93f63ceafbb8cd58fb71d51ce8bd17c1dfe675c035cd892625934025 |
| TKCVH_Diary2026_C04VN_P3.txt | f75c48b2a424a2ed04eff77c4a9b4492dc108969f88d4080d0060c4b0bf252b1 |
| TKCVH_Diary2026_C04VN_P3.txt.sig | ae6759dc26d0ac1205efae58695af27d206bff87dea48c082646274d434e2c75 |
| TKCVH_Diary2026_C04VN_P4.mp3 | c7b47e18c605f33bb9eb8e4031621eefea11b138a55ce53b6c6fb3bcc2a3df1b |
| TKCVH_Diary2026_C04VN_P4.mp3.sig | 36e665d259fa79a72af84ddf39d6cf12a9bb6dfcf467a180ff8e2e31f74f42eb |
| TKCVH_Diary2026_C04VN_P4.txt | 09fa340ab8da0160aa26db0a6fc9d87ad193c41c12e4c45b535c42cbdabc20c0 |
| TKCVH_Diary2026_C04VN_P4.txt.sig | df3fc087f7f7d1c6d0c739bda98cd646690283ff2e276c6cb3994a6f0452f7d5 |
| TKCVH_Diary2026_C04VN_P5.mp3 | 0c118ac092c89497e374f88c98bb03614d9c1efd188a3967466e4df97ce59d88 |
| TKCVH_Diary2026_C04VN_P5.mp3.sig | a5f6d6d842ce2adb1f817a985ee2eda56a52dae19790007bc05fe6b5300e8438 |
| TKCVH_Diary2026_C04VN_P5.txt | 8dce8fcdc1a5a24955098def2c0e09ba5190b8ef1482f9619f982c32b4b8cd49 |
| TKCVH_Diary2026_C04VN_P5.txt.sig | 14c980b7bdb4e71b38688b137b32827448ee39c76e3e93ec741f5cf813d18069 |
| TKCVH_Diary2026_C04VN_Z08_Closing.mp3 | d4002469bf2a311a1883b5fa102d1cac4a4da88b6ec55ae81dc9917dcf6f7b57 |
| TKCVH_Diary2026_C04VN_Z08_Closing.mp3.sig | ec040576273ae22ce782abae00bd67770cc038447b9c84170f92f447212c8e2a |
| TKCVH_Diary2026_C04VN_Z08_Closing.txt | 04ae955163c9d57a45b43a7aefb70db14213729971e4d24b0548152f93d64aad |
| TKCVH_Diary2026_C04VN_Z08_Closing.txt.sig | 16d5a7ad119837f3990bcefb3bf6f8c48f4f2d38bd878c780a6d1ee631ce98c9 |
