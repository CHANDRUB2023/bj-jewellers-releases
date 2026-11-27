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

## Latest Production Release (v1.0.2 • Build 3)

- **Release Date:** November 28, 2026
- **Package Name:** `com.bjjewelllers.goldrate`
- **Target Android Version:** Android 8.0 (API 26) through Android 15 / 16 (API 35)
- **APK File:** `bj-jewellers-v1.0.2.apk`
- **File Size:** ~1.49 MB (1,557,930 bytes)
- **SHA-256 Checksum:** `1f08990a2730df752084200703a4529590d54170a4d11302fcbe650e48b1619b`
- **Signing Certificate Fingerprint (SHA-256):** `475d9c27ef4c735764b4838545c7170a184a3d67ff605dd0461d814c982ae7df`

### Verification Instructions
To verify the integrity and authentic digital signature of the downloaded APK:

```bash
# Verify cryptographic hash
certutil -hashfile bj-jewellers-v1.0.2.apk SHA256

# Verify production digital signature
apksigner verify --verbose --print-certs bj-jewellers-v1.0.2.apk
```

---

## Release Notes (v1.0.2)
1. **Cloud PostgreSQL Integration:** High-availability real-time market synchronization powered by Neon Cloud PostgreSQL.
2. **Coimbatore & Chennai Rates:** Official benchmark synchronization for Coimbatore Jewellers Association (CJA) and Madras Jewellers & Diamond Traders Association (MJDTA).
3. **Mobile Navigation Refinement:** Modern slide-down navigation drawer with zero horizontal overflow on small displays.
4. **Direct Secure Updates:** Asymmetrically signed update manifests guaranteeing tamper-proof in-app updates.
