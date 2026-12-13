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
| **Effective Date** | December 13, 2026 |
| **Signing Date** | December 13, 2026 |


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
| Cat_phan_Cuoi | f973fb56c530295e8bbcd735a1a43055686efeb44309def3e3d7bf308bfc554c |
| Cat_phan_Cuoi.sig | 992a6a6d1e01b3ace106a29c111c2826aca83640a4e5304e374315755989b3d3 |
| Cover_TKCVH_Audio_2026_C008_999.jpg | 5c6ff351fe1a62bee89e2e9c25a4dc6ffccf330727ac9b517eaefb3289e077cb |
| Cover_TKCVH_Audio_2026_C008_999.jpg.sig | ae010e0b34cd21268c0b6367641363e17dd79038e40ffc4301c4f0f3f80889a0 |
| TKCVH_Diary2026_C08VN_000_Sample.mp3 | c77aaaded4795fb8137954ac223f4f1bf8d876e94c61b36be0a5e08faa032533 |
| TKCVH_Diary2026_C08VN_000_Sample.mp3.sig | 92f0bbc47984e90175e0fec1daf9fa1c45f9944db92193de28f524751fecb813 |
| TKCVH_Diary2026_C08VN_A00_Opening.mp3 | 024b2dafab2de92b00937cdcc52f483c251700727a58da70d380d99d955de111 |
| TKCVH_Diary2026_C08VN_A00_Opening.mp3.sig | 888e920af7506e1e52ca8158d2e850f6923d0cf84e2977a71fea885c596fb8da |
| TKCVH_Diary2026_C08VN_A00_Opening.txt | 61a82c33a20331f141016e3361cf0fe91b68625a57870261d7cbfde5eb9a38b8 |
| TKCVH_Diary2026_C08VN_A00_Opening.txt.sig | 499c2658e0e2c0033084d2d40c3438498f7d30d10b520bb78ae4d7c464fb2bc7 |
| TKCVH_Diary2026_C08VN_P1.mp3 | a93c54bf9f06cbde7bf781580b794128a6fac458092298ad23d9f709d220d43f |
| TKCVH_Diary2026_C08VN_P1.mp3.sig | fcb4fb91bc73faa78f0770ac84cde06a954020ac562e97995607c47f92e6d064 |
| TKCVH_Diary2026_C08VN_P1.txt | b6557f0e6af7dda08fee8a46ccd78f1042e303fc5de5179aa632413090447d44 |
| TKCVH_Diary2026_C08VN_P1.txt.sig | 698f888fdf9cd4331617de196da6098a2401c86073037e1cbae71688e4c0e713 |
| TKCVH_Diary2026_C08VN_P2.mp3 | 19b8c07874aab352c070e3c80a6f28e619ce6f8b5f7d7c3939674e7015ced17d |
| TKCVH_Diary2026_C08VN_P2.mp3.sig | 690ebdbdd2a618e7b07747feee8b49b61088db3162d34b85aaf5c72458b19bc6 |
| TKCVH_Diary2026_C08VN_P2.txt | a70df5890af4c1298678908cdad27074ae11c92b376e0ab6b72050f14e26ae08 |
| TKCVH_Diary2026_C08VN_P2.txt.sig | b220eaebfd3ac80f7e7b5edde24c30f094a7549c7487f7335ead5f9a70da46c6 |
| TKCVH_Diary2026_C08VN_P3.mp3 | 971893179f59c485719894c48abf79ac3444fe5f5ce672827587710899eef640 |
| TKCVH_Diary2026_C08VN_P3.mp3.sig | 8c3391f1487a016b6561f8229d797ca129b2d84e932667d731e534d5da66f24d |
| TKCVH_Diary2026_C08VN_P3.txt | c0f2f18d6c7184565d6e3558aad849b0dae41fc3d95d8f8d2c3fdf910d60234a |
| TKCVH_Diary2026_C08VN_P3.txt.sig | f0474fa98818db16eab012dda7c329eab32f13fccd81943c648a2cdccc9d2f2d |
| TKCVH_Diary2026_C08VN_P4.mp3 | 5e09012f1f900124feb5f889f16447715fbac7bb5236d8cb97a1fc9b402957ec |
| TKCVH_Diary2026_C08VN_P4.mp3.sig | c4d710d1056069e18323e7bf4aac27dead4c18621e7c1b951fd6492cba68e741 |
| TKCVH_Diary2026_C08VN_P4.txt | 55d1464286f9bd8bb0cd9284b631376a3770479617c46ccf63008bfac1ee444d |
| TKCVH_Diary2026_C08VN_P4.txt.sig | b545603dd7b4b6923736a075b1c23222de2229a4bb73230eb797c175085bcaa9 |
| TKCVH_Diary2026_C08VN_P5.mp3 | 2115db6da58714949b2b4a9e0125d969c77ab8c81e8c6a04df9332999cc86507 |
| TKCVH_Diary2026_C08VN_P5.mp3.sig | 2c337d4cfbfa29529976590dfa4b3551ab3a8e9d6cad7d8342b3bf3e16ec3701 |
| TKCVH_Diary2026_C08VN_P5.txt | 305e722dcaf50b6eecd685605a4fbcc02792a65f5e9ad806053f0452348f9292 |
| TKCVH_Diary2026_C08VN_P5.txt.sig | 0b06ce7411058eefb4d867926ef569eb01b35e2af0f4d30db79cd33b86437982 |
| TKCVH_Diary2026_C08VN_P6.mp3 | a2b610e66c721bfecf2500911e46f292763e16f70550aee43589dbc844aeb044 |
| TKCVH_Diary2026_C08VN_P6.mp3.sig | 7fb6c1125fec3389fd31f10b775ef6926d744061a755a7ee2160b93afedf87f5 |
| TKCVH_Diary2026_C08VN_P6.txt | 0e315c9a6ee92a23d8655d7f33a7ebccf990d397bb4ca46a984cc28423f6e198 |
| TKCVH_Diary2026_C08VN_P6.txt.sig | fa58b1522abd9dcd29f2d623590f247dce9c9e019276b2fae83857b43f5cac9b |
| TKCVH_Diary2026_C08VN_P7.mp3 | 927778ba8d88a0cae53b2505f7fbd4fb8e75cc0791db2e9a877a208d77255385 |
| TKCVH_Diary2026_C08VN_P7.mp3.sig | b3902e472f85e8f13474c7c4c8cab9141a412f6f12e5dc97eeb373129b2b292a |
| TKCVH_Diary2026_C08VN_P7.txt | dd342a74c65e660c0bf64910464a33c1baad8128b99fff18ae216c1b9018a1ef |
| TKCVH_Diary2026_C08VN_P7.txt.sig | 0e2ca0d7a523a2c3049f742ba2fc65df5cda35e8d773e8f36ed9070c27b44077 |
| TKCVH_Diary2026_C08VN_P8.mp3 | a9537ea1f4a16ab09e34ac93cffe1b677794d65cf063648744e25e5e21afa826 |
| TKCVH_Diary2026_C08VN_P8.mp3.sig | a96a05f4839e48ce9ec1acb2771199d18f4328f3e47cd059dc07b072412cd9b6 |
| TKCVH_Diary2026_C08VN_P8.txt | 5a0833bbcd1c3c9f01896c54aa538d2ede0c9a8e1ed6aad0de98c8f90134165b |
| TKCVH_Diary2026_C08VN_P8.txt.sig | b13bf3f6916c0501df2b5dd0d131d44aabd2b7ea4f83d1b8a39d2927aaa42776 |
| TKCVH_Diary2026_C08VN.py | ed4761e74ba1bf5952f9f600baae2a56a69fcca33f25d89af824bd88b895469d |
| TKCVH_Diary2026_C08VN.py.sig | 6176f7d2538b95d328537e94ac17fa48adf5633f25e9e27151fb884d04d73220 |
| TKCVH_Diary2026_C08VN_Z08_Closing.mp3 | c4c7f8715fd71fd64e170a6d72456b290d901acf80e707ba2d3e44f0b796ccc7 |
| TKCVH_Diary2026_C08VN_Z08_Closing.mp3.sig | ef4c412e569e6371a9f58ea3efa9075ed09e855f29de6e378b5ed62f8d311001 |
| TKCVH_Diary2026_C08VN_Z08_Closing.txt | 43749e9ac5cf42f1ccb59032ed68e025e3e63c89e6686094b37aa1b5528d6c09 |
| TKCVH_Diary2026_C08VN_Z08_Closing.txt.sig | 496a9efe355f35e08ad92a636875e675dee6e484305a8cc2843384456d67889b |
