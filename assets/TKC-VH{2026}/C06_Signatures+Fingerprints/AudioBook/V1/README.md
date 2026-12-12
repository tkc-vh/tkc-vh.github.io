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
| Cover_KCVH_C06-2026_1000.jpg | 599e9c68e452de9f4fefa4a8cf948318f2ab1fe6f8aa113e856105db9a84f88b |
| Cover_KCVH_C06-2026_1000.jpg.sig | 2e5fe746d99181c6bc9826eaa1186647576bf03d8dcc739fb52f92568719eb3f |
| TKCVH_Diary2026_C06VN_000_Sample.mp3 | a8ceaba1971761f49b3ad7a0dc28869f9513a2f88a734c24683396c916bbaa6c |
| TKCVH_Diary2026_C06VN_000_Sample.mp3.sig | e4fedd08dbe41f86dfa1f4301d2d674d356f109824148ce58ccdfd3ba1add21c |
| TKCVH_Diary2026_C06VN_A00_Opening.mp3 | 7953fad70ad90bf96cacf2d814b5c6465c8b7d21566e936ea9f595f2a18608ec |
| TKCVH_Diary2026_C06VN_A00_Opening.mp3.sig | c3a0122c28cbee0ff0155e33eda95d486b086533be4a9cbdd3e2fea77ccf1531 |
| TKCVH_Diary2026_C06VN_A00_Opening.txt | d8fdb0acf8fdd03eb76dc474bba266960784cdb2a10efc9a3e49277c23e8dca2 |
| TKCVH_Diary2026_C06VN_A00_Opening.txt.sig | dd4304d871409375daf001a05add3bd126d80bcb6e6591a4eac025f03a70056f |
| TKCVH_Diary2026_C06VN_P1.mp3 | 2c69395391adae3f9b40ad7a765ecfdb2bcab1c0880fad63fb94c03a3f94e3ac |
| TKCVH_Diary2026_C06VN_P1.mp3.sig | 70cb01a988d7e4bc763457b693f716240f0f7a9e7a2114f936e8a135efe4a03e |
| TKCVH_Diary2026_C06VN_P1.txt | 93e283cce5d31b511c3dd97c886e1e43360127aa5b160b0e91e8cd1bb7705943 |
| TKCVH_Diary2026_C06VN_P1.txt.sig | 782b1239401c81737c87c6fb71a4b7e26c9782add8f0e8977398c233e1002eb8 |
| TKCVH_Diary2026_C06VN_P2.mp3 | ed20a67835bd6157ce23e2229382c36cfde08141cb3a1cc45045ee9d5bd08a54 |
| TKCVH_Diary2026_C06VN_P2.mp3.sig | a3769d060d875293f8f898ea12a4e55bf30ad6f33865f60e991dc72d80800a0c |
| TKCVH_Diary2026_C06VN_P2.txt | 85cd5350b638275b889f6b2a4eb28286ab1eb464410b17cb3219f7cd7c96fceb |
| TKCVH_Diary2026_C06VN_P2.txt.sig | 0372ef2870432e79ba13b9b8f8288b46db3408331253d7af1239649aba5881d7 |
| TKCVH_Diary2026_C06VN_P3.mp3 | b54f91cc3254c8ded8da043697337eadd7308e92f8fa8222c2cec85c1918606b |
| TKCVH_Diary2026_C06VN_P3.mp3.sig | 606c1b45f166e460e25ed83cdb91f7ddc928cbe87f16e2e1c0a030a9e7e94726 |
| TKCVH_Diary2026_C06VN_P3.txt | 4d89e0243d307308b42977fbb080c330b62e6016529785e0a279896179a0666c |
| TKCVH_Diary2026_C06VN_P3.txt.sig | 95396fad5f6dda5064e0bf4fefaf03a0ce158c0c25cd833f01838e8c0543656b |
| TKCVH_Diary2026_C06VN_P4.mp3 | a629a6346b734b4fb9cfac5f2f5e42f215ce6917e7de9d020e64363e0056c7b3 |
| TKCVH_Diary2026_C06VN_P4.mp3.sig | dc1e811f32ca2975f6f5cd732d8abf983d8b7a84b3b5a7292c396b85323e4371 |
| TKCVH_Diary2026_C06VN_P4.txt | 81718097aba59728d3ff0125ae40e9d5023c00b4560413211078f83d053a4be6 |
| TKCVH_Diary2026_C06VN_P4.txt.sig | 4a2182ce00ed8b2a150c8a6328d64bc48a0815a33905ebb63bd06733e0255e7e |
| TKCVH_Diary2026_C06VN_P5.mp3 | df9f2ae3aa0fdb276c4cc8d91d27eb46718974689f56fcfc548831a0f81f426a |
| TKCVH_Diary2026_C06VN_P5.mp3.sig | 34523e85602628a9180e994b443caf122e90f9a66bb8365c4a13caf25b00bd67 |
| TKCVH_Diary2026_C06VN_P5.txt | f3b812f96b1e195208a6419cb0998d686b362a8943a74d5357baf60f40429820 |
| TKCVH_Diary2026_C06VN_P5.txt.sig | e73177009b9f709804c6505092f6f7354b7b03d5c0f4f9157e69b40f6ae74d26 |
| TKCVH_Diary2026_C06VN_P6.mp3 | 06bcf5eb8d98748be7729f81967147e4ab7fd50ee41e23a53312820be737af8c |
| TKCVH_Diary2026_C06VN_P6.mp3.sig | cf93bc98fd96a4acee04f3d95621d1f8dbe9216efdcf66f5bf7a3a597456f65f |
| TKCVH_Diary2026_C06VN_P6.txt | fbda6f4ec6c486942c1083dc5ddb9e8de717a351d14070dffa7a0ae397b9f143 |
| TKCVH_Diary2026_C06VN_P6.txt.sig | 5eab49382f4309ab5a9346617395e72cf2f62a42c9496427fbd51dc32f5ce73d |
| TKCVH_Diary2026_C06VN_P7.mp3 | 2f9e11582ec6c70ce4978a1b2527d4bb7de3ee19620236e2d1c99b20c05d75e7 |
| TKCVH_Diary2026_C06VN_P7.mp3.sig | 8a1a155ee0920caf0afb49f6bbb4f3f4fc083bbf6ef41cf4e27ba912559e2946 |
| TKCVH_Diary2026_C06VN_P7.txt | f8ac21ecdbc63fe01ae5a5081ed695a805ab9367c0798c2df113cfa91adce9c6 |
| TKCVH_Diary2026_C06VN_P7.txt.sig | 8883def88910ff6bee92b34ef16f1b87fc16296ea0e3c8a79bc40d62b5c96cc6 |
| TKCVH_Diary2026_C06VN_P8.mp3 | 885e4f91ea064280ba01ece3e6c370bfd3360954a71ac6e84433dd5534d4faad |
| TKCVH_Diary2026_C06VN_P8.mp3.sig | 2865712b282e61709a8fd180635b71c933b1620d0e8609afb1090e8add7e49be |
| TKCVH_Diary2026_C06VN_P8.txt | 09bd8b00ef74014c1bb71e1dc3a67c3bdf6a58e699260fee8b53d7d8bfbcc96f |
| TKCVH_Diary2026_C06VN_P8.txt.sig | 46a783cc4cc61a0f9d73516f049f8580a6815788789254f14039087ca0497099 |
| TKCVH_Diary2026_C06VN_Z08_Closing.mp3 | 3d88d7991795dd5a30554a96db5fde9d7b0b92269fd7981dda17c2e0c51ec044 |
| TKCVH_Diary2026_C06VN_Z08_Closing.mp3.sig | 495ec336a6460773127dc85f565683c1c55d9fe3ee0579bb22cd18fd18d6f9cd |
| TKCVH_Diary2026_C06VN_Z08_Closing.txt | a6fff846e8277c3c161db29547a1aadeed9ccd489b90df41064fa06da0b5e887 |
| TKCVH_Diary2026_C06VN_Z08_Closing.txt.sig | 914e276e0d6ca338c6f45de197a71a094b1d153127373b59547dcbc5b805d814 |
