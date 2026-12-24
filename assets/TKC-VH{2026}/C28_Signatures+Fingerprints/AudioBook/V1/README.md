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
| TKC-VH_C28_2026_cover_3000.jpg | cc574e34502f2c365042847dfa6abeaaf082751cec5109a599572ea0f3322832 |
| TKC-VH_C28_2026_cover_3000.jpg.sig | 16169e5115c6842267ee01b8558d16eba7456b78791b86445b37aceca7d299ac |
| TKC-VH_C28_2026_cover_999.jpg | 3fbb172ea2e68debe7959a133d658779a6ea76b841e64ab36af11844710d728b |
| TKC-VH_C28_2026_cover_999.jpg.sig | 2ff7580172f4e0d239a6647a9a18dbf0546f452583a80522569cd3fff2e7186f |
| TKCVH_Diary2026_C28VN_P1.mp3 | 67cadbc4c7b8ae952b449ef018256a4de7c25558e40a4a4f5ae2021d587228c8 |
| TKCVH_Diary2026_C28VN_P1.mp3.sig | 30e90613e7c50c12f3fbb30f3834194faf956f83145a59649defd6e6db2a0128 |
| TKCVH_Diary2026_C28VN_P1.txt | 10933b0f279fdf3c2ae7d2f6d9e695a637168a3961026dcc0feb765033a1bc51 |
| TKCVH_Diary2026_C28VN_P1.txt.sig | 417837f590da98f2ec335bbc2a29ac40b6cc21bb9504884b9d6834461d7f5964 |
| TKCVH_Diary2026_C28VN_P2.mp3 | da165fb108e0666e2f4683aa6f1aa27b469f29c1eca21bb3b6a2cb6eacab928d |
| TKCVH_Diary2026_C28VN_P2.mp3.sig | f4db48e74d001848aab7874a40398f471f2f95b83772bf8349f0b2e3f0aff9af |
| TKCVH_Diary2026_C28VN_P2.txt | b3bdd0d97211d6d915764a5757f007a73460c916938791354a1e34bee037d80c |
| TKCVH_Diary2026_C28VN_P2.txt.sig | 664a57889768cf5c5a65f5828ec96d057a56bb363ce1621a54e8c9910cebd814 |
| TKCVH_Diary2026_C28VN_P3.mp3 | c185c5d12a073490cea55c943410cbc22df822ee4030b27ec7773939702cbac4 |
| TKCVH_Diary2026_C28VN_P3.mp3.sig | 7eda212567c56b8d36c283fd1fccbe02e2ff9d70ea73d6423596b64ba8fcfa2e |
| TKCVH_Diary2026_C28VN_P3.txt | 0d6b106ec5a06638403049869f8696039d65a450804bff438bd7274496180cd2 |
| TKCVH_Diary2026_C28VN_P3.txt.sig | 56abcb2fa7498605959f7c606505fb2919b4d36b03a1264bfacbef4738b42063 |
| TKCVH_Diary2026_C28VN_P4.mp3 | ff844458c38038a314aae579f2adc11707f5be06ac57921a559e89b673ef2a45 |
| TKCVH_Diary2026_C28VN_P4.mp3.sig | 9014ea1c8289c0ffd409d6b4e71fcf92998c324b82aad858f4c7d92dd76bdfd8 |
| TKCVH_Diary2026_C28VN_P4.txt | 7a5ea0d1079fcb9807c91c5f5392f1e4f26560a64316ba2f9c4cc20786f4734e |
| TKCVH_Diary2026_C28VN_P4.txt.sig | a742e3077260f3c07645094a8f0c717c5785cc7d1cb180cfabce39b1cbdb89ea |
| TKCVH_Diary2026_C28VN_P5.mp3 | 2d357a58f90c7173eb38e1166618b4a0314872dc7509a3b2bd562e76d9a47e51 |
| TKCVH_Diary2026_C28VN_P5.mp3.sig | c8aa84a6bd7b9a9e1f4df3b713f9f91b8ac134d7f8f02c1895ac4dabb3a4a709 |
| TKCVH_Diary2026_C28VN_P5.txt | e82b1f946c3a8745e9fdd4426ed00db6f4a94036c6f2d22e85ba6c1d87629628 |
| TKCVH_Diary2026_C28VN_P5.txt.sig | 86903d47a57881919b4cbe66b950763f07a9470b7870a161604ddcc176282843 |
| TKCVH_Diary2026_C28VN_P6.mp3 | 82850aae30e3fdad7e21b1d85c583c3d88c173cf6d2526dba1e141b289629177 |
| TKCVH_Diary2026_C28VN_P6.mp3.sig | e7d1fcc623897ec872986fa248a1c9b1737b27a1196c0b0c7ce4c45071d6d17e |
| TKCVH_Diary2026_C28VN_P6.txt | e30278b4d31b884f7bc0069fa55c47f59b62a48752054b73d7691e57f019ebf7 |
| TKCVH_Diary2026_C28VN_P6.txt.sig | 626e1b1eadde801eea35e0b3c01dee32e1dc6dede3f42aed240ea12560a8d4c2 |
| TKCVH_Diary2026_C28VN_P7.mp3 | 5f3a65df2b8f92d80019d43b5bb1cff0e29f2ea5dbc68000d1569497e5026dc2 |
| TKCVH_Diary2026_C28VN_P7.mp3.sig | 18504c3d58efb6ff0e229b8b6a30472a9177c5e33c6f1340a647bce539af8e13 |
| TKCVH_Diary2026_C28VN_P7.txt | e980234c477aa2b094f3ff9e20fdec65dd2294a01cd60df8392922e9c4f3dd6b |
| TKCVH_Diary2026_C28VN_P7.txt.sig | ec5d68db6e294a1cabb39eeb218c5b361cb95e4a33e903b2f15e6a99d26db79a |
| TKCVH_Diary2026_C28VN_P8.mp3 | eb54c8f8bc1be5235c54c181066ab2da9b648fb25b4f2180e85200dc227b0bf9 |
| TKCVH_Diary2026_C28VN_P8.mp3.sig | 5880b9365b9d2b5b05284d612082ffe183792bee9faaa2ad6404e32130cd58f5 |
| TKCVH_Diary2026_C28VN_P8.txt | 48a97d731ec87a99f4aaaaf86ddc04cbdc5a57882a46fabc0b0bde925b4b1c70 |
| TKCVH_Diary2026_C28VN_P8.txt.sig | de52cb8e6568bbe885dc01cd1fd19b2e571d763944eee344684cab6b44681ea2 |
| TKCVH_Diary2026_C28VN_Sample.mp3 | 1abf2d455ed5120115dd912da31556f3e438f1cb03077d2dd3e348a522a0fa8b |
| TKCVH_Diary2026_C28VN_Sample.mp3.sig | 2ccb8465ff49daec269cd03b2af0da8b7b37a938b60c64ec640802631827a8ba |
| Update_Audiobook_C28_Metadata.sh | 0679708d81668704fd48bea9b1e7da86a3fc80f293b35760f66aa6ebea6456e3 |
| Update_Audiobook_C28_Metadata.sh.sig | 3f177440bb0fdf41bf31857d9ff813df882a600c76a1c7dfb99a40635f0509b6 |
