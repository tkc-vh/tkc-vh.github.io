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
| Cover_Nhat_Ky_TKC-VH_C20-2026_3000.jpg | 204b33efe831bcd959154de66a6683e2ff3759a3092a3be3a8d43d4bc0e13e83 |
| Cover_Nhat_Ky_TKC-VH_C20-2026_3000.jpg.sig | 28c41ed86375fc11ee010fcfdc2e70f20a6986979579c64b0379a7952dbfa8cf |
| Cover_Nhat_Ky_TKC-VH_C20-2026_999.jpg | e7ae375f63b19c4c454ffcba694d8876c17146d69fa38a442675d231ca0a17d1 |
| Cover_Nhat_Ky_TKC-VH_C20-2026_999.jpg.sig | f4cc2bb638be09a709cd083467647ef1a959a4be5a550697793cf30f2b84bc5e |
| TKCVH_Diary2026_C20VN_P1.mp3 | 2d0fe26e8cab245fcfea39ecd6e15dfa3d7e3d4903a386b752b4b8096f74b1b4 |
| TKCVH_Diary2026_C20VN_P1.mp3.sig | 29dc3833452e154aef675daa4132e5fe78e62f8fc7365c92bfc11e20885b3747 |
| TKCVH_Diary2026_C20VN_P1.txt | 3341bfdf20b277b470a35339d4815aa5341536d9620097e922b08fb9fb6b3f3e |
| TKCVH_Diary2026_C20VN_P1.txt.sig | 4475f5b27b39b35e62e787d974d730d9acbc9a7cfcda50d91f4ab6c000f52508 |
| TKCVH_Diary2026_C20VN_P2.mp3 | f8362d5f629aa806162d4700410afa429292f146bf80d55842b77feeb89e2aec |
| TKCVH_Diary2026_C20VN_P2.mp3.sig | 9b973b9ef0880962b135af64608ed64cf2e11d91731bcb0df441658416bbbfb7 |
| TKCVH_Diary2026_C20VN_P2.txt | 3dbc7fae30e6c397ee838c453e0fb89ec786689b4580a5fb49429dddac811112 |
| TKCVH_Diary2026_C20VN_P2.txt.sig | b588e52f6e67a2eeda3fa005f6b49d9fcbe0b4b017fd423463693a7365eed448 |
| TKCVH_Diary2026_C20VN_P3.mp3 | 753f2e3f92e9c6a95bc04a1156be079f4b85d412d622a630471a26effcb061bd |
| TKCVH_Diary2026_C20VN_P3.mp3.sig | b077139cb6a7a054e668435afb3e1ec1a264b0c863775efc7739385cfb49d6cf |
| TKCVH_Diary2026_C20VN_P3.txt | 14604d6c9cfcd3c8972f488fbedebc2c8f8aba0ed5bd44e8d301addcaaeb37df |
| TKCVH_Diary2026_C20VN_P3.txt.sig | d1204c2c0eeb4bc8efa1fbeb62af1c0098390a93abe2e5012ddf33ec7ec56b99 |
| TKCVH_Diary2026_C20VN_P4.mp3 | d97b28f77718d8212ccdf3b70bfbe17c9fb572d7cf29e786b0eb08ef88df15d1 |
| TKCVH_Diary2026_C20VN_P4.mp3.sig | f2e82792ccd2454b297d82a268e1d81983a0d090bf2addaa120f0739ec88ae5a |
| TKCVH_Diary2026_C20VN_P4.txt | 1e868563f5426b92a1218a24e9f9ed8c1db5947bd1649b74c190cc3c7c05c36a |
| TKCVH_Diary2026_C20VN_P4.txt.sig | 3c78de46b3e6b9b608b6bdea4c91d7ca14b433ca61812ed9a3a0da3128aca678 |
| TKCVH_Diary2026_C20VN_P5.mp3 | 8aa5205709ffadf7b3b25ed7b4696ab70e91f05854722db24f077cbe6e79cc87 |
| TKCVH_Diary2026_C20VN_P5.mp3.sig | 59d1c60bd3221024195eda776e3fa545faae813517946dd584848cc6a9d2fdf8 |
| TKCVH_Diary2026_C20VN_P5.txt | 485fdb0c19d5227f6d1b5f4c84803c730b62ed8919ec9785af7adf96dff3e936 |
| TKCVH_Diary2026_C20VN_P5.txt.sig | 9021abbd6c9fbf54b874836430d6c14750c95f50471a48005c953ed65dc34c1f |
| TKCVH_Diary2026_C20VN_P6.mp3 | 65c511064d047c251c67e3e59967192750fa850d6d1dfad6d38b15ec8a34cfa4 |
| TKCVH_Diary2026_C20VN_P6.mp3.sig | f9c22f2fa0f4177f5351899a8c4ca8ae77ee381a67a2e70f1af99877861ac5ae |
| TKCVH_Diary2026_C20VN_P6.txt | af2619dba46683a81e1e03ad1d7ef5822f3cfdf1e486c2b7e16c99cd3363e782 |
| TKCVH_Diary2026_C20VN_P6.txt.sig | 7e5b6ee92826715527e7d80cd5c83da813d4563b73b3692a42d03524c79c8fe2 |
| TKCVH_Diary2026_C20VN_P7.mp3 | 4e0d911b699cc585374ec6d4e185865f2dbe90bcf4e42db34af83e13f516172a |
| TKCVH_Diary2026_C20VN_P7.mp3.sig | 11880c6cc41a8b5eda7c1096d89bde597f4f3ce7aa9fea0702917b1a26ae0288 |
| TKCVH_Diary2026_C20VN_P7.txt | 736e247881226ccb527f8c417e260e89b7e4d29cc0417d9da020d8551483c6aa |
| TKCVH_Diary2026_C20VN_P7.txt.sig | 6dd661c56fb3f4f15071e8ca7b66caa8c2c6681b752dc9d6f01ec1f5b79a9760 |
| TKCVH_Diary2026_C20VN_P8.mp3 | 4396bae85c15f20a08ff8cbff485c8ed4f6776f7a8e42816f726fe96caf48908 |
| TKCVH_Diary2026_C20VN_P8.mp3.sig | 3fdfdfd94d8832c79a17e41a37e56c15dc45d41bde10b997af3a828cda2d9aba |
| TKCVH_Diary2026_C20VN_P8.txt | 98f3ab37df875ddfeb4503cc923e8f414e9863441b84c6a1d3001ce72143e14e |
| TKCVH_Diary2026_C20VN_P8.txt.sig | 0bec59fb479d810b535e79ad9df60d75ffb79b1032acd9ac2b78ff8ee93e26fc |
| TKCVH_Diary2026_C20VN_Sample.mp3 | a9c4a613b031ab59c24124379d10109e4ea1dd2102416bf4b30d2602bf044cd0 |
| TKCVH_Diary2026_C20VN_Sample.mp3.sig | 738c41bc077140df7d09e88aeda99aace5e6391bf79d95c46c09627ce255cf3f |
| Update_Audiobook_C16_Metadata.sh | 023b37aa4bd35b87c4788944835ab0768ddafab72ca308452943bbce0f5c8912 |
| Update_Audiobook_C16_Metadata.sh.sig | 54ec904ea6aa9277c983d9ba1d6033e4b379c4772b90295f4d65d33925f9b577 |
