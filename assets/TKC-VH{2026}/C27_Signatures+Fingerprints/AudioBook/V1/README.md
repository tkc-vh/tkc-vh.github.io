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
| Cover_C27_2026_3000.jpg | cd85c5cfd3ab582a4d0920b9b75fd979dc8ddd53a0ab8b0eede75f777c191d25 |
| Cover_C27_2026_3000.jpg.sig | bccee8a857e9477dc0c3c81cf353cfa8e4d1d4ff6606a29f79404c308c9a2091 |
| Cover_C27_2026_999.jpg | a75daa2c0c55b5f951c8daea75de270420c9f51768d3e8dc57d877b1a239c88f |
| Cover_C27_2026_999.jpg.sig | a174647460104516969ef9b7bbbd2f89c2dc4286f13dea34f158adb2001a43d2 |
| TKCVH_Audiobook_PhapLy_Supplement_C27-2026_VN.pdf | 91d0cc84018e5ec713e6ff5c5b02289b5b89b30cb3c005c4f261e9c6f11d25a0 |
| TKCVH_Audiobook_PhapLy_Supplement_C27-2026_VN.pdf.sig | ca833545d218f8de81dd6984e3203b2f6ff2fc512403f5f830ca42bbb06adab0 |
| TKCVH_Diary2026_C27VN_P1.mp3 | c24cb269c1b7e6fc2b9d8a81788873fa8a3f827cbc4e63f1c11113a4fd7a8dbb |
| TKCVH_Diary2026_C27VN_P1.mp3.sig | eb26c08b7a6cff6c978e9250e77e04b64b067a35d513c122040bed7a49262d18 |
| TKCVH_Diary2026_C27VN_P1.txt | 8eee90084bdd5db5bff3de5ae36aff22a7700a3a2a0e0809b885ce11c551e002 |
| TKCVH_Diary2026_C27VN_P1.txt.sig | ebb2c4ddfe56e99372a58ef30310c2514e3f7f03aa2ff69d636d8e9de3714b38 |
| TKCVH_Diary2026_C27VN_P2.mp3 | 3bd26d91d88ee16566415180c184735aa8c2dc52a61345b4a6c736095d399127 |
| TKCVH_Diary2026_C27VN_P2.mp3.sig | 7b1a7bf9bb396e2c1e907209101655d65ee0c74de3ced83a8c535ede01d7ac7c |
| TKCVH_Diary2026_C27VN_P2.txt | e91ded81a20ec9fa00725ce2a3802fd6485797e39d5d8d6ca564ae0352a25096 |
| TKCVH_Diary2026_C27VN_P2.txt.sig | 8c852b3f336ac79ed104d13a3a26ef5bc210acdea79266a52d1f0e5455411272 |
| TKCVH_Diary2026_C27VN_P3.mp3 | ed75d6366d247f22eb137e402ee2fe6e7f4eece2e0de6cbde318fe4534c5c68c |
| TKCVH_Diary2026_C27VN_P3.mp3.sig | fca6457fabce65ebae1bb1aea43d9238b9164b47c16c8bf1d822a04ca7002ad9 |
| TKCVH_Diary2026_C27VN_P3.txt | 0f18bde8b848603dfb4126f0b7378d9c0289efb982e97f19ee5aed0ec9275211 |
| TKCVH_Diary2026_C27VN_P3.txt.sig | 4456ed3c062415aa0f91b9d0b907814f64881c3ec530e37ef896852a4164a765 |
| TKCVH_Diary2026_C27VN_P4.mp3 | 277a2b5b99d6cb119525caa7a211e280d4179468dc3e31d0c822723c0c1e34d2 |
| TKCVH_Diary2026_C27VN_P4.mp3.sig | 10d1002e9650ef30b73cb591955af84a94265c2fe21c4ad7fdc2f74db3326a0a |
| TKCVH_Diary2026_C27VN_P4.txt | a67c0363325a71cbac3a89bb12460dac63c2c242859ad68f3494d2764aed68e8 |
| TKCVH_Diary2026_C27VN_P4.txt.sig | 957b1376632b07beba08e65b6745a1eeb2d75cc39b8c33306a56f8afd08101cd |
| TKCVH_Diary2026_C27VN_P5.mp3 | 9f39d1fe51f135d653ab3875be283df4f9bdc6acbce0be95007bc1dc1291e045 |
| TKCVH_Diary2026_C27VN_P5.mp3.sig | 557799ab9b4da3a2a0d6c9782fa73eae00dcb49e4ad215ea920ef0695ef1440a |
| TKCVH_Diary2026_C27VN_P5.txt | 3fee1107f9e67c46fc6eb6d6b058f2913dae3d4f9d7625201f26649f31e18bd6 |
| TKCVH_Diary2026_C27VN_P5.txt.sig | 45d198e173fce34f13ff4db405e3d2ba8a61984d6aba34d4a5d0d479b4cea4fc |
| TKCVH_Diary2026_C27VN_P6.mp3 | 76cdb04b38479535e9667023ebbe9b9ca5731db9e56368caaf6e1b3b4cd914ee |
| TKCVH_Diary2026_C27VN_P6.mp3.sig | 66229c4f4558bb002446a5e3abf2d51c55ec69d746b9b6eae74e8703b7c53fab |
| TKCVH_Diary2026_C27VN_P6.txt | b47c6f0c471dd60e2a85ff23044a88a72c14a7ecde5120a5fe4f80eb35b95034 |
| TKCVH_Diary2026_C27VN_P6.txt.sig | 1b1e826a9f0d984391c72a76fcc50b645b832519f6fd8b47e1c61521d33123b6 |
| TKCVH_Diary2026_C27VN_P7.mp3 | 5f19a0efd0074ddb445a4d70c1afa6b77de7d464f5f167949d9359c1e9874d63 |
| TKCVH_Diary2026_C27VN_P7.mp3.sig | c7d5872d92efb28c4d545f482297b783cf82638f1f143a6cec21a5636d5dadb5 |
| TKCVH_Diary2026_C27VN_P7.txt | b7509aabcf57a846ed55a251d14a5d718a5d0ca91c91c6022f4e4f74d8e17149 |
| TKCVH_Diary2026_C27VN_P7.txt.sig | 453e70558bf78a109e0ce558d69eba0f27447f30174acc069c084a13f25f532d |
| TKCVH_Diary2026_C27VN_P8.mp3 | 54a0a21b2e0cca0851b9ab1c8029a108e288faaaca8edc683d27ab1ed98dbd06 |
| TKCVH_Diary2026_C27VN_P8.mp3.sig | e0304d78e7e289f81da27421202510cfc571a439edc02e91529d9e2cf4ce28ff |
| TKCVH_Diary2026_C27VN_P8.txt | 38f2ae4ff8f8b88988edba7f9d86c828611d7e78285a8d5b0511f28157627035 |
| TKCVH_Diary2026_C27VN_P8.txt.sig | c664a28ab15ed1dc8ab2fea63e290175cf6f8c3e38d439cad6f0ae083de749e2 |
| TKCVH_Diary2026_C27VN_Sample.mp3 | f88a2a27fb52581678c3d2a571d936fd32894014c12a6a74e06cb23b4c8f95d1 |
| TKCVH_Diary2026_C27VN_Sample.mp3.sig | eea51c7e812c935479fde5713357e60b3a2e73fc795ef016ba8ca17d1ea79c82 |
| Update_Audiobook_C24_Metadata.sh | 2324a8ce45a43fa338aa0347d326c44a9731b74d395567dd05327e4bc3a5d3e6 |
| Update_Audiobook_C24_Metadata.sh.sig | 751da5081a3b2034f760f344c7ec9ec3a8252638eb635f2ea28fbd306dc44be1 |
