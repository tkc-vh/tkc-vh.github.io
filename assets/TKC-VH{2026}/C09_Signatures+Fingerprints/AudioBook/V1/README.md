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
| Cat_phan_Cuoi | 817b149fe7352789a5a966a6ddd72d75beced8deeb6f7dd8b29f8b263837ee26 |
| Cat_phan_Cuoi.sig | ed1ef716b72b753a01099d173176dce156a654428a67cf51de8c93b775afa6cd |
| Cover_TKCVH_Audio_2026_C009_999.jpg | 6bcfe71c9bee86f234cb502ada05be206f8effa5b7e6fe3d01456469b36e77ac |
| Cover_TKCVH_Audio_2026_C009_999.jpg.sig | 6dc47395e6f81a8e6968a128d4d2adfd8583816a8fa1be9379798199331dee99 |
| Cover_TKCVH_Audio_2026_C009.jpg | b1fe79081657a4fbb6984e9ebf9652a047351f015210624029c1936e2df531c9 |
| Cover_TKCVH_Audio_2026_C009.jpg.sig | 76fc174705160bbc727970d680a25d059748c839f5c7869e7dfb3c0a8db00df0 |
| TKCVH_Diary2026_C08VN.py | f0a035f182d00a7acfd1ac3b18d3e1bb364c4835acca2a318feba7816f73e43c |
| TKCVH_Diary2026_C08VN.py.sig | 73154f2057c39c5cd66d994af6f9ef2b108e5897edf5adcd3a7edd212dab2695 |
| TKCVH_Diary2026_C09VN_000_Sample.mp3 | 546947170586315ba73eeb9c422162c5d8b3448058431e66192165ab1eccdef0 |
| TKCVH_Diary2026_C09VN_000_Sample.mp3.sig | 29beb35be076e5ced2725fa87fe5cd01dd56a09cb47349e35df70a049b2519ad |
| TKCVH_Diary2026_C09VN_A00_Opening.mp3 | a5c52674ae4b280e3a35fe9c7a5e0b4bb7f0ff68b77018badf4fc97e5b3e3403 |
| TKCVH_Diary2026_C09VN_A00_Opening.mp3.sig | 9bc0bc596726621b574e720bf9227c37a572248d9be94743d8dc5f90201c32b0 |
| TKCVH_Diary2026_C09VN_A00_Opening.txt | a13cd9c5c3c747c3e92750447fc1f69c0e431fa866250028d0140ea5a544df42 |
| TKCVH_Diary2026_C09VN_A00_Opening.txt.sig | c00b2578cffa8addc947a8c805a1e9c4c7b2a0c09e8ff849793257093cb9a298 |
| TKCVH_Diary2026_C09VN_P1.mp3 | 6c216b2a91dbd814109a5da21a33a9ab429c7f634d28ca82852fee6adbcc635d |
| TKCVH_Diary2026_C09VN_P1.mp3.sig | 7d06488b2cfc1d68a1e62c384bd3b5e9a9236d1e24f21429f27191de590e9918 |
| TKCVH_Diary2026_C09VN_P1.txt | 8d7ee6c499ffbccc27a0441c3ff41b8e80170fb5851520a369e7efe133799d32 |
| TKCVH_Diary2026_C09VN_P1.txt.sig | 87018d82df0f528959ed912c8f60e20ab48aa62d3e24623a8e7066cdd7d3d96e |
| TKCVH_Diary2026_C09VN_P2.mp3 | f424a1437e52c490778484b30c14fca569477417de3140e7870eab02fc0c1d9e |
| TKCVH_Diary2026_C09VN_P2.mp3.sig | 2ae90515468ac4cd73530bd1bd33533a94ffdf0edb75b7d4d44d3f9abbb5a705 |
| TKCVH_Diary2026_C09VN_P2.txt | b2412e28dcca5b33cc797c4d28c39dabece5e33e89518126fb72007bf8484f39 |
| TKCVH_Diary2026_C09VN_P2.txt.sig | 20e269f7ba5ccc4d8fa6fa0b812921347cb1efbffbcc3be67c782d9a5ea6b147 |
| TKCVH_Diary2026_C09VN_P3.mp3 | 5b5bd35b994dae6924dc11120a8f0891f7d6b43fe902ff241e54dd605a70e4c3 |
| TKCVH_Diary2026_C09VN_P3.mp3.sig | 4d0fb9d571b9ff0f0100526bf8601023e4afa6c287ade50076f6ba5a087f4d9d |
| TKCVH_Diary2026_C09VN_P3.txt | 15a6e79fcfbf5000716b59d955129015a061c661847c87d89713f5da5e2e8b5a |
| TKCVH_Diary2026_C09VN_P3.txt.sig | dce25d6542ace62c48ec660822fd702076d7011725b87cc9bfccbba3ec828a77 |
| TKCVH_Diary2026_C09VN_P4.mp3 | 99cbf7d86661582dabc019b66fd1e3fdfbaf262ecdbaa25e6e6b5a3d713f9d31 |
| TKCVH_Diary2026_C09VN_P4.mp3.sig | 97abe39373f10daf7df7af888cfa3ca664d72c2944b97c0ba768b79402e5f99f |
| TKCVH_Diary2026_C09VN_P4.txt | 08c9defcd36325a0c74c088ff62de661a925a2404d471b59983e31e7c1cb8bb0 |
| TKCVH_Diary2026_C09VN_P4.txt.sig | 6f0198a537767b8f20a8859124a50463ae80bbd590b9519c2833472240c4c4fd |
| TKCVH_Diary2026_C09VN_P5.mp3 | f85c05fb009431c42669bfca90c495bf7312caeb59544bf22fe59a6ac44aa4a5 |
| TKCVH_Diary2026_C09VN_P5.mp3.sig | 4d35f3847b4d089f44ced676f795d606df706ddb39647d136c1c89792ba64d0a |
| TKCVH_Diary2026_C09VN_P5.txt | 4e2067d60638a6bfcf93dd26eb088986d37e0a77b6238ef6bcbd40970cbe67b7 |
| TKCVH_Diary2026_C09VN_P5.txt.sig | c09e265ef0f8f3d4d14d02643afdab3ad2c8bee1d6ea1af98d076d15c222f1e4 |
| TKCVH_Diary2026_C09VN_P6.mp3 | fbf9f0d621e5e3762cda2b71551281e724d1d44fe6afed30b426e785d2fc488e |
| TKCVH_Diary2026_C09VN_P6.mp3.sig | acc59b8c7c686d9fb031d30a504ca9f22e39a2d572176108366f3ad9ad95d41e |
| TKCVH_Diary2026_C09VN_P6.txt | 03c448ca7714d448a286808aa5f6c7d2b10a5c2c976f86a398bd8be7ca2bde9d |
| TKCVH_Diary2026_C09VN_P6.txt.sig | 86f7b4dd2d13fb2f87eb5f2cd97926a45af06b30cda4e45f4c178bea31167bb4 |
| TKCVH_Diary2026_C09VN_P7.mp3 | 61e1727be105802f4c436b1b4a0663f69da5c089a31bdc5748ebe6b1ca0ddb5e |
| TKCVH_Diary2026_C09VN_P7.mp3.sig | 6ed04d0552ca1b59e124998600130069d8e88f2c7556e982bb826b218cc57822 |
| TKCVH_Diary2026_C09VN_P7.txt | 28e0de0eee75e707fe9a7f1bd87a9bf3899390917382e4b7fc5cf2382268eeb2 |
| TKCVH_Diary2026_C09VN_P7.txt.sig | 9421a31325a19df939f9d82d63c915614b5cdbc1c6fa524e9850c81751ec7ef4 |
| TKCVH_Diary2026_C09VN_P8.mp3 | ea4d72691940118129e68ea5d0e2134a1a311da850a595ad137394014533072d |
| TKCVH_Diary2026_C09VN_P8.mp3.sig | 1ad73e1f97de494c4f5472f8ec1f95c26988a92fb3f43f11127a0ef7509d7c5c |
| TKCVH_Diary2026_C09VN_P8.txt | d44f9f36c9cc673bef0e6fbe77fa5747baa31ce62971fb73fa9884f994c9a918 |
| TKCVH_Diary2026_C09VN_P8.txt.sig | 4570aaf2db612d3428b87b21a254991e8f130d7c1b66a74793e6b32e65cba057 |
| TKCVH_Diary2026_C09VN_Z08_Closing.mp3 | 137719e16194e003de734244aed0d151391a25c1dac550839780e837b4d924c3 |
| TKCVH_Diary2026_C09VN_Z08_Closing.mp3.sig | bd5e94a1be72724a2b4e5719955f3a06c6873f90fa50ae1838fde3526a9609eb |
| TKCVH_Diary2026_C09VN_Z08_Closing.txt | 0ca5d1448cbca433952d36822bfa09e66767bb0e6d9efbde4b7fcc98800ee94d |
| TKCVH_Diary2026_C09VN_Z08_Closing.txt.sig | 65f4f70e88dc78103d9e779be3e8a121fccc7db9dee858f9e8a3d42ff6c49be3 |
