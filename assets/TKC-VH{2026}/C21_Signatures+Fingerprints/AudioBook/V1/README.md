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
| Cover_Nhat_Ky_TKCVH_C21_2026_3000.jpg | 473d41c5303081e1863efbeb1442c604bf8637583105cf3d3dfebb33b682313c |
| Cover_Nhat_Ky_TKCVH_C21_2026_3000.jpg.sig | 20587413d9ba281f00beec19572f911f5e6c1ba973b5bb496ef5eef95561b0cb |
| Cover_Nhat_Ky_TKCVH_C21_2026_999.jpg | 84e671b49dc2d211964754c9a9b17f5d2eeb61d027777e962e5ffbbc471940cb |
| Cover_Nhat_Ky_TKCVH_C21_2026_999.jpg.sig | ef6815126380048ce5417117fdce4e3d5fe56b2ac53c6b6c96075aae3eb62b9b |
| TKCVH_Diary2026_C21VN_P1.mp3 | c5cc5b1677dc4ddc831bd8712f99a9f314bfdf8b16c0a605a8612bdf15241b18 |
| TKCVH_Diary2026_C21VN_P1.mp3.sig | 5f8a6bb4898374b153baf06403ab87f44fef83d553ca96e334615c6e83a5af50 |
| TKCVH_Diary2026_C21VN_P1.txt | d9eac00f03e6399a63df6b8eeafab747e4bbefaf668d5e95b2da6160a5528973 |
| TKCVH_Diary2026_C21VN_P1.txt.sig | 78fef5ffac2101922babb9fc873e60b8db58647834658f3fae4f9bbcf08828bf |
| TKCVH_Diary2026_C21VN_P2.mp3 | df94b14c50419b907509272ab556cb65c7bbdb52a0e6c4d00e685d84626274be |
| TKCVH_Diary2026_C21VN_P2.mp3.sig | d776ca2674ec4d46d0436908fdecd15ed537d21b4889a6c39bc6d44051872f20 |
| TKCVH_Diary2026_C21VN_P2.txt | 83c0537429393e1822b80571bb7c59377916b20d7ec5e7e6c769df2dcfa3be9b |
| TKCVH_Diary2026_C21VN_P2.txt.sig | 2c50aec59835aedbe9cb2ccb26f9deb11c60e5becf572841f4c315a2d1cd5759 |
| TKCVH_Diary2026_C21VN_P3.mp3 | 028e39ac8a4ae7b68abc418d56afff72d702441441db1814cb087c3b8c41e29e |
| TKCVH_Diary2026_C21VN_P3.mp3.sig | 3ba71a6932b0e6d2bc759a26211ad0638b99e65de7b8ffb04064b53c886fafbd |
| TKCVH_Diary2026_C21VN_P3.txt | c7439b7838a95290abb0923aac6506fe9fe4cfe3d6813f9d6b4f946962e70ec4 |
| TKCVH_Diary2026_C21VN_P3.txt.sig | d930469d8743e2079b89056e1bc014ea1afb4b094702e8026fbce5058dd35148 |
| TKCVH_Diary2026_C21VN_P4.mp3 | 5bc569f0b3fb864ec4ba33a3f4cce1b445d55f8515e398d45a14a5d16ed1ac52 |
| TKCVH_Diary2026_C21VN_P4.mp3.sig | 4e237129a025950ef17c619dd69754fb09ad596d80c7d635e38918507cae0343 |
| TKCVH_Diary2026_C21VN_P4.txt | 85832eb341ed9ff6484e819ddb08eb58644e768895f8fd5350ca65634e741e48 |
| TKCVH_Diary2026_C21VN_P4.txt.sig | fb9eba6ca6b16edcdc1c136b3132ac931b050f58f062af0b9384039d1655108a |
| TKCVH_Diary2026_C21VN_P5.mp3 | 9d380762107edda3859a33d2f19dd99d072c656a85bca2162921c3706247e07d |
| TKCVH_Diary2026_C21VN_P5.mp3.sig | ef43c4753887850333bfa832be88f160f0e52b972640b82c3e6b255c58291d10 |
| TKCVH_Diary2026_C21VN_P5.txt | 18df474ee9919e39e1b4e3072dd03df3be6803042d5f72efb78ddd074f088fac |
| TKCVH_Diary2026_C21VN_P5.txt.sig | e7fed6d1de5897d7abe1fa9f46e877eeb3b46c04acb0b7cd7d5c4656f9e77f54 |
| TKCVH_Diary2026_C21VN_P6.mp3 | 2f2050fa1028244cc9834373af52bd2d16f37874a4377444f4e0ad40ded3f228 |
| TKCVH_Diary2026_C21VN_P6.mp3.sig | d39f692d62f13fe4cdc5bd9a1d6bc1a21936db08f1ab38550c97351d42adaa76 |
| TKCVH_Diary2026_C21VN_P6.txt | 720e1a80e04c404c0b20b30683b49f574296b08cbc86a7f7316066a94c1fc516 |
| TKCVH_Diary2026_C21VN_P6.txt.sig | 65e10e345fee087d5ee3705d568cbd077a9b511fc3effdf01d616ef1b12f7d6a |
| TKCVH_Diary2026_C21VN_P7.mp3 | 05812440aea165e9821726d69a286632109c34df41d769f1bbb9dd2a5ff6a12e |
| TKCVH_Diary2026_C21VN_P7.mp3.sig | dc0a1683fa81ec0ef1825529e99e13f41b7d4c86ae63fd478b5a101caf4bfdaf |
| TKCVH_Diary2026_C21VN_P7.txt | 0dc0ec13670f88ab4eda721fa93dbd787adb05b9751801396604233febbd3541 |
| TKCVH_Diary2026_C21VN_P7.txt.sig | 4d277dd39b3c9df47aebb9e2f0e7ce5c492c78f955b60d4fca8c44182941952b |
| TKCVH_Diary2026_C21VN_P8.mp3 | c65c2a7bc48ff37d598c3ae748fc548210494b8bfca0af81f1d45c33c32fa333 |
| TKCVH_Diary2026_C21VN_P8.mp3.sig | f725a3b8c66109bad03f58749eac4eb91b499b1f7654fb4e7490089fcc992cca |
| TKCVH_Diary2026_C21VN_P8.txt | 952ddd4a67ea1b25b6718f6ef32528d7a87e90ff38350e5b1856788a64c9a899 |
| TKCVH_Diary2026_C21VN_P8.txt.sig | 50683b2f5336db096aecc5fa8aa6853ff4cfe8af1663d2744f57cdbeb889c3b7 |
| TKCVH_Diary2026_C21VN_Sample.mp3 | 26f257ee4010745efef83fd795b03794a94716798eeb6cda89f2cd4101089b60 |
| TKCVH_Diary2026_C21VN_Sample.mp3.sig | 3b3d9001b21075baa5c226eefbf43a5dc7bb246ee75b3ec0f3c9b05352730e85 |
| Update_Audiobook_C21_Metadata.sh | fd97ffbaee4c5295662d8f65b48ed56b8a71b5bdb342f4974b0cd18672714bbc |
| Update_Audiobook_C21_Metadata.sh.sig | a33f40080dcb893c75b3e26c3a40a74fd04899505ecec8484036a1735dce272e |
