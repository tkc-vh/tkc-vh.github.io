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
| COver_C22_2026_cover_3000.jpg | e3f6eff496dd2295100170a3ce3e9c1e45ab691cad57e33c3945f863b778eacd |
| COver_C22_2026_cover_3000.jpg.sig | 9bccf41b85bad8648ba1aefa1e1588d09d43a21b3a7b8cdeaf2b56f062d1f420 |
| COver_C22_2026_cover_999.jpg | f3b4e9c5fefea4a9d60b3e7e4a28ff9a7e3beb0748b18ad44bfc9835000fba4d |
| COver_C22_2026_cover_999.jpg.sig | c43c4c535bb7a5ddf56d8ad92abf306721a2530accdce0b51ee3a6a07e647cd0 |
| TKCVH_Diary2026_C22VN_P1.mp3 | c05273b76fc0c2f0f1d21fe3b044b916304e7e4e989cf7b11a63d5e00f7ab2f9 |
| TKCVH_Diary2026_C22VN_P1.mp3.sig | 0b797b2794adfa5584ad5e40ca3a0f556e6942a903ede71f3b71dee7cff79ba1 |
| TKCVH_Diary2026_C22VN_P1.txt | d0d7f296596a0583bca53e176ef10259f16e6d9bb69e3158d8987538b0fa17bf |
| TKCVH_Diary2026_C22VN_P1.txt.sig | 0344733cd7a07da0ff59931214fb79d26ba40f9e6dabe4b2969eb52ecc00dbca |
| TKCVH_Diary2026_C22VN_P2.mp3 | b6642e24ba38400ea14345ea0e85af96c196a9392fe608c6c87b1dd87711d56f |
| TKCVH_Diary2026_C22VN_P2.mp3.sig | 8e330a2ab766301d940c53747f83a0a0646f8725f183e5ced114174f034f929c |
| TKCVH_Diary2026_C22VN_P2.txt | e8111770640e34039e226eb5962b24c85701faeb6b806055fb6ee6c44df68bdd |
| TKCVH_Diary2026_C22VN_P2.txt.sig | 5f719b346cc2a0213a3a7a566c97ba498560ba6fb752fea701125f681dfa36fa |
| TKCVH_Diary2026_C22VN_P3.mp3 | cdf40c1488b84ee63eb8a10844c4951b5ddd20ba59b64537336c3efbb438a36c |
| TKCVH_Diary2026_C22VN_P3.mp3.sig | 46639365029b983c1c24fecb37711c7f233e78454b837a851d173d127edbe0b3 |
| TKCVH_Diary2026_C22VN_P3.txt | 29dceaa65a16a8755fa2b8185b30cebf3aa574ff1f034d2d6ead6b09c1728265 |
| TKCVH_Diary2026_C22VN_P3.txt.sig | 3db83d7dfa79b64e9a17bf5e78bb9b6a5489e1df9f6ea44aa4fef5e5b7a59b89 |
| TKCVH_Diary2026_C22VN_P4.mp3 | 7e6e52d73873610cb08eb136809751e20a280ba2d15129a0fbe68862eac5df98 |
| TKCVH_Diary2026_C22VN_P4.mp3.sig | 9ce667324f367b6017a9a9b57afde39b46f96f7356dac23bfffad7ae16156481 |
| TKCVH_Diary2026_C22VN_P4.txt | c04ca202aeb079172f1468b3ee751c5f93d757f1a3ea71e5ef07558cf6f46a29 |
| TKCVH_Diary2026_C22VN_P4.txt.sig | 4244f3516e6c2240a27e3427d8134b18066555f2c3290c363152d9939d81c9bc |
| TKCVH_Diary2026_C22VN_P5.mp3 | 9101cd44e03ca16ca02e5339b2e42631162c0c643ff52c48c9749836d92199c4 |
| TKCVH_Diary2026_C22VN_P5.mp3.sig | cfaec4a999a9dddee24934168e7a31c3d17cd439071cf77b3a7b21ee283a80f8 |
| TKCVH_Diary2026_C22VN_P5.txt | 5aea7c6ef9ea67633e5798bc3fb0f4f129b968b4cfdaf8550993823be2066d03 |
| TKCVH_Diary2026_C22VN_P5.txt.sig | efc0b3fb3ce32b8dc0e84fb64fbac4405ec9e720e7a312752f0b980b848001b1 |
| TKCVH_Diary2026_C22VN_P6.mp3 | 80ed78973ded9e87e971f5fcedabe12ecdc984b21e12570e68261efd70bd86c6 |
| TKCVH_Diary2026_C22VN_P6.mp3.sig | b41d20a908215dc705874113c19238ad0448e2bc0af3a603d135bf8be6307f5d |
| TKCVH_Diary2026_C22VN_P6.txt | 5f66e5c9fe33705e17fc2e9065662b1215a7495d647623b20dd8487d262eb3f2 |
| TKCVH_Diary2026_C22VN_P6.txt.sig | 567926e895f5c28f0ce7ddf60c72c57c6e6865fb779522a3a65f862de4411276 |
| TKCVH_Diary2026_C22VN_P7.mp3 | 135ce3587ed5676681d02b4f182478cef10cfb9ac1f0b6caf8057fd811046db2 |
| TKCVH_Diary2026_C22VN_P7.mp3.sig | 9215a93ec8f16025fa82c1abe9902e9354e122ffad4f875fe63b66f6093115cb |
| TKCVH_Diary2026_C22VN_P7.txt | e5ecc2bbb45a5d0b58d3101d88956620e261dc2d503eaafd0630aab76a1532ef |
| TKCVH_Diary2026_C22VN_P7.txt.sig | 98c2f1d08e0b242b6a4ef3c2a3684864a3394ba7a5bdade6d2e5793359ad4db4 |
| TKCVH_Diary2026_C22VN_P8.mp3 | 8a035cebcfb5ddfefb34a1a7178a76015e637609086d6c6395b12664f02c3ff5 |
| TKCVH_Diary2026_C22VN_P8.mp3.sig | 42c471cd90b0a12b115ae667535b47e7e80f210ab2f8e3a39f23863d5cb47ee7 |
| TKCVH_Diary2026_C22VN_P8.txt | b6a241544ed2ca141538fb0cedecf3da1554523cd1ecf32d718268029a577ee8 |
| TKCVH_Diary2026_C22VN_P8.txt.sig | 2fbaf0f2404269e4c56a18b6cf87340cb0313b57872fa651aeb6d6a759942ebe |
| TKCVH_Diary2026_C22VN_Sample.mp3 | 05d4a55c60803e5b08359599751eae109fb3ff183e02913ed9b518017c047ddb |
| TKCVH_Diary2026_C22VN_Sample.mp3.sig | 06ab1a760d2c45fec49b314de05b325b6b985df363341ac4ed7e705cb5f5091e |
| Update_Audiobook_C16_Metadata.sh | ccddd73604b5aeb7499b00360dd603c18a51a1e1bdf94c8a20671cb27df38128 |
| Update_Audiobook_C16_Metadata.sh.sig | bc15f1f826febb66910d73354cebbf5dd9ad017dde035bd7e3a937d24e1ea539 |
