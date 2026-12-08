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
| **Effective Date** | December 8, 2026 |
| **Signing Date** | December 8, 2026 |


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
| CoverC012026_2400.jpg | 6c2728d2af04d901e537f680c0030c8d84c2b999f1b8bcbe56be4799a6bda92a |
| CoverC012026_2400.jpg.sig | 5ea0bb2b035d14ef3d05d4ff6afaf8c4967e3c0d3871379844328639e15d61d4 |
| CoverC012026.jpg | 9dd7ea7fe728b3392740e07c9a6c790e701e5f18c6b9675c11fa78fe90f7e295 |
| CoverC012026.jpg.sig | 11dcd2ffd771a34c48f3aac2417bf87a643f7b9e94a10b57c1c35ede2f8d5688 |
| Doi_AnhBia.txt | 5ff3bca4ec8fee074adaa91413a06044ecedccb82f7371ecf049ca07cdbfa58d |
| Doi_AnhBia.txt.sig | 6e40559d0e4bdb05aabc6b507a59a00d5cf1c654c21be22ed873145a42ce7054 |
| MetaData.txt | c867b69769716068da4a541ba823cfade6b93cab1d86161490a48202e7855297 |
| MetaData.txt.sig | 43c819024d16b50ba31c62018b91b20fd0ab21ff90a53140cc8ba00525d83ac0 |
| Mota.txt | dc7a3c9786965e4a5579e970594f012202a75df5cbecf3ce335e4e7b1404abf8 |
| Mota.txt.sig | 9be0a239278149e1de4b98d72270212e018971edaa1fb079e4147bdaaf804476 |
| TKCVHDiary2026_111_PhapLy_VN.mp3 | 6b4aa7780d4fc0250b94375763c7de3523a45301b1274087d03e35c5f6c9ddbc |
| TKCVHDiary2026_111_PhapLy_VN.mp3.sig | ab619d099fab7ba10f4abb2b303818a7815cea46a8e5004950e4b770211ba208 |
| TKCVHDiary2026_C01VN_000_Sample.mp3 | 7310c5e3ddbeae2170ba89af402c5cce6eb2ddacd9b6384190bd54d9b27331e9 |
| TKCVHDiary2026_C01VN_000_Sample.mp3.sig | ac16598363d444c4cc3a980ba2794f84a262276193e5dfd89750c3f92abfd57a |
| TKCVHDiary2026_C01VN_P1.mp3 | 9e9c1cbe33189ab7e616e3fc9254502981ccbebb522907e40c07150dc2d044b0 |
| TKCVHDiary2026_C01VN_P1.mp3.sig | 67b8c4777950019f64e9a87b2cf605fb305249d61cf37a3e14d32df241e46244 |
| TKCVHDiary2026_C01VN_P1.txt | 63e3ee4ee568e36c100fb080188cb8b55a4c895d794ac76dc3bbb355b5075610 |
| TKCVHDiary2026_C01VN_P1.txt.sig | 6c30a966c6ccba56838f798af799c78adfadc03d162b40f868d0e10ac470b177 |
| TKCVHDiary2026_C01VN_P2.mp3 | b92a11d0e04510d44a40d90559367d671d81a6bc382b35fe5f3918606266b6e3 |
| TKCVHDiary2026_C01VN_P2.mp3.sig | ecd9e9049e0f783f17b5b73edeb3be8bdcf767470ea1ac5e6ee02e7bb2df3584 |
| TKCVHDiary2026_C01VN_P2.txt | 5afe1d7f37cee1194b196d77848b9e7f32dd9bdab9eb9e9b647009b08493bd17 |
| TKCVHDiary2026_C01VN_P2.txt.sig | e3264685c0f150bc6f76933a5866c0190df4d8afae1907c719bbf485b5e93a9f |
| TKCVHDiary2026_C01VN_P3.mp3 | 36d858aa2c10e86b52dad8976c159e26b9dd29a709d3d52b17a4fc4af2f5479c |
| TKCVHDiary2026_C01VN_P3.mp3.sig | 93993240ad443e14bc7348f1c1f95cb610af85e7a7d7e43dd5a62de0b6897419 |
| TKCVHDiary2026_C01VN_P3.txt | 12c38cdce6818790fd134ddcc85915e248996ac6951a3a1654369c483bc53bc9 |
| TKCVHDiary2026_C01VN_P3.txt.sig | c5475304944c2377398e1d3ea46df332558173ad83d1a10567153ad3b3ea0f30 |
| TKCVHDiary2026_C01VN_P4.mp3 | fdc0ae0715414ee3d17b6bee706a82822bc485a5254af7f942a87539b94ee4ed |
| TKCVHDiary2026_C01VN_P4.mp3.sig | 72fef54d3abae7712b36c8a7da08a4043e314726b6cc25b399673bf040342c2f |
| TKCVHDiary2026_C01VN_P4.txt | 14642be5aeb59c7f70268a2deebc24c2dc8461495df9d0fdbf1149e855466904 |
| TKCVHDiary2026_C01VN_P4.txt.sig | c989774cac8093c427f61532bfda333b0f4370ef5baed19e0352ed92537b9300 |
| TKCVHDiary2026_C01VN_P5.mp3 | 8721374a27ebccd499c7de2c211df4a90a9afd363d04bc9ec1faa7317f35669e |
| TKCVHDiary2026_C01VN_P5.mp3.sig | f0a7f17c46b5586f7d31e85b50632cb4c83d40122f45f3707633d13146b7ba4a |
| TKCVHDiary2026_C01VN_P5.txt | 62088d08ea72385b36b9a570bcb080f7cf591780d517af8eac01ab7455f07283 |
| TKCVHDiary2026_C01VN_P5.txt.sig | 7c11163f574fab4348f4e38e69d51eb6e021dacafe836ed443f72d5dafb839dc |
| TKCVHDiary2026_C01VN_P6.mp3 | e1e25948aeb4023b2649d3524c8fc044ef9e4f126604fac3dc92dec20af53e29 |
| TKCVHDiary2026_C01VN_P6.mp3.sig | 952c458ac9226a51b698d0363277a04b6cb45aab01710fcabd33bc4469de5e90 |
| TKCVHDiary2026_C01VN_P6.txt | 0bc7850457903ebbd46695d234d07272529a66dc5c04a4d18e684163082d71f1 |
| TKCVHDiary2026_C01VN_P6.txt.sig | e723a7d5eddf5cf600fd2f6144afea7f640f4b5893d5006b2786154f32ccd9da |
| TKCVHDiary2026_C01VN_P7.mp3 | 1fcc8042a495ebcc64b9461f59e92e03cd7d1d42c1b6a0cf1bdbc6557a6ee48a |
| TKCVHDiary2026_C01VN_P7.mp3.sig | dceb0c6afe1902047d179b5bdc68f604ed1e1866850531bda623f0231d736c74 |
| TKCVHDiary2026_C01VN_P7.txt | c38d4adf0caa69408f7b03b6946dfdf158c4082d7452e7570228a92b492c487a |
| TKCVHDiary2026_C01VN_P7.txt.sig | 6dc316e07f0e17fb2a37dcc1b509e03a628f7dfe67279f82b478357e86ee5446 |
| TKCVHDiary2026_C01VN_P8.mp3 | 76b3635f7e7bf5f62571a9ed2456d0f531a6a1f3f44b7b87f732db065c522b74 |
| TKCVHDiary2026_C01VN_P8.mp3.sig | f35e423e154c66d2c95286561d64d61b5c7439c8154282724e9647a1ce6e0352 |
| TKCVHDiary2026_C01VN_P8.txt | 90b7b8e94ad28fb06a307e0a04bfdeec5adc7ee8563286f2b7e431bec23262d7 |
| TKCVHDiary2026_C01VN_P8.txt.sig | c43deba152300ea1878345648e15e3b8e05c0fd7a5cade8c2d758478ad3c3051 |
| TKCVHDiary2026_C01VN.py | b8f215b40f5fd09902aa76e208414420978e3478893ef98ad38b943024452ddd |
| TKCVHDiary2026_C01VN.py.sig | 3d22942e2a6e252cad2e39991c4c1a1a2afd0d5050095c2260c0de13852c098a |
