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
| **Effective Date** | December 10, 2026 |
| **Signing Date** | December 10, 2026 |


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
| bia_audiobook_TKCVH_C02-2026_3200x3200.jpg | 4ecf2a1e3101b83daf95e21daeff4481a510748751f9fe00be522d686b2c6207 |
| bia_audiobook_TKCVH_C02-2026_3200x3200.jpg.sig | cce22b26bf89fef28e6a52062126750447541e0ea5d13c273633ac8bfbd45285 |
| bia_audiobook_TKCVH_C02-2026_3200x3200.png | ebf5caf2f530ad2f41cf85d3b1ad215861e6de90d59e7b477d304638426f28d3 |
| bia_audiobook_TKCVH_C02-2026_3200x3200.png.sig | 7d00257001604f36e14e8f88a5bb762ad462e72fe4e5c5f6d7de5685ab20a02e |
| CoverC02-2026_96.jpg | 7a9524067f1e2a8cd94e9247c0c1dd12e2f8150ecd838d6d99ed65c32ca96b0a |
| CoverC02-2026_96.jpg.sig | c67fb437e8380d101db44d0574575ee252b35eca59bf668669f3954476f5cd32 |
| TKCVHDiary2026_C02VN_00_Sample0436.mp3 | 99a3054b9015f3687e11cd514b7d73c63b77de34fe54e8ed4e5a3ab5fba59baa |
| TKCVHDiary2026_C02VN_00_Sample0436.mp3.sig | e59c4b4915cfe3a22fec9572cf628a79ba87d52ed872c721382b20d78c599b4c |
| TKCVHDiary2026_C02VN_A01_Opening.mp3 | fe05940bb0bc99ce2a214357972a3b2dae24a903ca68e6fbaa73fd018245fd34 |
| TKCVHDiary2026_C02VN_A01_Opening.mp3.sig | d9e47e65d9d880e2773dbf06c8a460df7fa1406f7ba3a8bf0da4133ae903d497 |
| TKCVHDiary2026_C02VN_P1.mp3 | ab3bbe17c1ca69765077cccf2752ce7f3957c693e620ab0d3b7c8842736ea1e2 |
| TKCVHDiary2026_C02VN_P1.mp3.sig | f15231c18a0d11e9cd18a4b9a5853697215193ed845815cbf76288dafa00e2cb |
| TKCVHDiary2026_C02VN_P1.txt | a815b286d4e802aa0d48648d8e7264811893a4286a2d47da1e21e72250e205fe |
| TKCVHDiary2026_C02VN_P1.txt.sig | 69bdbdeee44d81f90fd9f3ea7d2c484b87a209f5ea3a6f3eb92f0d8abaac5565 |
| TKCVHDiary2026_C02VN_P2.mp3 | cafec7c30db9bc916549b8912c586f2c00cfe9447b42774a3cd1535d3729c922 |
| TKCVHDiary2026_C02VN_P2.mp3.sig | 21da164541782849f4080fd900927676a5a515b94e6df4666e8ac9fa7c618779 |
| TKCVHDiary2026_C02VN_P2.txt | ab14207490e808aef12793acd36ebe7417d500af86cbb4c470ab26bab330f053 |
| TKCVHDiary2026_C02VN_P2.txt.sig | 80d71abd5ef854edca1a9d0bbf2e4dd162efe5dd10e8eb065639b5d0e11f0ace |
| TKCVHDiary2026_C02VN_P3.mp3 | f4bcaa87d26405cf82143c1be8262575df54dedf192f0cb07c4707f567d5be2c |
| TKCVHDiary2026_C02VN_P3.mp3.sig | bf8bd122fed557bc4c5ed522662598d8fc9a3fcaa1f51aeec87bd86f264e4393 |
| TKCVHDiary2026_C02VN_P3.txt | 2b1e91338ce6580168ecfb80a1d501c0acd9175de071861339ee073de4463703 |
| TKCVHDiary2026_C02VN_P3.txt.sig | da5a03406ffd53d76c7ad4c340473bfd2a6a2f4de2250c89ff5ee2ddd1d327e8 |
| TKCVHDiary2026_C02VN_P4.mp3 | 39a3b2a4a5103fc0aa235101b98b5aad17e0bbaf2148ca3149a815a12625d56e |
| TKCVHDiary2026_C02VN_P4.mp3.sig | 2530df70b4eb2d412a8067772ee09469cabf1683da3fdcd9c6557f7feba00611 |
| TKCVHDiary2026_C02VN_P4.txt | 6d2ec21801824c1fc9027778091b073504aaa74a844e087165184ea3db394b16 |
| TKCVHDiary2026_C02VN_P4.txt.sig | b76bd5c1fd8338a0da4c1cd8a9e0ce1bdd473ac7d21529791c10b9ea1b201fc9 |
| TKCVHDiary2026_C02VN_P5.mp3 | 4b3c33dd77d28a90813bfa684aa4666003ddd7e7f50036a6995d608a56a1dbce |
| TKCVHDiary2026_C02VN_P5.mp3.sig | 5d92bbcabc5c24ce9b60c18fe87e4e9062f9f5bd5b43a6adef2f7e7b7c99f766 |
| TKCVHDiary2026_C02VN_P5.txt | bb086f273000cdef6f255f29e6246a3e6d81911bd79d0223e03d0a06486cbade |
| TKCVHDiary2026_C02VN_P5.txt.sig | f0d0e08d50396fe6b5f758d704e78401fbe75f31003859387c5584c751d3ffe2 |
| TKCVHDiary2026_C02VN_P6.mp3 | 66ec7ac23eaaaea30b747ee035e3815592e16d6e4d04dd2575d47c83dde29e02 |
| TKCVHDiary2026_C02VN_P6.mp3.sig | 1c93ae951469ee3b0b263bb28106539097a179d1d660ab487a8e6c14fe794e96 |
| TKCVHDiary2026_C02VN_P6.txt | 6fcc1636fc4405d93ed4fb8087805a5f80050b963c2c9366320ba34ad1cf62fa |
| TKCVHDiary2026_C02VN_P6.txt.sig | aa5191984eb506e1dcc9d9cb23b7c00242ca573bdd4514e32ea87098184a6f7a |
| TKCVHDiary2026_C02VN_P7.mp3 | 337bd84a216d7624135de3682e0318a036d717670c087f4c52f2a7b12a9ee947 |
| TKCVHDiary2026_C02VN_P7.mp3.sig | 241962d42acb73a56934094d6405f4bb8080f00f9fb97ee47ab6c19fec305e7e |
| TKCVHDiary2026_C02VN_P7.txt | e2d996b81b21d6f1bdaaaf03749c2bc8aa8d39ba42e01b2e31b4688baee4996c |
| TKCVHDiary2026_C02VN_P7.txt.sig | 986630a45a227b4b377589bd0746978b152754f4eb6d42ff005ee8703608403a |
| TKCVHDiary2026_C02VN_P8.mp3 | fe0f2479562c3c4173de776ca4bd4b70f533139cfd8fa7caf00b2a63d20e9890 |
| TKCVHDiary2026_C02VN_P8.mp3.sig | 2e17ef57d54157eccfce6ec1f44e13de95ebdaa44066011cbd0df211f398cdc0 |
| TKCVHDiary2026_C02VN_P8.txt | 0a68fcb7efe8e0cc05c23bd595eca6ea321fba2913c4e27503164241e9c83587 |
| TKCVHDiary2026_C02VN_P8.txt.sig | 1cc936d5fc6969f62c88d9efa02d6a1c42bef049fd52462068aec0c8ec615d04 |
| TKCVHDiary2026_C02VN.txt | 9b2cc67c360bcb5f962cdc0cc9b5c3e8b4bc1d504dbe5e0b03ac64c908a75d5e |
| TKCVHDiary2026_C02VN.txt.sig | 96bd245bdcd3979079748922c18137a699ff91ca888b9bb6d001c9039141a8f4 |
| TKCVHDiary2026_C02VN_Z09_Closing.mp3 | cac937991560fe0dd484b94fd910159c86437fab75132a0a4619f86cf2f3cc98 |
| TKCVHDiary2026_C02VN_Z09_Closing.mp3.sig | 701a429136abf751e1c100463471c9bab9c4446200dea9f7f712cceadcb754c2 |
