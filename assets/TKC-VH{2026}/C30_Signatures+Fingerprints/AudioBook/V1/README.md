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
| **Effective Date** | December 26, 2026 |
| **Signing Date** | December 26, 2026 |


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
| cover_TKC_VH_C30_2026_3000.jpg | 30fdf958f334e4b8e5ae19895c5db84468f520ba546f65e4a20e268aa1516559 |
| cover_TKC_VH_C30_2026_3000.jpg.sig | 016fd741108ca8e72dc43ece62f5deb6780319740e5565aab008baf5de1afb88 |
| cover_TKC_VH_C30_2026_999.jpg | 53fad84bfedd7b2c774f414d4320280b27b1795e319b36fa1dea3c09fa1b89aa |
| cover_TKC_VH_C30_2026_999.jpg.sig | a0d440ffbce929bfdf8c1331482a8e686f576c2e663e1ff65874aadfb917f89f |
| TKCVH_Diary2026_C30VN_P1.mp3 | 8c17fb92ca476887b8633ba9effd4540642627b6d1a4bb9b2a5899c897fdba06 |
| TKCVH_Diary2026_C30VN_P1.mp3.sig | 791314e487c9754fc63610a4ecbd3f8c8d7ae27e821151134c10de1b3f01ac09 |
| TKCVH_Diary2026_C30VN_P1.txt | e0df52764afa10877c3c2f02816b572a99f439f4dbf20330ca0b0d8b9afd5756 |
| TKCVH_Diary2026_C30VN_P1.txt.sig | 144c999e01d45648d280c34ccad90e53b1b859403c0c170f77714faa6d83f149 |
| TKCVH_Diary2026_C30VN_P2.mp3 | ca36d528d7b70dab0fb347c43f1d6960fb530f0c2ed67b9cc94ee87c02ba5ee8 |
| TKCVH_Diary2026_C30VN_P2.mp3.sig | 2dd2b5e58e51836d4211c6d24e884c609fc2048f6304a5b7cfe594296abdf143 |
| TKCVH_Diary2026_C30VN_P2.txt | 8f1b2dba3675e8588daf339867d6e8d52888db23b37fb199a11ee39136ccdb64 |
| TKCVH_Diary2026_C30VN_P2.txt.sig | 7250ab61dc8ec16eb5c5fc6ce6f0dd07e63c40037cedcde0b9b6a3abae9408ab |
| TKCVH_Diary2026_C30VN_P3.mp3 | e41abed294d70856ebe6d8bbee9ba7109dffe6d964f185cd4f6db56f31f1f0b8 |
| TKCVH_Diary2026_C30VN_P3.mp3.sig | 0ba03b9628dbd5ca696715166b8f5013c3ce329613c243d51419c7032c2c4d24 |
| TKCVH_Diary2026_C30VN_P3.txt | 7061c7e62e43bd1e1f2f5ac64dda4e40dc9dfe368c5103fec2b1eef858c07cef |
| TKCVH_Diary2026_C30VN_P3.txt.sig | fabeb798901a6099b71d5d2afd606a1d838aeae01aa7c4cae5ef7f2868d47388 |
| TKCVH_Diary2026_C30VN_P4.mp3 | 66de0c074bde46749db9f7c0876c5d0dd4401f0e58a8fffff459076a99091e38 |
| TKCVH_Diary2026_C30VN_P4.mp3.sig | 07a9d85a7ba7958d29de2c242d172b92472363948aed75cf75999b940bc0d672 |
| TKCVH_Diary2026_C30VN_P4.txt | b58f181c51de1fea19215b2fb0662537f57c5bd39d77e8a6d2c68c7f5a27bd80 |
| TKCVH_Diary2026_C30VN_P4.txt.sig | 53faf72f6284afa18da792a067607e0cb26a12a625dea40c25ebdbbbe88f262a |
| TKCVH_Diary2026_C30VN_P5.mp3 | c2a79dc924d39ab581f0bb9e58fe9c0c9492029ee47083c455f437bc8ec704c0 |
| TKCVH_Diary2026_C30VN_P5.mp3.sig | f0f3b66c5162a178245d3239b761e7124e7a86f3aec3c8dc9dd61b3e918ac812 |
| TKCVH_Diary2026_C30VN_P5.txt | 3a3870856a630e4a51579bedbf33636ef02f447d3ce108f1828623c98533b7d8 |
| TKCVH_Diary2026_C30VN_P5.txt.sig | 8d391bdf2c709a9563b78db3aa2d2b35664b4527b1fdddef9fa5643da866ed93 |
| TKCVH_Diary2026_C30VN_P6.mp3 | a7dcf72bb41d085ba0631e5b6a347bcd72e43acf6b3a242d1c7854cd4b9b8521 |
| TKCVH_Diary2026_C30VN_P6.mp3.sig | 9a974cec8631eccb8ec75ce17443b8c5d70c9b42c9a82af024d4929a52962895 |
| TKCVH_Diary2026_C30VN_P6.txt | ab9e9c3daab3258f0fba59c57e371ec47655fa3d877a2d4ead07615ac7dff5a3 |
| TKCVH_Diary2026_C30VN_P6.txt.sig | 154bfcf22108b5433e928eeb47df9b68ffcc67ec49936a21146535f67ab9106a |
| TKCVH_Diary2026_C30VN_P7.mp3 | e4faf01b010c34ee3eceed0d77c73581ae5a057a1a29bb4d5a3a7cf4d32f030a |
| TKCVH_Diary2026_C30VN_P7.mp3.sig | 3bf837165e5c92807d4d4dddf3dad711442bc5910df6a69d093b1e7f531d4fb2 |
| TKCVH_Diary2026_C30VN_P7.txt | 709b18ab15792bb330af7eaa8cba2b014fc307f36c30e90b8fb3e8bc02ec2708 |
| TKCVH_Diary2026_C30VN_P7.txt.sig | a0b6020cc6732afae72d0ad360d88ada889b041faf63ee24955d50ccb5f0b90f |
| TKCVH_Diary2026_C30VN_P8.mp3 | bc4b7a96c1184d337aee3b8b9797d43ba358d0070e59639159de71eb4cdc18dc |
| TKCVH_Diary2026_C30VN_P8.mp3.sig | 7c8110690d5b456fb80e2d4d86ce790ec28f9537df6dce8a6df7133842888382 |
| TKCVH_Diary2026_C30VN_P8.txt | 34edacb241397529a9a81dbda4a460a66330012cab382f310c334881944c2359 |
| TKCVH_Diary2026_C30VN_P8.txt.sig | 4c1b2d637cd2d911a665be6472dd072072f7e3d26c25a190b332465caf8e3b56 |
| TKCVH_Diary2026_C30VN_Sample.mp3 | 5dbae831097e5b06ac37f1860d967a015df6317d3b04894a94dfc971a62baec4 |
| TKCVH_Diary2026_C30VN_Sample.mp3.sig | 7cbd3c81b3d702329f48da2039b3cc840bd75e3208a300971f3370d59bcfb3ab |
