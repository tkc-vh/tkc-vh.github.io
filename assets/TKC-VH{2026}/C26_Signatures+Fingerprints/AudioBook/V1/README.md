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
| Cover_C26-2026_Cover_3000.jpg | 3e968b4889e7ba2809250b785f3df918f13a7480758bd9ce2cf404f4c76bc2ba |
| Cover_C26-2026_Cover_3000.jpg.sig | eb8a54214f3cc546784e27dee39cf5218b2d71919a5458c7e22ebb35f0614b24 |
| Cover_C26-2026_Cover_999.jpg | b1e7a7dad35cdeffed4bfa6038a6d8b89e3d532b7bfc174da84550dab40ce23c |
| Cover_C26-2026_Cover_999.jpg.sig | 77fdefa7b9dda1c4b1d3e7f8c1062d71b6aad23d8ef8db39209fd5bb418d45f3 |
| TKCVH_Diary2026_C26VN_P1.mp3 | 549a2fdae20546593dfe53b8b9c336a05369db8eb006197a977fc91615b1aefe |
| TKCVH_Diary2026_C26VN_P1.mp3.sig | d50283d5006706e262b3a113fc080311bd8a4fa96508939d5452986497a1b52a |
| TKCVH_Diary2026_C26VN_P1.txt | e6d9cd1e5f1d17103fc86e292d3d4ba8e915bfb45c40953f82bc768e969b7d03 |
| TKCVH_Diary2026_C26VN_P1.txt.sig | 371884801e882487a8fa64cdc6e5333e3f5e061fe65786e0c519f8b92395b1ad |
| TKCVH_Diary2026_C26VN_P2.mp3 | a32240b752b031bff767151ce198144ef3650e349d4a2dae2ff0aee0a01ddd56 |
| TKCVH_Diary2026_C26VN_P2.mp3.sig | 619c313f30a221c370188205878f321bcb9a0eae28610821f936f84cda13fddc |
| TKCVH_Diary2026_C26VN_P2.txt | d32c27f7af9fd8cfd6efb1d5081873e45836cd84be5a5d58f80128724beb9a41 |
| TKCVH_Diary2026_C26VN_P2.txt.sig | 9283a7a8b2cac350167c5433a81fc2e1231041c1e2d07dd61c0c0fbbeacdd803 |
| TKCVH_Diary2026_C26VN_P3.mp3 | fe485386b70f5d4c95ac25b74faff4bf8a4779cc98cb027129ac7507b976b04b |
| TKCVH_Diary2026_C26VN_P3.mp3.sig | ef276ebe3100609abb2c8d09b758c8790175c98cdd099468079d2d4401306028 |
| TKCVH_Diary2026_C26VN_P3.txt | 84d0f4d5d6c94461b9a8c2c01f8cecdcb5e26c39890230b6e0cb98324dd2299c |
| TKCVH_Diary2026_C26VN_P3.txt.sig | 09393f93641b3917c7b36c057ef58a7837dc7a8b53fe40dd537e9c31da1038a1 |
| TKCVH_Diary2026_C26VN_P4.mp3 | ef8df7b6ea61e3aa8354ff56fe770a844de50f241471c25ca9a96859073f5079 |
| TKCVH_Diary2026_C26VN_P4.mp3.sig | 532215d2541cd76573c5d130efe2f53a76a4792e449b5f910a6e527afbac13a0 |
| TKCVH_Diary2026_C26VN_P4.txt | 6bdcabdc6ba8a32bb43312945dba30847382ed52174f8a83bd1d3277ff00be07 |
| TKCVH_Diary2026_C26VN_P4.txt.sig | d51df86153f6637658b9b339d0cd5a7a2a5547af2a8de8ae5809420552616850 |
| TKCVH_Diary2026_C26VN_P5.mp3 | 4e8921ffe1df1f871201430433022f5e8bbf3c09f58e8941849048d27d0b2698 |
| TKCVH_Diary2026_C26VN_P5.mp3.sig | d5d7e39682c36682ce966e76fefd07258feee156d36724ad14dc8a695c67d9af |
| TKCVH_Diary2026_C26VN_P5.txt | 88e8856cda391718bf751d520c826afb1aafc39db6a8af963efd06966aba3bed |
| TKCVH_Diary2026_C26VN_P5.txt.sig | 1c1aa1ec1b93b8a888345fb7e5846d8ebfdcee6ff147ccc9705c1876039a4438 |
| TKCVH_Diary2026_C26VN_P6.mp3 | 761e254109cf2f8760304782f9c8b2af9dc1fcfdc938ec620f52d826844faf65 |
| TKCVH_Diary2026_C26VN_P6.mp3.sig | 56c9d7a7c51f05a0a5bb6354b68327322ca820d4d79fce918588e31d89e2855c |
| TKCVH_Diary2026_C26VN_P6.txt | 3a5a4a8c7f20a33f0d9a5e93f009bc646d19ba1724ec2b85192480ebd6dd73ff |
| TKCVH_Diary2026_C26VN_P6.txt.sig | 12b6b1c91403ca5aa157ccf5eee695918f25c31a5982fe7fea0725b54c93d966 |
| TKCVH_Diary2026_C26VN_P7.mp3 | 2ad48d3f2b286169c8ed77614a526cf62f444b78d77eeb2b34f3462df4a345ee |
| TKCVH_Diary2026_C26VN_P7.mp3.sig | 7a186e91cf032b2fafced4494a6e62ce590513d10963d03df485b8a17ee79574 |
| TKCVH_Diary2026_C26VN_P7.txt | 77c54134fc9792175c3eb1bf797b7866b4bbbe86eed7d785c8b5a2c5bf3135e8 |
| TKCVH_Diary2026_C26VN_P7.txt.sig | 28750af62a105ded657e1ffb30d6f6ff6fd7b6cb8d305103a94545ade5904f4d |
| TKCVH_Diary2026_C26VN_P8.mp3 | b9433cef14edf2e49889c79ae65b53ae50537d706f19a49226d94339402d37fb |
| TKCVH_Diary2026_C26VN_P8.mp3.sig | f81b152342e55306a005f48a433a14bba46a2061f4318dd30fa2c1933265e73d |
| TKCVH_Diary2026_C26VN_P8.txt | 91a87e864a45be71e885baecc7897a9345c9e4b12249820da5e804084d7bfe33 |
| TKCVH_Diary2026_C26VN_P8.txt.sig | 7d1dcc4f1b4d958868918bfe1fd7ace6947938a2afac49759cd0e3c335eb78ec |
| TKCVH_Diary2026_C26VN_Sample.mp3 | 23f23cd014ba9c445c2162f7bb6e8008b2551466fa992472f44ba65c31a7aa6d |
| TKCVH_Diary2026_C26VN_Sample.mp3.sig | 91bda1075b44e559d5a01be82d89618332b2a23be29f5a812622ad55cb4fe401 |
| Update_Audiobook_C26_Metadata.sh | 987f5268d2c314be6c7e2cd7bb62db943ae76c836a5f855e254c11d3b613d9dc |
| Update_Audiobook_C26_Metadata.sh.sig | f0f4e75020acaa2fa85f054dd7f9fec14ce1bc2998b280dbb06f7b531b4a8921 |
