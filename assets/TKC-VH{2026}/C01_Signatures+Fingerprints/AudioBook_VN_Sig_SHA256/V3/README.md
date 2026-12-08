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
| Cat_phan_Cuoi | b5786f4a982f0fcae283031a1309a649367f428ef4a034be574f7d83d0324381 |
| Cat_phan_Cuoi.sig | 6bfa9817ec08c878472e96f42f4c3da01d190bba315eecf2365ba485dab4e103 |
| CoverC012026_2400.jpg | 6c2728d2af04d901e537f680c0030c8d84c2b999f1b8bcbe56be4799a6bda92a |
| CoverC012026_2400.jpg.sig | 80e28b7153c7fb322c8066eee81957ec5f2ddbfddb33adc548e3f49fb4d10626 |
| CoverC012026.jpg | 9dd7ea7fe728b3392740e07c9a6c790e701e5f18c6b9675c11fa78fe90f7e295 |
| CoverC012026.jpg.sig | a904e4cf240d603564b6dde7a613aa6981d3ea269070898324377efae844ec7d |
| Doi_AnhBia.txt | 5ff3bca4ec8fee074adaa91413a06044ecedccb82f7371ecf049ca07cdbfa58d |
| Doi_AnhBia.txt.sig | f8e9f653ba577b82e060d9afd900c9970af40c6bc19f091338e78710906d6444 |
| MetaData.txt | c867b69769716068da4a541ba823cfade6b93cab1d86161490a48202e7855297 |
| MetaData.txt.sig | 74d33d38ab01868a037ff560a0c6bb46802009f227b850d9b47eb88670f3e15f |
| Mota.txt | dc7a3c9786965e4a5579e970594f012202a75df5cbecf3ce335e4e7b1404abf8 |
| Mota.txt.sig | 76d72711ba3c7fe6e130d512d1804490616b3591d50487fcab44f00aea0cac1b |
| TKCVHDiary2026_C01VN_000_Sample.mp3 | 6f7db238b27b8153e95401fdae71c0bbb8b84e2422af4fa4da7169070b7da9f9 |
| TKCVHDiary2026_C01VN_000_Sample.mp3.sig | 7f7469cc7f5b213a032e8b9dbe23bd4137a000761b72dae8a0a299f99cce477a |
| TKCVHDiary2026_C01VN_P1.mp3 | 5a4fe87152461b4712789decbebde76f4611b055d3fa31da438190d8db02c49a |
| TKCVHDiary2026_C01VN_P1.mp3.sig | 8074d8ff7c8f26a58c95b8c15a5bbac65b44d4e883c9aebc7978a80c093d8698 |
| TKCVHDiary2026_C01VN_P1.txt | 63e3ee4ee568e36c100fb080188cb8b55a4c895d794ac76dc3bbb355b5075610 |
| TKCVHDiary2026_C01VN_P1.txt.sig | e3289a7f3a2bc347e335f21107c8c8ae9a5b17dc87ae6b0f6f2596e7c0e53f77 |
| TKCVHDiary2026_C01VN_P2.mp3 | 43f054b6251ff8ac1e35c53eb3fddf4347bf9349150133bd5cc5e30799c77244 |
| TKCVHDiary2026_C01VN_P2.mp3.sig | 98abc293d7cced3e9a7b6860c78987dcb2bb7aeec56ef81afdc5ff2ffb0ec347 |
| TKCVHDiary2026_C01VN_P2.txt | 5afe1d7f37cee1194b196d77848b9e7f32dd9bdab9eb9e9b647009b08493bd17 |
| TKCVHDiary2026_C01VN_P2.txt.sig | 144d6e91096e496aaee73e04d8b817b96bf34a3beb2ee0fc86d66b45cf665c6a |
| TKCVHDiary2026_C01VN_P3.mp3 | 2c6fb7b37f1f949a17a107de81ea027c98b15c368727dce451c9064a1c1a0420 |
| TKCVHDiary2026_C01VN_P3.mp3.sig | 288ca7f25923a1ad7c80c4adaa3e4340b4848f1ef4f728eb365de0256d326f5c |
| TKCVHDiary2026_C01VN_P3.txt | 12c38cdce6818790fd134ddcc85915e248996ac6951a3a1654369c483bc53bc9 |
| TKCVHDiary2026_C01VN_P3.txt.sig | f979a7490f5ffc012bb234808a280bd9fdbc906688162caed83122c57e1fbcde |
| TKCVHDiary2026_C01VN_P4.mp3 | 949b8b8378aa88872c8201140b851f82f11874586688939f4bc731e641d4e156 |
| TKCVHDiary2026_C01VN_P4.mp3.sig | f9eb866d3ab261619e4e450de9568a492482f1bd0ae2ba8eeb5da57d9548307c |
| TKCVHDiary2026_C01VN_P4.txt | 14642be5aeb59c7f70268a2deebc24c2dc8461495df9d0fdbf1149e855466904 |
| TKCVHDiary2026_C01VN_P4.txt.sig | 50716a7df73bacde6633b22f611fef8bfcace9970515618bd4b77f5fec3ad5e3 |
| TKCVHDiary2026_C01VN_P5.mp3 | 4524341f5fab4000389d5c590aed024ca7f1ecb91555f2e691fa297de2d22ec4 |
| TKCVHDiary2026_C01VN_P5.mp3.sig | 1f0f5eab5923cd7a5d47f19a1fc9656f48d5b834a87030339f0bf94415a88048 |
| TKCVHDiary2026_C01VN_P5.txt | 62088d08ea72385b36b9a570bcb080f7cf591780d517af8eac01ab7455f07283 |
| TKCVHDiary2026_C01VN_P5.txt.sig | df0fbce464829f6e8ed25ce5cb4c25815ccf5de3ca16bae1acc4510d1189387f |
| TKCVHDiary2026_C01VN_P6.mp3 | 62880ea198698de622c7e1458c4241162e345ae2f2ab32a2a244335602e785da |
| TKCVHDiary2026_C01VN_P6.mp3.sig | 48d12c4bb875ff67c329670c49cad5623185dbb3fe21ef994eefbc8dc0527281 |
| TKCVHDiary2026_C01VN_P6.txt | 0bc7850457903ebbd46695d234d07272529a66dc5c04a4d18e684163082d71f1 |
| TKCVHDiary2026_C01VN_P6.txt.sig | f62712499b28f332b1cfb8c57eecff7acae27d73c96d62ff226325aca5216f65 |
| TKCVHDiary2026_C01VN_P7.mp3 | 6edda720633083b3561e3c46e5d3e05d1bcf0bcdcbe08f98e6ac164fe8836070 |
| TKCVHDiary2026_C01VN_P7.mp3.sig | fd8705fd977ec8aee2a0807864882d07f3434905a273bf06b78e8163bb370502 |
| TKCVHDiary2026_C01VN_P7.txt | c38d4adf0caa69408f7b03b6946dfdf158c4082d7452e7570228a92b492c487a |
| TKCVHDiary2026_C01VN_P7.txt.sig | 62af48e99c45db19131a73c749bbe6faf77f9362f30129bed22c56851357510c |
| TKCVHDiary2026_C01VN_P8.mp3 | bda0ca137a6fc712f8caf1da70134180cb907b5ef57647969473ee6cddcb5f17 |
| TKCVHDiary2026_C01VN_P8.mp3.sig | 109ccada27dec594a70227513e117e3ee68087b52f8dc16fbc561ac77794adb5 |
| TKCVHDiary2026_C01VN_P8.txt | 990524b3acc6c686d7f953e0319190ec20e287d510e95329edf2632b35fcf186 |
| TKCVHDiary2026_C01VN_P8.txt.sig | 12283316ee3f6f3e4ad90a322426cf5de862f1f6f93ca1d4496f752e16f2db5a |
| TKCVHDiary2026_C01VN.py | b8f215b40f5fd09902aa76e208414420978e3478893ef98ad38b943024452ddd |
| TKCVHDiary2026_C01VN.py.sig | cfafea7843c2dbfceb1a53189eee445c50d4e3fe221f0be5bef40b9487465718 |
