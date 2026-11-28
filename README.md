# BJ JEWELLERS — Official Public Application Releases

Official public release repository for the **BJ JEWELLERS** Android Application, manufactured and distributed by **BALAMURUGAN JEWEL MANUFACTURERS**, Coimbatore, Tamil Nadu, India.

---

## Enterprise Information

| Field | Detail |
| :--- | :--- |
| **Brand Name** | **BJ JEWELLERS** |
| **Registered Enterprise** | BALAMURUGAN JEWEL MANUFACTURERS |
| **Business Category** | Gold Ornaments Manufacturers (Est. 2010) |
| **MSME Registration** | UDYAM-TN-03-0020333 (NIC: 32111) |
| **Registered Address** | No. 519, Near Murugan Temple, Sukrawarpettai, Gandhi Park, Coimbatore, Tamil Nadu 641001, India |
| **Support Phone** | +91 9994911233 / +91 8825425541 |
| **Support WhatsApp** | [+91 8825425541](https://wa.me/918825425541) |

---

## Latest Production Release (v1.0.4 • Build 5)

- **Release Date:** November 28, 2026
- **Package Name:** `com.bjjewelllers.goldrate`
- **Target Android Version:** Android 8.0 (API 26) through Android 15 / 16 (API 35/36)
- **APK File:** `bj-jewellers-v1.0.4.apk`
- **File Size:** ~1.49 MB (1,558,054 bytes)
- **SHA-256 Checksum:** `b47c20c1d454ba85b8dea281fcedd0e52020d7c704c8cd2dd79fab823c7b78af`
- **Signing Certificate Fingerprint (SHA-256):** `475d9c27ef4c735764b4838545c7170a184a3d67ff605dd0461d814c982ae7df`

### Verification Instructions
To verify the integrity and authentic digital signature of the downloaded APK:

```bash
# Verify cryptographic hash
certutil -hashfile bj-jewellers-v1.0.4.apk SHA256

# Verify production digital signature
apksigner verify --verbose --print-certs bj-jewellers-v1.0.4.apk
```

---

## Release Notes (v1.0.4)
1. **Dashboard Refinement:** Cleanly removed the BJ JEWELLERS Selling Rate cards from the Android dashboard UI.
2. **Improved Layout & Spacing:** Streamlined natural card transitions and eliminated unnecessary vertical gaps.
3. **Simplified Live Rates Display:** Enhanced focus on official Coimbatore (CJA), Chennai (MJDTA), and International market rates.
4. **In-App Live Update Engine:** Instant asymmetric RSA-2048 manifest verification and direct CDN update installation.
