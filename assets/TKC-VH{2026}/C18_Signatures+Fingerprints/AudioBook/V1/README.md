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
| Cover_Nhat_Ky_TKC_VH_C18_2026_3000.png | 3c0c0434f6b055f7dbaa66f71380f1f717edd6c8f5e437480ae68caeaa413601 |
| Cover_Nhat_Ky_TKC_VH_C18_2026_3000.png.sig | dfbd302c2d8e38a5687178f9a2885130638297658cc98a6f00095f82924ba4e0 |
| Cover_Nhat_Ky_TKC_VH_C18_2026_999.jpg | 116fef3329a5d454a22fe66e5fc958e11cd580b0059e010b22e02ed02474c012 |
| Cover_Nhat_Ky_TKC_VH_C18_2026_999.jpg.sig | 01ca201eb7ceefc866e891b91926db90dc0f91c658c88e728e169c02700f316d |
| TKCVH_Diary2026_C18VN_P1.mp3 | e0c25fd5501c4517ede9a84fb8a4da76a69d5087fe37a9e34b0407ea008806c5 |
| TKCVH_Diary2026_C18VN_P1.mp3.sig | f8c70403c9007b8efc9884af50756312da0bc60a5bff15cb14db58c81ec68edf |
| TKCVH_Diary2026_C18VN_P1.txt | 4f9ac9ed895ded13f554351304879942518652b35c453fb7e723cd6d393f0ae4 |
| TKCVH_Diary2026_C18VN_P1.txt.sig | 653acaf14e20f3a7a0d589774c87d80e865a8a339252c48c647bc5eaa71fd970 |
| TKCVH_Diary2026_C18VN_P2.mp3 | 032264a68831f96accc53f0581124738b7bdce0550908e18a4159c08bc804b21 |
| TKCVH_Diary2026_C18VN_P2.mp3.sig | 6740f45372244078be05aadb5aba103d5fea4f6c7b194c528d0ce979f06d3930 |
| TKCVH_Diary2026_C18VN_P2.txt | edded78274b975520b3bb47f09162f4785fdf5b2f58bef4db5b0042e5b9640cd |
| TKCVH_Diary2026_C18VN_P2.txt.sig | 454162e4635ecb832c3798c0591cd0fba9299ba02f8f8cc502c4ecea45a3b1ec |
| TKCVH_Diary2026_C18VN_P3.mp3 | a3fdf3e6a3e1c91a6e03438cc0b00c4834c2af528c853f7cef03c7630db1dc17 |
| TKCVH_Diary2026_C18VN_P3.mp3.sig | d69277aa27ceaefd5cf7260fdb1fef6c7d031cda4e916b6019f7d2dfff9d704a |
| TKCVH_Diary2026_C18VN_P3.txt | 0247e3929659a8941c3413f62909193936067489ff526b21a383cd35bf6beead |
| TKCVH_Diary2026_C18VN_P3.txt.sig | 963d4d7d797b0444d2b86ec5443a7de275756d1a87db63cf5f3294289f2f3771 |
| TKCVH_Diary2026_C18VN_P4.mp3 | 087ccef1e947de9e28cf24069ae6cdc6fe419ec6b1dafe4e2e4b721fc3367d2f |
| TKCVH_Diary2026_C18VN_P4.mp3.sig | 99fc91e6d9798bba90c0909f429a1ce641b1e6c3ee463b8f440913b67dafb223 |
| TKCVH_Diary2026_C18VN_P4.txt | ab56242cd2d68846d6f0510895934aa79f94ddcbb6a58bbe7d2116f757958510 |
| TKCVH_Diary2026_C18VN_P4.txt.sig | 5c01e9fbf04b37dc121d7a31d2f5af416171677dd7680b5acc310d30ac7cc57e |
| TKCVH_Diary2026_C18VN_P5.mp3 | 451d667588f6ef30ab46ff7d4ee1aaa630ff5bb65ba6903fc8eeda71bdcfcfd9 |
| TKCVH_Diary2026_C18VN_P5.mp3.sig | d284694bb2d8d429252a5a99224795d8dcd35671ef11c6de8c64b213dd7fe459 |
| TKCVH_Diary2026_C18VN_P5.txt | 51bb96b0b525d0945dfa84d05ddd1f1ee7440d1c542aeeb04c6d109c1a0b50ab |
| TKCVH_Diary2026_C18VN_P5.txt.sig | f54819c8dd53fa05426634998a5d015a9a5dad5d00ce9730dc83f5b74cd38ed7 |
| TKCVH_Diary2026_C18VN_P6.mp3 | a193886f124494e115f42b8b38b66351bf5d2692bf9cb53ffbaf1bc172f2c970 |
| TKCVH_Diary2026_C18VN_P6.mp3.sig | 116cde029207d1a5f12f4d3547ef4bf9ac3f6973fb1f5762ce578f71711708ed |
| TKCVH_Diary2026_C18VN_P6.txt | 6e23c42e6042adbf5338197c71874d62931a2eedbce702c87e24c611f5f5dade |
| TKCVH_Diary2026_C18VN_P6.txt.sig | 9e7cd6bf8b53d360feb1dd7e7d0224bc52a1691ba17b82419ea037e0120b2c45 |
| TKCVH_Diary2026_C18VN_P7.mp3 | 5f5773744058289c692032d2adecf168df5382962a378e9023e599925e9787ab |
| TKCVH_Diary2026_C18VN_P7.mp3.sig | 79dc67f0800155fd02bd5c46612d70ad212ffe7df73f20783176234c8c122737 |
| TKCVH_Diary2026_C18VN_P7.txt | eb81401491e9815de4cb55b4e22acb9d5446daf168c6af3d556b0348845af8d3 |
| TKCVH_Diary2026_C18VN_P7.txt.sig | e576aec49da15179644c3c0ffe6a99c1f74ab4d2aba7023920174bd7ba05e59b |
| TKCVH_Diary2026_C18VN_P8.mp3 | 2c15601af0d38b55342629be03c34074f50e9ccb66040bea61201b5bff094a83 |
| TKCVH_Diary2026_C18VN_P8.mp3.sig | e66cf7dcc1d9502bb96039625c947f732346d3fc87af3ddf4d48f38fdd98fe40 |
| TKCVH_Diary2026_C18VN_P8.txt | 20383269fe86822e9af741c3f1cb09e99077f8e968316baad164e7fb8b00b06e |
| TKCVH_Diary2026_C18VN_P8.txt.sig | 53dd27f4693c5b8099cc5060653548440a39a542dfc10beea798449662dbab15 |
| TKCVH_Diary2026_C18VN_Sample.mp3 | fc6771feb0315858a302320d5d36331369ee21c13ca331c4bdc4d12ace878353 |
| TKCVH_Diary2026_C18VN_Sample.mp3.sig | dd5a8f20b75ce8f24d4bc26adb1be75b973d17f6c05126099eda9613ea2a6c45 |
| Update_Audiobook_C16_Metadata.sh | 184e792a59d9a6d7a6abdc21b542645c1534e0da6280f1dc96ea7273878bb86c |
| Update_Audiobook_C16_Metadata.sh.sig | 9dd72ec0ba5b5200c493acf9b4643d3236315385c991afa9221e4a990e69f876 |
