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
| **Effective Date** | December 16, 2026 |
| **Signing Date** | December 16, 2026 |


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
| Cover_TKC-VH_C12_999.jpg | cb1f70f5ab21a8e5152ac214ee45ce2453a76012aeaf3bd694fc5fbb89db7b12 |
| Cover_TKC-VH_C12_999.jpg.sig | 79f6157f5854be3be780b952fc275ac89073c8c603b4d8158c14019fbfd352ec |
| TKCVH_Diary2026_C12VN_000_Sample.mp3 | a45d88d2f213dcf91a411d17466ce71ca184371360ba36156f7eb60f7958acca |
| TKCVH_Diary2026_C12VN_000_Sample.mp3.sig | 84891c717a8bbbeff8a073386f97ae890f4da60ad84a929334be59e3aba2ab1d |
| TKCVH_Diary2026_C12VN_P1.mp3 | cd7b615605f58f023ffe58e840e9545a7aad3fa76697358948fa21920214a70b |
| TKCVH_Diary2026_C12VN_P1.mp3.sig | d306cc9e67cf109ea73aa5858e059c8376de5049e406dd05e0f5369807d992de |
| TKCVH_Diary2026_C12VN_P1.txt | 9f7fa9466f44a195bd69e345bc50caae32778646b494c8949020dac4a6c62f21 |
| TKCVH_Diary2026_C12VN_P1.txt.sig | 01abf0a86aa25b78e4e5085a078e1f5b4068464ef402e3cc13745886771740fe |
| TKCVH_Diary2026_C12VN_P2.mp3 | ff4d1ec0290c4215d04d5e1b58f1013adb7f6cf2adeb5f5c34c5c82a410b70c8 |
| TKCVH_Diary2026_C12VN_P2.mp3.sig | 7948bee444127cc052573622477923b3e1f487ec7e3c787719f827d7b5a32a92 |
| TKCVH_Diary2026_C12VN_P2.txt | 26ac85b23749b9ba4743efd06ea18ac8c4274f2698516fd2fccb4edb00eae19e |
| TKCVH_Diary2026_C12VN_P2.txt.sig | 62cb59a292a2ac857b6aec4113ed0b0e3f9c86358b1b1bc9afb9a062ad1c6470 |
| TKCVH_Diary2026_C12VN_P3.mp3 | e33aa5a46c5178f5ac315ada6b009ecaffd117fc13b9821fea3756ac04772a95 |
| TKCVH_Diary2026_C12VN_P3.mp3.sig | 824394abeebf590073c8248effa329de11d4b4ccd74d324bc2b4849bf82882a3 |
| TKCVH_Diary2026_C12VN_P3.txt | 75af6ff2db610e149a6505d076a82a0791e55cb2d531d9c8eb8c678671e18a1b |
| TKCVH_Diary2026_C12VN_P3.txt.sig | 5eceb6104453f2f16485016082b5d17de4b6c6fab70abfc44f3f372685848360 |
| TKCVH_Diary2026_C12VN_P4.mp3 | 092b56840a99c392b0ae80b309691ab1a90073382039425662e506825a7e8e43 |
| TKCVH_Diary2026_C12VN_P4.mp3.sig | 9be5468353a7616ef879d585c92a91bd9214fc93983acfa6192ab004908009dd |
| TKCVH_Diary2026_C12VN_P4.txt | 53fd9b286de4922e2c4ee150298e676a376366953ec31476a211d9247c53791c |
| TKCVH_Diary2026_C12VN_P4.txt.sig | eb65f03243d470d5311245146fb62ad903cd58550bff77cb0c50f4cf36524cc7 |
| TKCVH_Diary2026_C12VN_P5.mp3 | 0223375953cda999f2b232094f6271a6e0d606c75b7c9a09a1fdcbcc61c161b0 |
| TKCVH_Diary2026_C12VN_P5.mp3.sig | 6d519c6cadc4cd1ad4f44c4260f8142aa40dca28326f015d1c909553ede0c2ac |
| TKCVH_Diary2026_C12VN_P5.txt | e98d289ed1fa3ed150a15d33780d0ab38c5fe001049e3799238018fb547156e9 |
| TKCVH_Diary2026_C12VN_P5.txt.sig | 67313f039c2751ee33ca806232edfe886c85690f1410c60e09ebb4a8323a6678 |
| TKCVH_Diary2026_C12VN_P6.mp3 | 950f3aded581fc8c3fe79b3c9f0ab09f8ca4902935215bf73237fe8b591d5e9e |
| TKCVH_Diary2026_C12VN_P6.mp3.sig | 7e223cb0bcc4363ca27aa36cbc30ddbdb59f2d0aaba17813601af76ee7733aad |
| TKCVH_Diary2026_C12VN_P6.txt | 27f3875e613366634021e8182e08301be9ab9ea4da5847e6ffee3c2cc5ac4bfd |
| TKCVH_Diary2026_C12VN_P6.txt.sig | 213c0fe15d4f6c888b4980ba3a99ceeeb5c2f0a9bee7184b0ab6332162281be6 |
| TKCVH_Diary2026_C12VN_P7.mp3 | 9dd3bdfa62a20e9596f55262fc7881762a0effab95b975fb3faa219b65549e53 |
| TKCVH_Diary2026_C12VN_P7.mp3.sig | fc5e50a477d87bc9cb4901f2dcbd78081732fd3a3fb53d70682a1ff4d7a50b52 |
| TKCVH_Diary2026_C12VN_P7.txt | 26e0562eb17297ccd948c2f4da280a236eed07b6c77c1b565db22f227485c2f5 |
| TKCVH_Diary2026_C12VN_P7.txt.sig | bb90f34e117ef65e664228dc1b9ee70272a103eff26775a4d2fc5e31be080cb6 |
| TKCVH_Diary2026_C12VN_P8.mp3 | a187f098941cab38e0196dc5aa5988e9ed1d9955950b287b31272dfaf5c21038 |
| TKCVH_Diary2026_C12VN_P8.mp3.sig | 408c2cb2e069e6377e4761f051d7cfed92628e2230603841d4027bec52223790 |
| TKCVH_Diary2026_C12VN_P8.txt | 96d51246f0aad0f89b0a6899ad7c5db9fdde7e2a74a0964ff8d2163494f8f430 |
| TKCVH_Diary2026_C12VN_P8.txt.sig | 00cc16930c90f0fe4b8a00e26b748ef2a2eb56d11c8944069b6d720f6d482954 |
