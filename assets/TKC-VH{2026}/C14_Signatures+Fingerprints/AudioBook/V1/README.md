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
| **Effective Date** | December 17, 2026 |
| **Signing Date** | December 17, 2026 |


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
| Audiobook_TKC-VH_C14-2026_3000.jpg | 1677ae7176b02a9709d9b39e094f8dfab0f7a623c953c23323505facd4a3b586 |
| Audiobook_TKC-VH_C14-2026_3000.jpg.sig | 497bccbb4410dc0e1f332bf72f097786e93e6a03fe3f007e02dbd332fece6ed2 |
| Audiobook_TKC-VH_C14-2026_999.jpg | 7454a0a76bc9c631e1e9b5c5b1364d37a7e601008c602f3cb35730ac40a9b8ed |
| Audiobook_TKC-VH_C14-2026_999.jpg.sig | d93482ec8e172ba2d049b2d5fe8bf9061fb3d8330b6b8647dd22017acea25b8c |
| TKCVH_Diary2026_C14VN_000_Sample.mp3 | 77e90182e2432196663a66345baa475dab8e2a9b8aef7e7d208ff1e6c74495e5 |
| TKCVH_Diary2026_C14VN_000_Sample.mp3.sig | 9c157f6efb4a6431b845b5d26308468928f5b95e60296b7b442fcee5d56231f6 |
| TKCVH_Diary2026_C14VN_P1.mp3 | 1c35f390d54d7ac9fd4a90832431002948de9975c76050ed059a3f12bba96d1a |
| TKCVH_Diary2026_C14VN_P1.mp3.sig | f9f26afe9c4671e15815fb0cf5043d59705349d9ee965570633e5b6142fc5005 |
| TKCVH_Diary2026_C14VN_P1.txt | ababb6a77b31b5b012355bdc8e05900ec1302c2c9506f70790405f50591d7d48 |
| TKCVH_Diary2026_C14VN_P1.txt.sig | f88f60469435e6b5fbfa875c48c498f7ffaa5c58d094c2e3cf50131547b5b8f3 |
| TKCVH_Diary2026_C14VN_P2.mp3 | da78c694e6fd8e3bf669b92133aa844e9dde1ccda3d991b4275a2a0eda256480 |
| TKCVH_Diary2026_C14VN_P2.mp3.sig | 4ea5341f06da39e7afeb5c87911a09637efe54dce6b09bf32e4f108d66191127 |
| TKCVH_Diary2026_C14VN_P2.txt | 4bb60d9fdb19f10c27f9c07f1e59fe7cb99af89d559200600956d68ef030f20a |
| TKCVH_Diary2026_C14VN_P2.txt.sig | 781c49520c3c3944f0a5df8fe3725db25c367be2eeb07d12a2d366e64b95c210 |
| TKCVH_Diary2026_C14VN_P3.mp3 | e2d82e39651bfb6f7023d8b0f497e842ff24902ecfdf01e6c6d41dfd63bb014d |
| TKCVH_Diary2026_C14VN_P3.mp3.sig | 9d9aa3ef66b8e83e0b30f7b23d05919fd08ba297038f827c6c7f86891c88dd6e |
| TKCVH_Diary2026_C14VN_P3.txt | d019517e69d6609dcd1a29a7bd8bbdff56f6bef7ebeaea08df5e5b50643b19a0 |
| TKCVH_Diary2026_C14VN_P3.txt.sig | b9e3a78c2a975073c676e239e1c69a27e62dd5190ac50a95454ddd642aaf1f4a |
| TKCVH_Diary2026_C14VN_P4.mp3 | 37ccfdb0d9cc009d62288b2a07186b1f5c8acfc8554b010c698c28afbe846337 |
| TKCVH_Diary2026_C14VN_P4.mp3.sig | 2c08100460dadac0f9112cca4440a9118a8b0b9a57fa90ea1e022edce2d6afbd |
| TKCVH_Diary2026_C14VN_P4.txt | 0e27ea077813def2ec28b75c6984094b2fe3a0db0ac87c37f9180e19fd863189 |
| TKCVH_Diary2026_C14VN_P4.txt.sig | 6051675b592180356f9b65d54851631c9bf1304f4706c465e43046483feb8a6e |
| TKCVH_Diary2026_C14VN_P5.mp3 | f80c018d1ebb7f5fac43f55ac151d656d371c9728cc31590fd28314c96d0936f |
| TKCVH_Diary2026_C14VN_P5.mp3.sig | 11c2ac2185f682de418538dabd9e2dd27192c6a8d4f622e5229f866467b6ef88 |
| TKCVH_Diary2026_C14VN_P5.txt | 4a87fef080d2b3245f27c7fe4180b01f4449749584ef2f8f539f6aca54f6ec11 |
| TKCVH_Diary2026_C14VN_P5.txt.sig | 56d380d007f39673ffa0e93062a5697c34c89ac41988a9ee5a4bea3cca5da095 |
| TKCVH_Diary2026_C14VN_P6.mp3 | 4aa50f8480eeaa94562fb138628a53f5d1d11b002aba4d29d467f66c9f39df4d |
| TKCVH_Diary2026_C14VN_P6.mp3.sig | e128b19d2afdc6adbe7a552605637d42e22aafdc2cefe573dc236660b7d60a60 |
| TKCVH_Diary2026_C14VN_P6.txt | 5a9afec2c3f69ae1aad1115ab2c007c23de3c77a8049aefaf984590afffc9c1b |
| TKCVH_Diary2026_C14VN_P6.txt.sig | 994ef14fffa4ca98e0e78ddf5c22746119e32f1c109a00e86970e19be52a09b6 |
| TKCVH_Diary2026_C14VN_P7.mp3 | 41b003e5146570e111cd42f0c6e54e2659803da2bdcbffbffc04892dd209c3b7 |
| TKCVH_Diary2026_C14VN_P7.mp3.sig | 797749814a7846a3afe549976682b7f4adff911ecae0eb7ed5862fade9421d99 |
| TKCVH_Diary2026_C14VN_P7.txt | c5546b34855e2e62478cbb5e00b64a0ca42a2ab2ddb34b46eb30a0e1e8e89f88 |
| TKCVH_Diary2026_C14VN_P7.txt.sig | d63a01d6d88023394c156bb75ce5b0592977e3b821982501c9619a584976b655 |
| TKCVH_Diary2026_C14VN_P8.mp3 | b0a1df3828e73c8e9cd27379eba63f86ea483c7e29eae78c2f87d32e3a79d7af |
| TKCVH_Diary2026_C14VN_P8.mp3.sig | f0519c59a18c8776f88b0c2fd9028a82a5f7bdbb2198cfb0a7a7cf32bae363e9 |
| TKCVH_Diary2026_C14VN_P8.txt | b0ee93676edb638075a9d6aaa170d9d48813cadca00f75dfd6815c9322ccf780 |
| TKCVH_Diary2026_C14VN_P8.txt.sig | 1978d81aa96060d243729f176ab8c4f520e25473fe4f345d39ea398660c5a758 |
