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
| Cover_NhatKy_TKCVH_C25_2026_300.jpg | c9d654081fc4419d687399299ee9e8d66b77c070271bf8a185874d6f3f8d3db2 |
| Cover_NhatKy_TKCVH_C25_2026_300.jpg.sig | 0b666e0692332d22e2bf85d39201ee11782fa48c527c865c71e0f3a5f75cfabe |
| Cover_NhatKy_TKCVH_C25_2026_999.jpg | 9e613a019a06bcb2fd3be4fff6fbc9b253f8fce8f8165074bd3bd686f370c0db |
| Cover_NhatKy_TKCVH_C25_2026_999.jpg.sig | b4e530f670b43eda8087f8d6848d44b89f175c29d68665bef046c534b5d11eef |
| TKCVH_Diary2026_C25VN_P1.mp3 | 4c3c6394b2c9e882149540158c191a391284a0ea3384d8ff89d7ceb7ec080039 |
| TKCVH_Diary2026_C25VN_P1.mp3.sig | cf228e2e1f308054058259f7211684debf32785ee1db20a48c996b3b050a3931 |
| TKCVH_Diary2026_C25VN_P1.txt | c62c1f6128d00aa16d169342f252cd3f0dcf756f8ffb012ec5f8b9f95649a4cb |
| TKCVH_Diary2026_C25VN_P1.txt.sig | 0c0ca91a5854a5a1cfa1dceafca116e49f492f0505d64150e8cbd57227307ce2 |
| TKCVH_Diary2026_C25VN_P2.mp3 | d2cd59b63f9b0e2497233325d3439e4fbf9cdeae5a928a6b801160c76498345e |
| TKCVH_Diary2026_C25VN_P2.mp3.sig | b1c8994fad884fc11bdf9abcade1906d6406d5192137243ece3bc899fd50999f |
| TKCVH_Diary2026_C25VN_P2.txt | d731ca58ae63de34209838a115b25b3fb91fc30eca8a07b1312038aa79197726 |
| TKCVH_Diary2026_C25VN_P2.txt.sig | 7a45477692b21f69d13b2e1eae65a566cc6c689b59db6d23391040825c3b8389 |
| TKCVH_Diary2026_C25VN_P3.mp3 | ccb41fce94ec340dfe7c3ee623883e5b830b7c7e9c36627a03f714b82baf6ae6 |
| TKCVH_Diary2026_C25VN_P3.mp3.sig | 11061bfe3ee67dbe19e927bfb3b1ae8bb423c1929ba06fc6049379da3c69174e |
| TKCVH_Diary2026_C25VN_P3.txt | b029e0877524ea4eca1bca0079544ace5a8b83a0eddb2753a6f5ed286d426458 |
| TKCVH_Diary2026_C25VN_P3.txt.sig | e330a6ec24fbf880f0b4f559dc28095b297ca5557b8ab345fc076bd36358a1d6 |
| TKCVH_Diary2026_C25VN_P4.mp3 | cc9dc8f6e622b32be93b752db4b9229a6c6ca3c3a13d6cb965a26292a5ff52f1 |
| TKCVH_Diary2026_C25VN_P4.mp3.sig | 1ac36cb231140ed72b73bebb11dc2c87040054b7c919d592941a0a637249b105 |
| TKCVH_Diary2026_C25VN_P4.txt | c97c492ad8c7dbe4bcb2cafa96a9a4f086fe69293b6db08b23cbd6952edf3d8e |
| TKCVH_Diary2026_C25VN_P4.txt.sig | c5dde55fefcb2064dbb053215435e333b39fe4d620b56ee896824a2909b406d4 |
| TKCVH_Diary2026_C25VN_P5.mp3 | 618c226ced83f356cb19986d3bb08d5d600dfd917d5a238cc823ff9ded1f2f6b |
| TKCVH_Diary2026_C25VN_P5.mp3.sig | 7a9bb885147e8db2562e0dbd3f3e2554cec0f64c66bd10b263e714ac8eb9db91 |
| TKCVH_Diary2026_C25VN_P5.txt | c20513703a65fabb8c6efd9ee1ce19e09f78aa03754fad42ae43074d9af49b5d |
| TKCVH_Diary2026_C25VN_P5.txt.sig | 303637cb1dee997a2fbf21c7c4e1ebdb598ad107a8c97f2a119c59962bb66a21 |
| TKCVH_Diary2026_C25VN_P6.mp3 | cd9f6ceaed0def46bccdaf636a4cf4d485e3a4a50c0fb54b4e28c0cf7046fc06 |
| TKCVH_Diary2026_C25VN_P6.mp3.sig | 47adeb5a024fe66c9d4981f2e9166e941b918997aac9c82b71e71eca4330d088 |
| TKCVH_Diary2026_C25VN_P6.txt | 28ae4d26deaa1fa41ccab70284edc5ff8615a9ee14a544d9795bcef8189ddf50 |
| TKCVH_Diary2026_C25VN_P6.txt.sig | 181cc005db273064d6cbb18fbd80ce95bafeb08f08336625205c5f8fe51f4892 |
| TKCVH_Diary2026_C25VN_P7.mp3 | d40bed8afdd0c93a1273f9e75360e26cb4c5e806f55d2088cb4cb52db3143565 |
| TKCVH_Diary2026_C25VN_P7.mp3.sig | 67dde97c59b965f9df337ae98d76a7eb7acf10f5c003d52b893daae983added2 |
| TKCVH_Diary2026_C25VN_P7.txt | d727142ac88826427d2cd237ba90f21d49cba7e4c065591bb593079e8f03e462 |
| TKCVH_Diary2026_C25VN_P7.txt.sig | 4357ec08f5a29b1a0ee9277b36903182cecf4424c56439d6b2ea4e78b2062a94 |
| TKCVH_Diary2026_C25VN_P8.mp3 | 67baf8f8f49f1dadff4bb63e66acd41bc3bb394e3f20fba6125d0b09b716b1f0 |
| TKCVH_Diary2026_C25VN_P8.mp3.sig | 01f935bf47c83aef26e56a0f7ec0fbabe3bfa84fb4e09993a4b525a448ed23cc |
| TKCVH_Diary2026_C25VN_P8.txt | b427a38635d877dee91705c90f05cb5483cdcc2eaacc9ea664063b0642952495 |
| TKCVH_Diary2026_C25VN_P8.txt.sig | c6884b80ca684f527e4fa8617bcabd150d4b3e407a07d07a7da97884d9a31803 |
| TKCVH_Diary2026_C25VN_Sample.mp3 | 426bc530519619245517efbf35885e441a60e88c4308f23e7279cb223a275e63 |
| TKCVH_Diary2026_C25VN_Sample.mp3.sig | ec0ac1f3635cdd9ecc0546374591eec0e870ad45349956feb034542e721049a4 |
| Update_Audiobook_C25_Metadata.sh | 6fe7d0a98576541493058fa5b1993a7ea40006a72d3d19becfdb80e388fac8f8 |
| Update_Audiobook_C25_Metadata.sh.sig | d29c5941c0a7fcd39d1e16d4aa35c3a93fc13531284750f9d74d4a28356294b2 |
