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
| **Effective Date** | December 15, 2026 |
| **Signing Date** | December 15, 2026 |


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
| Audiobook_Nhat_Ky_TKC-VH_C11-2026_3000x3000.jpg | 5da7da18503aa101658df06bdb24f23532d7a750060f62adf78388e5788fc2a3 |
| Audiobook_Nhat_Ky_TKC-VH_C11-2026_3000x3000.jpg.sig | fa28eff683656946843fb18eb4425716ce4956e1643298b42db9861eec7dc867 |
| Audiobook_Nhat_Ky_TKC-VH_C11-2026_999.jpg | c7425237901642e4c3d31632585e9aa57e93049889ceb5d02bf1d0bda99d73c7 |
| Audiobook_Nhat_Ky_TKC-VH_C11-2026_999.jpg.sig | 5433b7935377121c3ffc958c12bc3e8fe695e7fe10f3c6ee8dde6d237ffe4ef1 |
| Cover_TKCVH_Audio_C11-2026_96.jpg | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| Cover_TKCVH_Audio_C11-2026_96.jpg.sig | 0fcb254d2e41b241a112f6e9d503be8794bf3e38bcef9254f6731d218e179f5b |
| TKCVH_Diary2026_C11VN_000_Sample.mp3 | 6b808cc258ea986a8c809436d951a78dfed91c6da2f644f4c1a696f8802ecd47 |
| TKCVH_Diary2026_C11VN_000_Sample.mp3.sig | 98a09478e813d674635438b08ad58870ebed2cd3d2935d745ca1c24bf49d7a27 |
| TKCVH_Diary2026_C11VN_A00_Opening.mp3 | 167949d72ae6481569946b09e67779cc71cacdb486f2aee1cf09b3d9548ba045 |
| TKCVH_Diary2026_C11VN_A00_Opening.mp3.sig | 89665b235fa038fc6ca083ee088c57895dd7b3fdf7681b58792d5311a0017281 |
| TKCVH_Diary2026_C11VN_A00_Opening.txt | e071a375cc94da667537f57be57f59b5bcc61e766c06f19629b390c407038d9d |
| TKCVH_Diary2026_C11VN_A00_Opening.txt.sig | 12196a4d371784befb32020a302eefaf6d19b407ea9783dc1e28958ab5c9f08f |
| TKCVH_Diary2026_C11VN_P1.mp3 | abfade020e30c61344b73d1f4d48e5b710ce17b35de24a34cacf8db43edf2e7e |
| TKCVH_Diary2026_C11VN_P1.mp3.sig | 8589726e690883ec6449bead9f0e0d873ed842df6816548d8b204bdd9b8620c5 |
| TKCVH_Diary2026_C11VN_P1.txt | 7fa6c71181d5fa73edd6c6d5eeedd0c2c689e3072bb8e6afc964cc4578887d03 |
| TKCVH_Diary2026_C11VN_P1.txt.sig | e22a3fda1341dca10e938c6324ed777811c40534645fc2015c4618dafcd54770 |
| TKCVH_Diary2026_C11VN_P2.mp3 | 26eb2b9634c25ed2dcb9b0ddb4a90bad376d6483a87323494e8df6d8a149edd6 |
| TKCVH_Diary2026_C11VN_P2.mp3.sig | 15c1d8091c9a14b9c332d7aac4ada8991d24fc015efbc33a2120011fe668c7ce |
| TKCVH_Diary2026_C11VN_P2.txt | 86dff795f37327b8780e80357b07dec9fc1265107d8b532229b9d29a7c3215ff |
| TKCVH_Diary2026_C11VN_P2.txt.sig | 8029f489a38453876e8d0d2cec8e3e5a9b090604d329b304814c081d5119c002 |
| TKCVH_Diary2026_C11VN_P3.mp3 | 9e724256bcc7f69a4754f0b0ff511a9433d32c5cbfe8870b94a2946bbb87798c |
| TKCVH_Diary2026_C11VN_P3.mp3.sig | d5f571b5787f44a6f596499eb09d52568f378ebf8aa9e70bfa68fff9f6dc7fea |
| TKCVH_Diary2026_C11VN_P3.txt | 3fb66ee09ce6766fd324580bd3d9405242b230dad88173db48c89a4cb8aa6db4 |
| TKCVH_Diary2026_C11VN_P3.txt.sig | 3bd4b313f22806f116533b9e52131d02ed926dfe48de58bb1792e4fe8961b24d |
| TKCVH_Diary2026_C11VN_P4.mp3 | 9e7af6ef57ce8f3e81b6d86e37d4c8ebfd212f3713b49e343be4e55d08fd556d |
| TKCVH_Diary2026_C11VN_P4.mp3.sig | 72338ce7ef157437478f49b5718a102897fc2412956a7433ad61b513d96beb6b |
| TKCVH_Diary2026_C11VN_P4.txt | 0c283de09fa14f22ed1ccbf341af9d39a4386464c73b4dd337d56991427ccd1a |
| TKCVH_Diary2026_C11VN_P4.txt.sig | 90406cfe90790c69653b690f384d18b1f5e75f086bc9b3798497a8cd87c15ea1 |
| TKCVH_Diary2026_C11VN_P5.mp3 | c727d512997c83e3fa0e295419956c27f230c9c2553eaee5f0d98235d511eed9 |
| TKCVH_Diary2026_C11VN_P5.mp3.sig | 41c56c2b1171f80fedc329fb23c49b8ae87d4252fc8275bc84728084b2ade922 |
| TKCVH_Diary2026_C11VN_P5.txt | 69f25497ba9c32fe9cf8da6c29b2cfbf5c8c805cb2115c42ba37c4b725bcb222 |
| TKCVH_Diary2026_C11VN_P5.txt.sig | 61e9b624cccbde9b1643ab8b4437ff6810a00eff32e472b2edf5be01c8493cf9 |
| TKCVH_Diary2026_C11VN_P6.mp3 | 449480f04baeffed53dc06e28f6733a7f5786fa4088f9fe6734e7b69f67592e9 |
| TKCVH_Diary2026_C11VN_P6.mp3.sig | dacb917a71128338ef908d8794fd3f0b05783c061eec3c29acdde3a612d0e704 |
| TKCVH_Diary2026_C11VN_P6.txt | 2716ec729c48c7e2226e96e927387f0ff043c7889b9dffe2389fdd77c8f356b6 |
| TKCVH_Diary2026_C11VN_P6.txt.sig | b30753625fd99e46ffcd61461d0f989cf5c418bf7c0a8e506eb78183c7b914ed |
| TKCVH_Diary2026_C11VN_P7.mp3 | 71c3f11215193f514503ddf137eafb18751e3df5aa62b83186bb8b00b1594404 |
| TKCVH_Diary2026_C11VN_P7.mp3.sig | c358ea560bdd0943e5525d3e5817ea058990fead9d266352e5d4266b12c1e128 |
| TKCVH_Diary2026_C11VN_P7.txt | f7ebd4b1a9069ad9c068a91042c51c3bc48e5beb03df6b7129bc010e56dceb79 |
| TKCVH_Diary2026_C11VN_P7.txt.sig | b7bc78a3fd259003d4b8bc43b3aa385f737e992b5da49427fb16b042cb88c5ef |
| TKCVH_Diary2026_C11VN_P8.mp3 | a782d793356bfc2b63c2508fd8262742a90e86c907d7567036d72b9bf468f5a2 |
| TKCVH_Diary2026_C11VN_P8.mp3.sig | afe22509ae81100d82812088c5d464f4ccd295e6f7c9e42e839951c9a2d72616 |
| TKCVH_Diary2026_C11VN_P8.txt | 4c1262ade56b23b2dcbbee35c537e054d0a0b6038f3396fffe16b8a10064fe8b |
| TKCVH_Diary2026_C11VN_P8.txt.sig | 90afc02abeee12142c2ec8d8a6dcd66a4319264dec5de218ad4f5853f63a58a7 |
| TKCVH_Diary2026_C11VN.py | 95be379552800165c56d3eb9e914e9387d466d83bbcf31e2896198d571660751 |
| TKCVH_Diary2026_C11VN.py.sig | 8b885479b2842cbe1eff798433b9601f1c62e8f69f16b8789cbc2a2dfcef3be3 |
| TKCVH_Diary2026_C11VN_Z09_Closing.mp3 | cc80c86ee7b61112647aef094f5daa55ede61b7224636611920215adc3c5e830 |
| TKCVH_Diary2026_C11VN_Z09_Closing.mp3.sig | 896819a5484af8a2820ad3eb18fab58833a1a936c628315ffa8dd03b4130aab4 |
| TKCVH_Diary2026_C11VN_Z09_Closing.txt | fa1b6fa4d2c39c53435341dac0f053b3d16a1b30f141b43512c7c4ba4972d864 |
| TKCVH_Diary2026_C11VN_Z09_Closing.txt.sig | b6fe019f36aba214ed24c265c0bdff46a29f018feb8b174c0001d1988ab5cd39 |
