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
| Audiobook_Nhat_Ky_TKCVH_C19_2026_3000x3000.jpg | d030ecee421d9b88fb54b2f030026f799340262fa41cd08a6827a1e60470cfd8 |
| Audiobook_Nhat_Ky_TKCVH_C19_2026_3000x3000.jpg.sig | 4548457f2ecdff8f4212cd29c405e69a40004b0efd1be84dcab8ba5c2ce2b573 |
| Nhat_Ky_TKCVH_C19_2026-999.jpg | 2bb7b0f7d33381bb5d22d14b1171213293fa0718fb06d31222b883a403abfa9a |
| Nhat_Ky_TKCVH_C19_2026-999.jpg.sig | cc1fd626ee8e8e56a71d1c1943ec57e7f5b701c5492814ab393effd7af81dcca |
| TKCVH_Diary2026_C19VN_P1.mp3 | f5b1f4f7f204e432945fc1755b8d0f66bf4885947bd231a9b93d0ca0175a7502 |
| TKCVH_Diary2026_C19VN_P1.mp3.sig | f99a8357597f79a7a28d6d2d184d7541b9de338c95821de03b32093c28f5746e |
| TKCVH_Diary2026_C19VN_P1.txt | c18cbe196bab4d82f0377bc2922790a888d945f6510c127f1de2c41f569b64a9 |
| TKCVH_Diary2026_C19VN_P1.txt.sig | 43065f9bf062d511d6671ea3be1015965bc72ea6a8fb8a032d38965fc11192bb |
| TKCVH_Diary2026_C19VN_P2.mp3 | b9942e07014990eaa470105718857035a9bdd5f599e46e6ffeba310c774a2101 |
| TKCVH_Diary2026_C19VN_P2.mp3.sig | 2f3f56f5f332bfcd3df12100a3af38c8e356619b40e98a4a5f23c3f4ce45b9ec |
| TKCVH_Diary2026_C19VN_P2.txt | 101517d3b869148848f3e9305b86e93b14685d727c47f07a24d155e22c406793 |
| TKCVH_Diary2026_C19VN_P2.txt.sig | 8faeada4155074436a414d6729f230b66ce2d0410599c128827a7174299078a0 |
| TKCVH_Diary2026_C19VN_P3.mp3 | b19391a63314afc0f712cb8856170b7c44ef190c62515a7699f75b69f98037a9 |
| TKCVH_Diary2026_C19VN_P3.mp3.sig | eda5ef05a4341fed429f686ace66adaab8ffb017a98998d69a2eb4b718462749 |
| TKCVH_Diary2026_C19VN_P3.txt | 488739cbc61e071b001de83e1b994bdf0df1c1bf4b7089710ad2f86c4a3f2f30 |
| TKCVH_Diary2026_C19VN_P3.txt.sig | 3a7c1517c6b7b3a42a8a827a7c89d4a89ceb91226b8e9d73a05ce4375783ec0a |
| TKCVH_Diary2026_C19VN_P4.mp3 | 649001883786e4bf77acd75cdd76f4e134f3bd00672582a480d1f91074941b92 |
| TKCVH_Diary2026_C19VN_P4.mp3.sig | 46738f6fd51656da4b3f6fbe9e49886b14011a99528d25824349a002ae5ffb5f |
| TKCVH_Diary2026_C19VN_P4.txt | e94c084bbb355590d9c93c3d9fe41fff3dcd775fc4b46a6a537e871fc59722c3 |
| TKCVH_Diary2026_C19VN_P4.txt.sig | 1c48235251ea732e864c8e642edd756fedd9bb4910980bb291e65166b9a2c973 |
| TKCVH_Diary2026_C19VN_P5.mp3 | 6c763ec9fd4dd3f050aa969453ef44543078f80dc552d542764fd1d3ed2089d9 |
| TKCVH_Diary2026_C19VN_P5.mp3.sig | 6f7567505f90ad0080bbce35b1e75a79d6c25c51191597c729ea0207d0e9cfde |
| TKCVH_Diary2026_C19VN_P5.txt | 6bbdfbd32435b9d10c30c4185beaa435fc39a7a6d1edb61af46103e84b5b4cc9 |
| TKCVH_Diary2026_C19VN_P5.txt.sig | 2b0c549ef47c1f0c9888cdba6901f88b1e1f607b893f2606aa2f3f6b8d6c4d7d |
| TKCVH_Diary2026_C19VN_P6.mp3 | 852b2a889cfca3e9365e2a9f7dd69c5a5787b310151dfa4bfad35beea99da856 |
| TKCVH_Diary2026_C19VN_P6.mp3.sig | cfbfd7a8f358cef8b657c586a798b5aa1bdfcb24d7cf42ddca2c72679f8c5021 |
| TKCVH_Diary2026_C19VN_P6.txt | 7acf0e9427e8f7707f1f7c0f88a0c42e078391a306382b8d6add2842e8d5e5b5 |
| TKCVH_Diary2026_C19VN_P6.txt.sig | 19f727936891f44b9f5f5703b8a6cffdd76ea47abc8996ddaed2e1b1e676604f |
| TKCVH_Diary2026_C19VN_P7.mp3 | 85546c47b8fcbc1eca2a066952afa4fa46ac6eb407550246d33014a0658d3e00 |
| TKCVH_Diary2026_C19VN_P7.mp3.sig | 4dc64bcdf055f3441fac5fac23740dd417a17a5b7c2da54bcb463dd80443a552 |
| TKCVH_Diary2026_C19VN_P7.txt | 6f05eb2504494105a56130d0ee5cb59bfecf5cc206c071d02d8bde0c59609f46 |
| TKCVH_Diary2026_C19VN_P7.txt.sig | f8b90b03549d8a16848a5c6ad3b61a5fa821dd2052163bd44c1b82e4f39145bd |
| TKCVH_Diary2026_C19VN_P8.mp3 | 5159a2b0f5d646cf0c1940dfb8b0aa955a1c08f9aa66cc9e8b622eaefcfe3da2 |
| TKCVH_Diary2026_C19VN_P8.mp3.sig | 35d38b1f5d6d9c2116098a12ae2652f3c20c2eea48c7ca0503828204b99402ff |
| TKCVH_Diary2026_C19VN_P8.txt | 6af75eea08e6421631527bd4a9f08571f2cd2a3c3e05f1fe84c9e8f0489739a1 |
| TKCVH_Diary2026_C19VN_P8.txt.sig | 9b11bd60ea88a5c23a7eec4e4afda68e08e240f86541c00e395a9ac8e49a6e6b |
| TKCVH_Diary2026_C19VN_Sample.mp3 | fe229d048d3a88798686b45b6ee9dc7a6724b8745bf757809833911379f736c2 |
| TKCVH_Diary2026_C19VN_Sample.mp3.sig | 088badb0e85993569a6d07736c3aac59e1394ac730081ac7f731d476147b9869 |
| Update_Audiobook_C16_Metadata.sh | 45287b710d9d4eba904fc979a06e59e5929eb490e42f9d100947946a0e8b06f0 |
| Update_Audiobook_C16_Metadata.sh.sig | f19f6a73aec411d19ef3f0d8fa921b8379e00af40d1f685928298626ce1f6700 |
