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
| Cover_C23_Tieng_Gam_Bach_Ho_3000.jpg | ccad6bffc458279822fe111e6463e8a1645f47f97b3e871445cb457065f5a908 |
| Cover_C23_Tieng_Gam_Bach_Ho_3000.jpg.sig | 3b3350350da7fb14e359a79ed0f5a444dab08a5814bb2e8a492f0ebe5c8a3bb5 |
| Cover_C23_Tieng_Gam_Bach_Ho_999.jpg | 04825b79d5ac13d47228bfa9f6153f42dfb1028f977ccd464a6fcd9ff0a765e8 |
| Cover_C23_Tieng_Gam_Bach_Ho_999.jpg.sig | cbdc437479c0af515363a48174c3cf5f81a867d2fc4651cbf6f0de628cf1f521 |
| TKCVH_Diary2026_C23VN_P1.mp3 | 46d0afb9e9956f0521812c4994c847703701bb33230bb0289e03aa53a7590e9b |
| TKCVH_Diary2026_C23VN_P1.mp3.sig | abe2c7ac6192a75927eda6e97ed57d39f01f43bddc602262572f1bd8cb4008af |
| TKCVH_Diary2026_C23VN_P1.txt | 039b46435c994a73272bbd8eeef128907b9e19e2e22c81a9b0cc9637276e88e3 |
| TKCVH_Diary2026_C23VN_P1.txt.sig | 1014d19e0d74f84c2ca511d98d6fc6717e94e26d2b9206c5e1a3934a2ea4f3e5 |
| TKCVH_Diary2026_C23VN_P2.mp3 | 79d1dff15808a28c9064f51cb1770d4cd934f53f05973f0a7e4398dc3cc3b0a2 |
| TKCVH_Diary2026_C23VN_P2.mp3.sig | b6db11fb81ee970ce35e2392a9d1e918d8de936bb01ec5ddf0b394dae4f09a1a |
| TKCVH_Diary2026_C23VN_P2.txt | 1ae0e32c0aa02c66ead4d1ea97aa56c70b264cc83ddf2e4a36f6a532dbe13989 |
| TKCVH_Diary2026_C23VN_P2.txt.sig | ad576d100c90451eac73a15b723cdd6031217670937c8d08cb9d5cad27631901 |
| TKCVH_Diary2026_C23VN_P3.mp3 | d51d50e6aeee76ace092e773c1217e9dee3bf773506141bb314db87a6953f2ec |
| TKCVH_Diary2026_C23VN_P3.mp3.sig | 6df15ba7a7040585ba1e2abac7697ea69658753f7ec8dd917d8d46cd763c4b31 |
| TKCVH_Diary2026_C23VN_P3.txt | c4ab835c0c3845f7f157eaeb116757684c0760f21c03310504effffa1cb56bbb |
| TKCVH_Diary2026_C23VN_P3.txt.sig | 9bfea9699f2859912f0df7d1bc6a398355944c6135648e4a2cb0a5938680ab46 |
| TKCVH_Diary2026_C23VN_P4.mp3 | 92a9bfb2c4746e30c978e924a464fe6ac14ee5b169ff3d3239bbb50d11780908 |
| TKCVH_Diary2026_C23VN_P4.mp3.sig | 048e4774a2ae917c82127addf49ba58de306b883e798e7f703bfdff74dcdfb6d |
| TKCVH_Diary2026_C23VN_P4.txt | 9db2b7859adc401655a256016bf59c68f6ca207bbc6cca2c7bafb0ff4c001953 |
| TKCVH_Diary2026_C23VN_P4.txt.sig | 7bc464e19e665bfee1a2fa50ccb6521df007a68b2ca8598d5cbc2e5c774c9d2b |
| TKCVH_Diary2026_C23VN_P5.mp3 | 0b64eae3294223bf1b352e0ec2367d170875384a4e0da74b7afb017e22f1e161 |
| TKCVH_Diary2026_C23VN_P5.mp3.sig | 8fdc9d0dbd59ed58b324e232b570e3a0fe1bd86efd4d8662d42baad697445caf |
| TKCVH_Diary2026_C23VN_P5.txt | 012efbe9802e7fd2f37cdaf34eab0414bb458b55e4f7149a9a1a45ee33d4bdd0 |
| TKCVH_Diary2026_C23VN_P5.txt.sig | c7689cd9092ef7010ec56a8785d333e103efbf20071b41975c684e270c75a668 |
| TKCVH_Diary2026_C23VN_P6.mp3 | fc33b841c27435626614d8a37111202273e37693eb36461183396972d9c72ecf |
| TKCVH_Diary2026_C23VN_P6.mp3.sig | 53ee011a92463b4f01e2bd83f236b6a7ef1317becd0a6d0f69ef10fb03fc2785 |
| TKCVH_Diary2026_C23VN_P6.txt | ee3b305fe9aa725d6233a9b5a1de129c20eceae89f5d04630deb7f64a2743c00 |
| TKCVH_Diary2026_C23VN_P6.txt.sig | 4fb5478e1f71938a800a930f42170cfb5d7768fd19d511ec441d77b5bcdb9376 |
| TKCVH_Diary2026_C23VN_P7.mp3 | 16203686dfa5b5cf74a5900fa081dda05d49f803b575dab207670ca1d268c1ee |
| TKCVH_Diary2026_C23VN_P7.mp3.sig | a2096cfe4957846031ff2b8e851687adb4b233a6458dbc09f363e870b4a7de11 |
| TKCVH_Diary2026_C23VN_P7.txt | 23dfc0a29d97087bab7d08be901650266fb856e46e8eeb3822ce2166083166fa |
| TKCVH_Diary2026_C23VN_P7.txt.sig | b42c750d2f0d41338dc23aaf849cf181b49c6171e2012c930ed1452e08f9add8 |
| TKCVH_Diary2026_C23VN_P8.mp3 | a21050c77d83abe82527fe38dec57a8960bc167739f78337cdb4bf37af8e6526 |
| TKCVH_Diary2026_C23VN_P8.mp3.sig | ba959654f1bcc4c509a7566bf28fb11feabdfc059ad55eda15623f00c91befad |
| TKCVH_Diary2026_C23VN_P8.txt | c9e38cda1a853369f6ed6f359fbdd1978afc550c2f561954e22bb4046062ff9d |
| TKCVH_Diary2026_C23VN_P8.txt.sig | 104a93c50e444f41baaa2de61b4b80fc6191c160689a083694da05d35929bc12 |
| TKCVH_Diary2026_C23VN_Sample.mp3 | 7aef2450bd265632f89b4654f8fdf4ca1e852ffacda42c14c70a0fed7bd112ea |
| TKCVH_Diary2026_C23VN_Sample.mp3.sig | c3c730007290de265c62d3babd28ac1c709fa429c173acfa6f100c8aebdfed80 |
| Update_Audiobook_C23_Metadata.sh | d7e65ec99e4033fcf70d7d5f7b636f6fb3ec545c15b6011d2dd896467ce23329 |
| Update_Audiobook_C23_Metadata.sh.sig | 7e46982ade72348e42f8d18bed715266987e11d375a749d553916bb1119988cf |
