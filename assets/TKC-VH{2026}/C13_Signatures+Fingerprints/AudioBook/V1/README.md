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
| **Effective Date** | December 16, 2026 |
| **Signing Date** | December 16, 2026 |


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
| Audiobook_Cover_TKC-VH_C13_3000.jpg | d9022848ab0c6883e75f1099fcc2bcf6199d84fba018e813974d2081e9b0b269 |
| Audiobook_Cover_TKC-VH_C13_3000.jpg.sig | f285e39ce21aca3ef0eb8d2f5d0eb050cac720ebd0ff05fcdb25a6475bd65fdf |
| Audiobook_Cover_TKC-VH_C13_999.jpg | 1cf7fab7381df8d9b1f056f914b1cc34aca1ccc9fd7ba5fb3565690e8008fb18 |
| Audiobook_Cover_TKC-VH_C13_999.jpg.sig | 7644e9f1eecaf12cdca9b53d37e13f967eeb0944acba3cd01a44e6ad14bb771e |
| TKCVH_Diary2026_C13VN_000_Sample.mp3 | 858427be5bc5541e9ae99f8da22ae762c9ffff8f3a4808ecea4654a9d512d92e |
| TKCVH_Diary2026_C13VN_000_Sample.mp3.sig | e60c6c370d4a01a4b19677098b70f6e64caf076b717421de73e9c95a70d81caa |
| TKCVH_Diary2026_C13VN_P1.mp3 | 652c3680ddbdb22952d9db5ee00b3eb378ef927d677528d04951971bf2b555f3 |
| TKCVH_Diary2026_C13VN_P1.mp3.sig | aa3c3dbb5baa9b9d4a41bd7011c334f50044b889dae53b59c69a0000dea4c21d |
| TKCVH_Diary2026_C13VN_P1.txt | c797e5776d33d060d2c7abe56e92f6f949a5529b4192e4a86136e955ba94196b |
| TKCVH_Diary2026_C13VN_P1.txt.sig | fe179ca6975b97a0433a27463f6ab2d89b81c2cac292dcab3b48f64bc97c2b39 |
| TKCVH_Diary2026_C13VN_P2.mp3 | c62063612afd8cd79e4872ca659b6083e0dcdc41d2b3858fe980a6c731c8c9b4 |
| TKCVH_Diary2026_C13VN_P2.mp3.sig | 10c4b215bec080ea8a9bdb76255458988094faa0936bf5672340f599917f711d |
| TKCVH_Diary2026_C13VN_P2.txt | a31d9f4d46080cd1da2c82775fe7bfbcd89f8d3a50f2a22e8ebb81dd84e81cf5 |
| TKCVH_Diary2026_C13VN_P2.txt.sig | 527ea6810c354e31097f5ee039f926c9e7aa1592a7e26e48fbfc38f5c2804a67 |
| TKCVH_Diary2026_C13VN_P3.mp3 | 1b1670c08d6b8a617416fa6c4e3b89850760d6fba2db4208012860c3ed8cacf9 |
| TKCVH_Diary2026_C13VN_P3.mp3.sig | 095193228182de1f49909bf32153465571e6202b4551d3b6b10a928624d9e9aa |
| TKCVH_Diary2026_C13VN_P3.txt | 4279a6b94e764b5faf9027cb6da063738cebde6779bd94dd96ef40d56301802b |
| TKCVH_Diary2026_C13VN_P3.txt.sig | 15e587d2790d428b80b802a018c8c61e993dd75f899c9a818e85053f8cc01f82 |
| TKCVH_Diary2026_C13VN_P4.mp3 | b1ddfda60535b5022bca6fc4558c526d83d389be3e9c26655f70d272eae32d31 |
| TKCVH_Diary2026_C13VN_P4.mp3.sig | 35c29dbe67878f2e8807b5ebfe4cfbea7e52d390aca65ab26e4bf61cd7a8da26 |
| TKCVH_Diary2026_C13VN_P4.txt | 5a694e1122e7e9c0f55f504c44fe69c2c98bda27bbfbf9f9096ad25668fc4e01 |
| TKCVH_Diary2026_C13VN_P4.txt.sig | 0fc4d46f91bf70f8b602bbe7c2371abdc009dcc192d0b357c5ef49fead1fa235 |
| TKCVH_Diary2026_C13VN_P5.mp3 | b972449a209fdb0efccd7b2aa69931ba76baf8c8427c6150655a408e57a99266 |
| TKCVH_Diary2026_C13VN_P5.mp3.sig | 979cce54b21ce4b6053f8329b8e49b2b87da8061a714e89fd982fe7b7d58abbd |
| TKCVH_Diary2026_C13VN_P5.txt | c0a43e5b9119ead44c98225150d4b2a47cbfc0745f6e6b9321abbdff38be610c |
| TKCVH_Diary2026_C13VN_P5.txt.sig | 91a89a914e9a8100a43466d55a33ac80e27944ce7ea25284bd7929c8f6d4ecd1 |
| TKCVH_Diary2026_C13VN_P6.mp3 | 0d6f421d578ee14aad45599fbaf29ae421b12cc4c1d3cfe7dafdb4756a41b114 |
| TKCVH_Diary2026_C13VN_P6.mp3.sig | 80427ade8320672db0cdb5ad3240033c416ed3e348d43aa0a4f174e436214af0 |
| TKCVH_Diary2026_C13VN_P6.txt | 7036c6679cd96e44d1cb6246793650f04e8242115a92477d3b22623832ea3fb0 |
| TKCVH_Diary2026_C13VN_P6.txt.sig | b23971c2413b14fbfd0bd5d0057136fbfb43e9ec6d8bbc600cad5b7ef7070b1a |
| TKCVH_Diary2026_C13VN_P7.mp3 | 43ba9866ed985171caafc2e2b5847218955b98308b2720ff90ec54231a6eb95d |
| TKCVH_Diary2026_C13VN_P7.mp3.sig | f4db8a00e43afccf10478443af306eb2e06c0b08f3c21be93fb685e249728171 |
| TKCVH_Diary2026_C13VN_P7.txt | 4d88c0e8f127ac9b789344d668f36ce1cfd6d0d577dc1003af65ffb85ee0adbe |
| TKCVH_Diary2026_C13VN_P7.txt.sig | 28b7dca5640941653bdadd7b1541c944363f241115855dffff955ef007d82208 |
| TKCVH_Diary2026_C13VN_P8.mp3 | 14bf70b5d946ccb34a1d17c1def787c07927905198a99503e9d6c6439d6ab88c |
| TKCVH_Diary2026_C13VN_P8.mp3.sig | a919c86971f05114cf43572f1081d3cce5aa409f4ffd845b9e8194e3b27555bc |
| TKCVH_Diary2026_C13VN_P8.txt | cb1bfd8d9437a35a2cefd8e233b0c35d0493b0c6fdc0112c3f5220910a8df630 |
| TKCVH_Diary2026_C13VN_P8.txt.sig | 70b9ce3dd29447d2a0d01806497488803ff4eed5f6937faeadc41f31e6f7c553 |
