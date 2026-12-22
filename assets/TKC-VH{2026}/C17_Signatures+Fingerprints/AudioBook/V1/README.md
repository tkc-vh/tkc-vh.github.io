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
| Cover_Nhat_Ky_TKC_VH_C17_2026_3000.png | 2da80ef469b9c33b6792d79d9593d650266bd490a834110b0e1c671bc6853d9f |
| Cover_Nhat_Ky_TKC_VH_C17_2026_3000.png.sig | 72babc00edfc5dc4c4b818d8cbc3cb45424973c73ab79972ddf1bc4724d7e7b7 |
| Cover_Nhat_Ky_TKC_VH_C17_2026_999.jpg | 8c09aae4e8f56b8789f5dadb160ca8956f6e709962540396cf7af05f875b3d5d |
| Cover_Nhat_Ky_TKC_VH_C17_2026_999.jpg.sig | 04d7b12d1a9ece6ffc7c301d38ddfc86abd51c3a06c848586833e39f459484d1 |
| TKCVH_Diary2026_C17VN_P1.mp3 | cbdd83d14e763d55a31cceb4d0b08ccae11ee58d381316b945ac9fdab8a03e68 |
| TKCVH_Diary2026_C17VN_P1.mp3.sig | b39c08afa580d349bec44d419873c3a88847118bca00ead2d45fbe2cb1dffe71 |
| TKCVH_Diary2026_C17VN_P1.txt | cd55a4dd4efdff0ac21083ac1bf64e9db8f57899949d30c6968ac0e2d84f1acc |
| TKCVH_Diary2026_C17VN_P1.txt.sig | e4a620d36a590d56c5f332708a60065278916f3da8c0146a5f0deff98e7fb375 |
| TKCVH_Diary2026_C17VN_P2.mp3 | 44d59ac9a8bb48d6c7db3a52edbe11ebd3bb3919d2e94defe27bbd8c944bc41b |
| TKCVH_Diary2026_C17VN_P2.mp3.sig | cf4e2938b09c98d43bf1ad968d2e85091c8e76c4a5564f389a4d04f10271c1a4 |
| TKCVH_Diary2026_C17VN_P2.txt | c4e6fe901db611d1e13aff5a00471159bc62408ea5a23c4120a9a19e85e23cf4 |
| TKCVH_Diary2026_C17VN_P2.txt.sig | 8bfa0d4a1d6f370d9ba6ef195cbbf6a63f06953c256f027a437cd566ad825aa5 |
| TKCVH_Diary2026_C17VN_P3.mp3 | 207d877483e35048923e3f722e2e6f4aff22f6c12766f43139e33f1b9adb445a |
| TKCVH_Diary2026_C17VN_P3.mp3.sig | 6c8a8d5ecfdde31984be8cc7d967015f430045d5528e19c8bc1dd7da0839ef24 |
| TKCVH_Diary2026_C17VN_P3.txt | e14f64b0945f539cac50c8da93a5b3953d5304b4b83df76405d008c28bd22285 |
| TKCVH_Diary2026_C17VN_P3.txt.sig | 4aa18106546e13ed0e65483ad0cb6c2183549e4b784da961b5c412cd48554c04 |
| TKCVH_Diary2026_C17VN_P4.mp3 | 4a103cd4c35c957d70fdb58b43685071a233f4cb27e8d541519fa8b8ec75cf53 |
| TKCVH_Diary2026_C17VN_P4.mp3.sig | b2d7b9cefe43c43f2f08d9153e93df851e69eb057bb7a9cffbb4174adc74ff0c |
| TKCVH_Diary2026_C17VN_P4.txt | 83f45f66074df22e23f9d76db1a4aaadef5cd1e4d7a5440553552d4fc645241a |
| TKCVH_Diary2026_C17VN_P4.txt.sig | 6f9578d6980b97e12b06e9373c2c702734686af0f5f79fb92a05b767e5312f88 |
| TKCVH_Diary2026_C17VN_P5.mp3 | d8af3a873da825bf8e690e7d54bbe43fc23aba2894ef8eec65c0b18e4aa285ee |
| TKCVH_Diary2026_C17VN_P5.mp3.sig | 82dd37832ed5f2d818d7263d1909d320c865b1312b7bdf998935431615c46c98 |
| TKCVH_Diary2026_C17VN_P5.txt | 141f950f520a36a554538cea0d7b6d9164fc5c112e832ebb692edf6655fb55c8 |
| TKCVH_Diary2026_C17VN_P5.txt.sig | 57d2c6a2964b615c0f15d7905fd7ac1031e8169968a2821fdba55fd80d143cc6 |
| TKCVH_Diary2026_C17VN_P6.mp3 | 226a590b0c211675f20207eec6072bc13b65d6b25559540374105b81b3710254 |
| TKCVH_Diary2026_C17VN_P6.mp3.sig | a2af18ab026a0c53033babb5dda742e4a4fc77cdd8104295931876aa6fe0dce7 |
| TKCVH_Diary2026_C17VN_P6.txt | d1e2620d9efd425d9f400291be69de5550898490414bac7693c84dd045bf4fdb |
| TKCVH_Diary2026_C17VN_P6.txt.sig | 0bf83a081733780a74051d32c6b4c7e9f0ccf77595af64daec034e59675ac102 |
| TKCVH_Diary2026_C17VN_P7.mp3 | 80dba422344c0a272b7239cf309c71bc91f81005682dda0a9b954de6e812591a |
| TKCVH_Diary2026_C17VN_P7.mp3.sig | 297179d52c24cc82202d77b569d39abc6f3a8a3149eb889a608d1c7ff2f10d44 |
| TKCVH_Diary2026_C17VN_P7.txt | 391ee6ebcb8cf6b24a36e0fe974224de27b16e7e21df0309fd50669c50fd18d7 |
| TKCVH_Diary2026_C17VN_P7.txt.sig | 72eb3ecc400f2ed0aa2355e9cfe478e4225fe389f7a0099e5f4a67aa2fc288c3 |
| TKCVH_Diary2026_C17VN_P8.mp3 | ea72334912e3cf6a7a5a4c04b2208b7ba7167fa5df9ab6e7aad7ab2d52ab223b |
| TKCVH_Diary2026_C17VN_P8.mp3.sig | 664ec05041bb791b88bd3bec7654282bed50bab6a53294441284c1a11a4d26ac |
| TKCVH_Diary2026_C17VN_P8.txt | f38bf1a0210c8c5f661c5080b7d22b5dd57171fa164d5e86e7557a77eb281448 |
| TKCVH_Diary2026_C17VN_P8.txt.sig | d771cd6b5a30454641b4d19d5bf700ea6a65e3540608e1508eb67b9f6a0f3da9 |
| TKCVH_Diary2026_C17VN_Sample.mp3 | 18f5b16bc6e182f88a337094a99a0aa971c044ef386cb1714bcce244a622e23d |
| TKCVH_Diary2026_C17VN_Sample.mp3.sig | 7254157f039835b89c533ff442a06f81e4a9e0ee21055c61ede5fd1b276a08cd |
| Update_Audiobook_C16_Metadata.sh | bf1c6d1a5736736dc57e4cc714781a14c08454d1c3de6910f4b10fcc57b4687b |
| Update_Audiobook_C16_Metadata.sh.sig | 84f2db9326e9b97f47b0782514cda81e3019b1c2b72974d4bef80ca8b77217c7 |
