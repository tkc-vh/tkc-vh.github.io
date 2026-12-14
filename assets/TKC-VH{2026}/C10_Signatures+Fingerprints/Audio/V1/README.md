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
| **Effective Date** | December 14, 2026 |
| **Signing Date** | December 14, 2026 |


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
| Cat_phan_Cuoi | cdf9408ff08e7517cb541a8ea70f133db01839ac6b238dd72eb67ee05ae37910 |
| Cat_phan_Cuoi.sig | 659f5e86c82fb3b0fcc4e00ad348f15e7f4eb9a74d2bf810109ddcfaec3076fa |
| Cover_TKCVH_Audio_2026_96.jpg | 9c35cc8dfe72fadbbeef64f38328586b27a7a3cc01e8f378fd76e740b910fd81 |
| Cover_TKCVH_Audio_2026_96.jpg.sig | 7762719cf3ed4c9ad0955b8c1e93d273015a0731b83c29d3c4cf5dbfb5b6c130 |
| Cover_TKCVH_Audio_C10-2026_3000.jpg | 2c34649f9e61b1929127ce8cf29ca16bbb029f3f5a7f3776ff9f47012abc3206 |
| Cover_TKCVH_Audio_C10-2026_3000.jpg.sig | 49f171d7d5596e56fee7a5fecb941f3507499ab1dda48497b8d82b2eef9934e9 |
| TKCVH_Diary2026_C10VN_000_Sample.mp3 | 0c17c0230a2359d0da524a58ef4699f4f4bd50e7ccf180ee01f256ae71af604d |
| TKCVH_Diary2026_C10VN_000_Sample.mp3.sig | 7d9d0b49d10bd7ea7b033867100e1f622f6bff0104febb9c83b3e8f820b10197 |
| TKCVH_Diary2026_C10VN_A00_Opening.mp3 | b1aa248c7faf5970041c566e33b1cb48b52034ed8df0ac298b34f2232e14d7ca |
| TKCVH_Diary2026_C10VN_A00_Opening.mp3.sig | 9cbc902b6137680f67cb61be78dc67534e3f797aeadac524041514d0604ec82d |
| TKCVH_Diary2026_C10VN_A00_Opening.txt | b547dd006d485dffc7850959fab17c50dd6339714d127351bfd73448a8153309 |
| TKCVH_Diary2026_C10VN_A00_Opening.txt.sig | 233be3f60fc4de9b154f8aa67e2c70072de4e2576319815a5703852ab9df0b90 |
| TKCVH_Diary2026_C10VN_P1.mp3 | 382abcd2cde0718658c7c2e024338724f3bcf34ca1ce48adf052fd19325266e6 |
| TKCVH_Diary2026_C10VN_P1.mp3.sig | f932954781c91f7403ea4c8faeb82e8c6f1a9801862c6faf32faec1d6d02f9af |
| TKCVH_Diary2026_C10VN_P1.txt | 75734282494b17b815d5a5de191d1a1a6292ea4434c93ca618bc902f39045fe8 |
| TKCVH_Diary2026_C10VN_P1.txt.sig | 2fa79728377a5264bd498d84eb07196ef0005b88b372d451651ee309fea4474e |
| TKCVH_Diary2026_C10VN_P2.mp3 | 911e11792692a7de7e0738ef2a631256a24f629dbc45b04ba5c5ae2d0a609154 |
| TKCVH_Diary2026_C10VN_P2.mp3.sig | de8d2e9c69afa4d565e1a1917747be9334a705c0d6fc5b7db8427b7048b55774 |
| TKCVH_Diary2026_C10VN_P2.txt | ee2c2bdb440f9cf7c287dceaeb55d96a41ec5a0d4333f232cc97465b468384b5 |
| TKCVH_Diary2026_C10VN_P2.txt.sig | c3cdff6f665055282da0cee3201dbaf77d650bd0b93f9b99777cd9974a63e0f6 |
| TKCVH_Diary2026_C10VN_P3.mp3 | 15fd56ccab8b15a0901ace68a6430c9ff1e41533669d65136243205c92075f18 |
| TKCVH_Diary2026_C10VN_P3.mp3.sig | 31905af8729c6eadecf59733f8ccf75ee1a4dc9a060ec819889eb0556a761c4a |
| TKCVH_Diary2026_C10VN_P3.txt | ebefe71074f6d7bc2c30197e117dd96face1aebe47b4d14ea7883714fba456f0 |
| TKCVH_Diary2026_C10VN_P3.txt.sig | e41de123b2063c165017521547ea1cf4f40c89eca9ffaff9a8320e1a11ef5f49 |
| TKCVH_Diary2026_C10VN_P4.mp3 | 6af4a39cdaf009f2c77647f3e2c03a44c7661952dd2c5a01791cfcac30213754 |
| TKCVH_Diary2026_C10VN_P4.mp3.sig | bd3250e916659a48b40d92bc6046f11382ff80b073c421d0b8cf0ac7e36ec073 |
| TKCVH_Diary2026_C10VN_P4.txt | f3605ed00ccf54d2d97415dff2e07bb12aab03d2591c7235f4d083572f7fcc65 |
| TKCVH_Diary2026_C10VN_P4.txt.sig | 04c7a22a29c7dc718b6930572038ecdf346469dcb5406e001f33a688ef584ae0 |
| TKCVH_Diary2026_C10VN_P5.mp3 | cd905d5c75e978548e46cd3f183b77425c57d0bb9766c44c23f161eacfff7808 |
| TKCVH_Diary2026_C10VN_P5.mp3.sig | 8026895d22449127b8ccee58437c8bc9a7269d23816dce1defba594b0e9a8be3 |
| TKCVH_Diary2026_C10VN_P5.txt | 67f37ad114c4bdb3173a0f26d75cebc3f4d1d31496c7c70981da4c333a29c390 |
| TKCVH_Diary2026_C10VN_P5.txt.sig | a42b02addd4dcfa8ca8897d826a72a3bb9b1ad33b9bba7405fb794b2bbc8b3ba |
| TKCVH_Diary2026_C10VN_P6.mp3 | e190b3d02e4db35d008deb7559c246a6846b2cb918474b90ca80a5f8b9188860 |
| TKCVH_Diary2026_C10VN_P6.mp3.sig | 152e478d4926c82baaa547ff225cb2e1ceeb935ae2db53dfd6f1efb781cc4f2e |
| TKCVH_Diary2026_C10VN_P6.txt | a08440564a233cf8c546b17ace63cf145a7d921cc8d9aaba5fbea79b8c396946 |
| TKCVH_Diary2026_C10VN_P6.txt.sig | 644ce8bde338ac01fdd83110ebff3f921bf2e7175e4f5f50291f7dd300d4e7dd |
| TKCVH_Diary2026_C10VN_P7.mp3 | 0ff211f495393032988e0a8c7594fc08dbe7b49db88a7c905804a6931e6ea1c8 |
| TKCVH_Diary2026_C10VN_P7.mp3.sig | 498d27544004caa6e7c8c9375a5cdfde2fd9652c2e3b027cc0b6bb542dfe12e7 |
| TKCVH_Diary2026_C10VN_P7.txt | 42ddfd9ff2278f3456aaab13145495a661acf29e5cfadbaa52fd7efb8f541921 |
| TKCVH_Diary2026_C10VN_P7.txt.sig | edcc7929897e5b5cf66a92b5ae7e7aea11fb5d2806a3185110cb2039ebd4fbf9 |
| TKCVH_Diary2026_C10VN_P8.mp3 | f4010b10cd8fcba94bd3fa003e24c0a7516057bab204c0b586148aa33833e194 |
| TKCVH_Diary2026_C10VN_P8.mp3.sig | 58f02336b63470aeafcfccb21cd3f9e24c12850382a1088280cb6af66b8782fa |
| TKCVH_Diary2026_C10VN_P8.txt | 431771529339cf7212bf9a4378411e2a244f0b8e3b17c4774ca6f639380808e7 |
| TKCVH_Diary2026_C10VN_P8.txt.sig | 56f26bf107a3cdc240d6d8ac8ab6a61ba3a6f5520db207690c42a74c1a2701e6 |
| TKCVH_Diary2026_C10VN.py | 8bf3e9dd8ad74a1cf8a214edcf60d5f9841dccf5d4ee506cbdd573c342a7e9ed |
| TKCVH_Diary2026_C10VN.py.sig | d437ba203ccc07d44ecfc1d45f66e3c0c6fb698db16736401d78fb39c2b07f0b |
| TKCVH_Diary2026_C10VN_Z08_Closing.txt | 0b7a812f35319cb974fe7af675880c70d4116dbbec8b6ea8e4aa0868c1f6235d |
| TKCVH_Diary2026_C10VN_Z08_Closing.txt.sig | baf80fd50de76edbb648503b24bd87508e35cafb93d501bd2970742f02a45aa4 |
| TKCVH_Diary2026_C10VN_Z09_Closing.mp3 | 706b92fe2c641d2cf718cd54993c19c34081c6f31643c4fc10d48c4cd2e45521 |
| TKCVH_Diary2026_C10VN_Z09_Closing.mp3.sig | 667dffec1a10af0b935b2f604559c0edb5083dc297ebd28f00f35383bc8b8827 |
