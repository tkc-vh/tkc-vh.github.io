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
| **Effective Date** | December 11, 2026 |
| **Signing Date** | December 11, 2026 |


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
| C03-2026-AUDIO-COVER_3200.jpg | 452d733ef2be63aa6b785cd0be520cf775a46d74d303c9558f39afa79f725252 |
| C03-2026-AUDIO-COVER_3200.jpg.sig | 3ae3f0ed303c0e0acbf538737505a02cdc873079834704abde84441fd3f07583 |
| C03-2026-AUDIO-COVER.jpg | 6202b8736c2bbeb7004d3a7025e5fa78fb6585a4f856cb3f3b64190069ab4998 |
| C03-2026-AUDIO-COVER.jpg.sig | 9a895b1e10f2a8911ab6a18446f9f04800a6df6e1716e22fd32540b83339c4b3 |
| TKCVH_Diary2026_C03VN_000_Sample.mp3 | dfa8775ae65765a0a33d5e57867de4805964e7857bf23354509668eccbae2a61 |
| TKCVH_Diary2026_C03VN_000_Sample.mp3.sig | 73f837d7fa61ffa3563b3168a20e78153d25b28eaeed394c370345d2c8ca15f8 |
| TKCVH_Diary2026_C03VN_A00_Opening.mp3 | 17d05423ac623234563a1f1b2a2e21d6b3c87b8e1f7eb373704bffb79f9b0468 |
| TKCVH_Diary2026_C03VN_A00_Opening.mp3.sig | ba5b17e7ef85030a8c6ad96848e3e23b32bdf9faf02056e6fda797a99b71a1e8 |
| TKCVH_Diary2026_C03VN_A00_Opening.txt | 5027396eac7f9be3e97fdf3b57e1c1c411df0095021e1cd56db3b50bbc847bda |
| TKCVH_Diary2026_C03VN_A00_Opening.txt.sig | 60c1e3681f73ac28c39f9463aba7d7c5329cedd028f5a19def8da75d4c2c9e38 |
| TKCVH_Diary2026_C03VN_P1.mp3 | 8a62ab906123d19f9b9ee587541a0e15abeca5730f39c4e7a3578575cbc4bcb3 |
| TKCVH_Diary2026_C03VN_P1.mp3.sig | 33423270b12ad73d04aec4f6d9f90e50cd74951b0c762f819eb3c071b1d7af4c |
| TKCVH_Diary2026_C03VN_P1.txt | 14bf1a73d8f368002f5873ac5587fa109f1a91b2995f6d1226fc873516f66e4d |
| TKCVH_Diary2026_C03VN_P1.txt.sig | 578ce6b77875fbcddcc0372a0f6879648994118668fa0fe87415627c8da3251d |
| TKCVH_Diary2026_C03VN_P2.mp3 | 4e5b6cb367697868d8d99838ad5b4f9b2401f75a3ace006d362971f528735617 |
| TKCVH_Diary2026_C03VN_P2.mp3.sig | bb1f62ef2d8a0a42c8457849764c74a55dae24d1f1de1fbe31d54ee8aaeaf8ba |
| TKCVH_Diary2026_C03VN_P2.txt | ae685f59fcda57102e34ecaa1882bcd2236a095bca22ffe99baf9c1de73e8801 |
| TKCVH_Diary2026_C03VN_P2.txt.sig | b661a3c2e7806939fdcb7a382bc8a685b10da169dd4f9833cc5ce87edbb6cb02 |
| TKCVH_Diary2026_C03VN_P3.mp3 | c4c798f5bc314cc6998a405bf736c90bde31d42ecb4d924de3ad477a1a3e71b7 |
| TKCVH_Diary2026_C03VN_P3.mp3.sig | 9e4ee0f409621be9c1da7ae908b3d66feda3b4aa784f0d685150d792e7798b90 |
| TKCVH_Diary2026_C03VN_P3.txt | c187c90e5e771c68b3daa531b1f1c7d3bfd14e47d9dc2390cf17392a743f1052 |
| TKCVH_Diary2026_C03VN_P3.txt.sig | 1ec7eeb8b4260ffe984130309c46e5eb5dba0b01505327d8857c595b238e6109 |
| TKCVH_Diary2026_C03VN_P4.mp3 | 3348cf98ff632f08f6751c54a76b196abd4e6aa6d5a7e1494ad98ded516c4a71 |
| TKCVH_Diary2026_C03VN_P4.mp3.sig | 9341560457530424f8c825dc06471911b85d061d4f3962eda53a86f3b158da66 |
| TKCVH_Diary2026_C03VN_P4.txt | 7f7cba0ad2e497ebb29f5de1e1dd9df4cc1091d01e56d0439058e26ba4ee8ba7 |
| TKCVH_Diary2026_C03VN_P4.txt.sig | 613822f309ab4064de630ec9bf863776eb2e43c35d084b247c5ead8297c150f2 |
| TKCVH_Diary2026_C03VN_P5.mp3 | c6b2708c9098486a70ef83368150d7ef888a0fd5b924b611662566798ec63aa4 |
| TKCVH_Diary2026_C03VN_P5.mp3.sig | b344109783b7e43cb7b24a8e5b48eef06ab8ae1580b435a9a948ce73be5b1102 |
| TKCVH_Diary2026_C03VN_P5.txt | 0a9cf718c83843caae5e20faed5f81a2686e5705b97d6fccfeb96127934c75b6 |
| TKCVH_Diary2026_C03VN_P5.txt.sig | 7c2dfda5af4d940a49268445670264cf6aa54f15c7ac1c6b2b2b923db5791257 |
| TKCVH_Diary2026_C03VN_P6.mp3 | 9208fbb41074a810e38ebaf3770fe1855f8a187780872dbb400d9b56d9510c5c |
| TKCVH_Diary2026_C03VN_P6.mp3.sig | 5c8809ffbe8cfaa6d6f1ab022fddc6eba8f8722a04aebd799df9480e683a8ea5 |
| TKCVH_Diary2026_C03VN_P6.txt | 065d159f1380f16591c3a0bb458ffcf9a9974aab1fe5b2fc2bf3026c8121c9e1 |
| TKCVH_Diary2026_C03VN_P6.txt.sig | 812fd63adffb7ffef52ec5340db23f5009f73882bac0d971da537c84d505db6e |
| TKCVH_Diary2026_C03VN_Z08_Closing.mp3 | bc592695e4c7dcd44df1efafedef43a566a580ef4ebde8168a697f1163a53348 |
| TKCVH_Diary2026_C03VN_Z08_Closing.mp3.sig | ddc98deb0897652a7d72c331ee47df1767e49f33d5ccaf30d536547079ceb5f3 |
| TKCVH_Diary2026_C03VN_Z08_Closing.txt | 4962688694ec245aec84b99140a1484a56d6e2f8d87ae8a820af0da3dd0185cd |
| TKCVH_Diary2026_C03VN_Z08_Closing.txt.sig | 5a6eff66c559dff110c0fe5902769d9ccf551bf7f155145839971157cb1e63e3 |
