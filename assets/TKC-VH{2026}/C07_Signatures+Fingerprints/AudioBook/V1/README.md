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
| Cover_TKCVH_C07-2026_690.jpg | b7f6d9a4b4a6144442ef88c340daa7ddf7004889ed2d0306beeb62e95c8cce86 |
| Cover_TKCVH_C07-2026_690.jpg.sig | ae88040cef233b7576e94a6381d1b1bdbc311cfa27a6febf4bb675c3eb835c2d |
| TKCVH_Diary2026_C07VN_000_Sample.mp3 | 8338caf6d7f5faf5885d7518041865b83b9d9ee0fec777e4a65e87bb2dabe8bb |
| TKCVH_Diary2026_C07VN_000_Sample.mp3.sig | de2817c05f6ffc476111ddffbed43eb43fd07c558d98ca9dede5449a76227b12 |
| TKCVH_Diary2026_C07VN_A00_Opening.mp3 | 00d5ea03b62bfb41cbff5245f08222e55fb7a0311773129ffeb13f9ab0b620c2 |
| TKCVH_Diary2026_C07VN_A00_Opening.mp3.sig | 639e81980c5ffb14fcecfeb6958ac4fa7b0496bde356c6eb4d3737b3d47b64a6 |
| TKCVH_Diary2026_C07VN_A00_Opening.txt | 58d807b5069bd0b7d5d292343963ec3ba6abcc2b44d3df900f331bf793e9c7d4 |
| TKCVH_Diary2026_C07VN_A00_Opening.txt.sig | 31b2fff3817aadfd0c7cfddfa192339cb6ecaef85e60519ffc2e20003a941d1f |
| TKCVH_Diary2026_C07VN_P1.mp3 | 7c0ee4da91315549226ceed6b7552cd32c7e67a0b147f6cbcf3daf9bc13485ec |
| TKCVH_Diary2026_C07VN_P1.mp3.sig | 462d2306612252f112e0bf3ac3a92943b644d0252e27fed20288fb2aaaad1978 |
| TKCVH_Diary2026_C07VN_P1.txt | 894c4fb52490bf88ad5bbcc572655bf597125a247d1e604b20e55fe7a755afe6 |
| TKCVH_Diary2026_C07VN_P1.txt.sig | 208c83e760091bff05d26beb4b41d9b00db3527826ddd04ddd1ded6a2acea158 |
| TKCVH_Diary2026_C07VN_P2.mp3 | 4f02c8f1ed50828ab28d3de69e379b93b4cd8cb118ce4e9d783e03e372abd41e |
| TKCVH_Diary2026_C07VN_P2.mp3.sig | d6a7281c7edbdac404d8e72ff0084471f20704d9efba2b066900131d814758c4 |
| TKCVH_Diary2026_C07VN_P2.txt | 2a64cded6208500614ef18ff6e1ab2e584468f71c65e88511fb5fe2416acaa44 |
| TKCVH_Diary2026_C07VN_P2.txt.sig | 35ca7c65a5e594fb1fad9ea0052abfd004c7a4ac623d5af68c6bc5f606fa04c6 |
| TKCVH_Diary2026_C07VN_P3.mp3 | 8ae1485b7a8d9cddbfacc8e761ff329d4010e9aacbbe697d0226954e65764851 |
| TKCVH_Diary2026_C07VN_P3.mp3.sig | 3623ecf1cbfe18ffaddc419e34e7e00658ff5690249ac98308f836809045b70a |
| TKCVH_Diary2026_C07VN_P3.txt | 0e5889a049bfe2806e9b1d921fba3e15a439044aed205014b814e033de404692 |
| TKCVH_Diary2026_C07VN_P3.txt.sig | 1c99a62589dd2a9ff5b434242f8bcf813884e86544525ff9e0d1aae96a1b5261 |
| TKCVH_Diary2026_C07VN_P4.mp3 | 20cab83e0bb706b427ec964885a930d52088c103b18e3d92afdc7b233a321fc0 |
| TKCVH_Diary2026_C07VN_P4.mp3.sig | f349ccd26f47acc899d642599dd5fdc45fdd7db7f19a2d789465b0caf5d322f8 |
| TKCVH_Diary2026_C07VN_P4.txt | ba48b2eaaf9b8d3bd417665201d6cfa2cee6fb9bbcf823d45a6f73dfe7259aa2 |
| TKCVH_Diary2026_C07VN_P4.txt.sig | 41c8aeb83ad9326f78c8284f2601e50114c54f8cf8e728612f1ad6e2daeb28ce |
| TKCVH_Diary2026_C07VN_P5.mp3 | a0c5e3a31d75bf8e7689083f182acd0badc8d4437e3bcb2751b94af059157938 |
| TKCVH_Diary2026_C07VN_P5.mp3.sig | 8b692d66f5f5310feb8dd2f50023fd806f2e0fa62c854c0f3c7bc2f3c788cd4a |
| TKCVH_Diary2026_C07VN_P5.txt | 9986bb12fd90facdb046af39678f6df6693be232e802a5370cc00902a241f4ec |
| TKCVH_Diary2026_C07VN_P5.txt.sig | 3cecf3acf1450991f3ae3382cf1d543c93805eb266cabb2a2421921c3cab188e |
| TKCVH_Diary2026_C07VN_P6.mp3 | 9b49ddbee488c60850659bc15d299fa185caf3ddf94f94e576c76820cce148ae |
| TKCVH_Diary2026_C07VN_P6.mp3.sig | d87e761ca3e97731b4408ea511e0ef8bacfc7058fe8e48ed31e4c7924984e51b |
| TKCVH_Diary2026_C07VN_P6.txt | 6d7d5148db5d625dec6a7d5adce59a2a04d45c6412e00890c45c77c87b33e24a |
| TKCVH_Diary2026_C07VN_P6.txt.sig | a711dd39fa3fc5236f7e93ab22c2fb4e58c63f7cd8da1aa27ea8fd68784b2d7d |
| TKCVH_Diary2026_C07VN_P7.mp3 | 89a80abaec7d816ce900d5262fd00a39a2988552442479c869e7c67bbe1e646f |
| TKCVH_Diary2026_C07VN_P7.mp3.sig | 0d96d33c7ef152ce3c3b46ab7541d27d253edb5d2d36e65c44304346efbf2eb5 |
| TKCVH_Diary2026_C07VN_P7.txt | 5885def201720a7e6a74424b9724f33fd7d284a19dc24fbdeea005cd2d8d32dd |
| TKCVH_Diary2026_C07VN_P7.txt.sig | 49632987bb4bdde00b2c753ff9ff872702d0beac0539629d0ef0a6c680a3ea00 |
| TKCVH_Diary2026_C07VN_P8.mp3 | a40fe8320ec8de470cb2229dcca3d9b6e02a08b8cdc48dbbc72c0fe81bef5f8d |
| TKCVH_Diary2026_C07VN_P8.mp3.sig | 2cafc3e7ff198a36d4d699471df5ff6cba8aef979b7484872eec70372f9318a0 |
| TKCVH_Diary2026_C07VN_P8.txt | 2908baaeb16339b9d1324e64e62b47382adbdf91fcafd126e8eaca362a97a5e5 |
| TKCVH_Diary2026_C07VN_P8.txt.sig | 557214655bd854edba101f39e8200cd1d3e87a8df07437f38041b9aa6df95427 |
| TKCVH_Diary2026_C07VN.py | f9eae916fbcc61654a11b3f8e2758240cf785b851ed8a99d599472f112ba2938 |
| TKCVH_Diary2026_C07VN.py.sig | 624d224d9d5070c16f3775c70d3a50c4bc68b7f3ce16dbee74961e36359a8a44 |
| TKCVH_Diary2026_C07VN_Z08_Closing.mp3 | 673b590c2bcb90897de094cf1f5a316669eddc542a79eb931a7fad4ed48f4749 |
| TKCVH_Diary2026_C07VN_Z08_Closing.mp3.sig | dbb79962239f6ed5da409e76054a947b3aa46b8183a920440db34637637fbdc8 |
| TKCVH_Diary2026_C07VN_Z08_Closing.txt | 819456582235a31fbf366b8806d1cbc22c18f6511d2b6e87cefc80761cee0516 |
| TKCVH_Diary2026_C07VN_Z08_Closing.txt.sig | 68db31eb75efc4dc603504d55fd5aaf0feb7437806882e7dac8ea9eb537bae2a |
