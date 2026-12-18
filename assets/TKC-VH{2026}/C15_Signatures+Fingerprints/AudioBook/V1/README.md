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
| **Effective Date** | December 18, 2026 |
| **Signing Date** | December 18, 2026 |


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
| Audiobook_C15_TKC-VH_3000.jpg | 08d8055b8021b6dd9e4443451eb4edc3f25e362188b44b15123532d399687494 |
| Audiobook_C15_TKC-VH_3000.jpg.sig | fc8d6b598b94031f839da70c930791f951711e8293089843995160bc674102a6 |
| Audiobook_C15_TKC-VH_999.jpg | 0e221eb9813b9302f53dee37143801b2eb934a23b90022145dd88822762dd3ea |
| Audiobook_C15_TKC-VH_999.jpg.sig | 66488807ba8ad68f0771739d2f47d0f020adc8b0ba26f0c9eaf9da98531165fb |
| TKCVH_Diary2026_C15VN_000_Sample.mp3 | 14c6fa86de1967ca1454bbcc175c4f4813672a3a220104a465dfcee039fd9a0c |
| TKCVH_Diary2026_C15VN_000_Sample.mp3.sig | 600d5f5222f87af48c0838d93dbd381cfaa05b9a9a9d3a5b436ef22ea08353d6 |
| TKCVH_Diary2026_C15VN_P1.mp3 | 3beca2abb86110952ecb4c9ad8e8ab99f17353b287380c7b9d47c757aa03b5ac |
| TKCVH_Diary2026_C15VN_P1.mp3.sig | 31b73656c7e71eada7247ea6fae66c989a547020107415fda1046086b1ded9e7 |
| TKCVH_Diary2026_C15VN_P1.txt | a9df4b5ee4663ffbfc7b12f0726e21c8884a3743b80c3b752861ebce99a8fb26 |
| TKCVH_Diary2026_C15VN_P1.txt.sig | 2c000e4e49382ce31a8605ccf34a11f9af2db6c5a1768c77f712b1a2ff0c76c7 |
| TKCVH_Diary2026_C15VN_P2.mp3 | 5abc14430acd4b232bab4d02dbb0de09811f4dc8f6489acac0d19ee2ae11a20f |
| TKCVH_Diary2026_C15VN_P2.mp3.sig | 08a7978e7c654a5af1fafb7845a7cfd7e0c5af4ceb5b4857f9c7b6ddaa04f964 |
| TKCVH_Diary2026_C15VN_P2.txt | 380c7a5461d07ba0f3b016954893547bbd264538b831e4d785cfa9c0a8385719 |
| TKCVH_Diary2026_C15VN_P2.txt.sig | d316d6ef560597a64206815cedd22e42032e793b62bebc3e56b9d59aeecb061a |
| TKCVH_Diary2026_C15VN_P3.mp3 | be0b425b5931803c8a03e63d6f7a6d94a928f8da6d4e4c1c18178a3468161fea |
| TKCVH_Diary2026_C15VN_P3.mp3.sig | cde985ff5e851eb779b47219fdf1c35daac6a7e102a1512881a47d066f2298d2 |
| TKCVH_Diary2026_C15VN_P3.txt | 0e232ef24fdc60caf5e7bacd33b472f19402e723d576e030e618d85eb0ea0c88 |
| TKCVH_Diary2026_C15VN_P3.txt.sig | 71042b346c72e4df823680bb1043d065a64d2df204f7e3d88c980eda8d44fa2d |
| TKCVH_Diary2026_C15VN_P4.mp3 | 30d4eb965f77f19a8b71d7528eebfafbb498925ba4f683f106136147aa20e546 |
| TKCVH_Diary2026_C15VN_P4.mp3.sig | 5268844849402b65913146812f3f33dccf49400781bf14c68840cd2be4d5265b |
| TKCVH_Diary2026_C15VN_P4.txt | 472088d006c7ce8d4bcafbd677bbe33328f3e88a9af3f3af3e009e49dc807b0b |
| TKCVH_Diary2026_C15VN_P4.txt.sig | dddcfcdee6395a614020eabfbf4f01086844d7b930c49dbf83bb8b41ee0f67c6 |
| TKCVH_Diary2026_C15VN_P5.mp3 | 4c0596d21f7b7e401b815c08d4de3d2cb548b1b0d6c61f353c51e566f4a930a2 |
| TKCVH_Diary2026_C15VN_P5.mp3.sig | cfad5de53b319e9bc9728be479ac37bc7574807c82f4d7f5139cb3430558c4cb |
| TKCVH_Diary2026_C15VN_P5.txt | 4279dac96501ab5f63557e3846ef24eb7ebedba41edbd52b49b4e5bb6db139a8 |
| TKCVH_Diary2026_C15VN_P5.txt.sig | 2337fa261f103594590b18e7686c3aedeb9edca16d783f2bf6f4c2eb611c4a16 |
| TKCVH_Diary2026_C15VN_P6.mp3 | 5b9093072151f6e17f61153caa735ec63f6495a562f93f339bdfe1cc90b0a0e1 |
| TKCVH_Diary2026_C15VN_P6.mp3.sig | 8a0172f596bc57371edeacae69ddcd97f3fb1b1aaae63f2222023974ca6bc16e |
| TKCVH_Diary2026_C15VN_P6.txt | dea210c9bef7970b2a0b32236614dc5c5677cd1bd21fced32eac04ed29269321 |
| TKCVH_Diary2026_C15VN_P6.txt.sig | 5067e267eecedd269c24dd469bb46e0aee1791b827a70fada96d9aeb43550f19 |
| TKCVH_Diary2026_C15VN_P7.mp3 | fc5f07535971440e185783e13325006d6d60de402947532af98ab97b3ad8358e |
| TKCVH_Diary2026_C15VN_P7.mp3.sig | 3d71d1cba35c47a2c7e8c826c889876f0d55e14bfe726c12fee1a6d28c303592 |
| TKCVH_Diary2026_C15VN_P7.txt | 2036a25dd74c331b9efcbe62b9bb2f45d2301b6aeed68bc2856e9639e0e272f9 |
| TKCVH_Diary2026_C15VN_P7.txt.sig | 9a6cc8f76fab2a0641a2066e97e47b0a442b60603d259ffad06b2ff418bd89a7 |
| TKCVH_Diary2026_C15VN_P8.mp3 | 9ca800037a3e7722e95913d235f2100558965e1cc722f9c1b568aaef6dba4ebb |
| TKCVH_Diary2026_C15VN_P8.mp3.sig | cbc94fc30dd8b21f4db16ecbe74c8442d873cab0a468a32011c74c48285ca160 |
