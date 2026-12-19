<div align="center">

# XITA — Public Releases

**Interactive travel discovery, offline-ready maps, and collaborative trip planning for Android.**

[![Latest Release](https://img.shields.io/badge/Android-v1.0.0--alpha.1-1d56a8)](https://github.com/Vernesystems/xita-releases/releases/tag/v1.0.0-alpha.1)
[![Signed APK](https://img.shields.io/badge/APK-signed%20%C2%B7%20SHA--256%20verified-106938)](#verify-apk-signature--checksum)

[Website](https://www.xita.ai) · [All Releases](https://github.com/Vernesystems/xita-releases/releases)

<br />

<table>
  <tr>
    <td align="center" width="33%">
      <img alt="XITA Explore feed with curated destinations and local recommendations" src="docs/screenshots/explore.png" width="240" />
      <br />
      <sub><b>Explore</b> — curated places &amp; local guides</sub>
    </td>
    <td align="center" width="33%">
      <img alt="XITA interactive map view with clustered pins and place previews" src="docs/screenshots/map.png" width="240" />
      <br />
      <sub><b>Interactive Map</b> — spatial discovery &amp; pins</sub>
    </td>
    <td align="center" width="33%">
      <img alt="XITA trips itinerary planner view" src="docs/screenshots/trips.png" width="240" />
      <br />
      <sub><b>Trips</b> — day-by-day itineraries &amp; saved stops</sub>
    </td>
  </tr>
</table>

</div>

---

Public Android downloads for **XITA**. This repository holds signed release binaries, checksums, and release notes only; the application source is private.

## Download (`v1.0.0-alpha.1`)

| Platform | File | Size |
| --- | --- | --- |
| **Android (Universal APK)** | [`xita-v1.0.0-alpha.1-android.apk`](https://github.com/Vernesystems/xita-releases/releases/download/v1.0.0-alpha.1/xita-v1.0.0-alpha.1-android.apk) | 169.62 MB |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/Vernesystems/xita-releases/releases/download/v1.0.0-alpha.1/SHA256SUMS.txt) | — |

---

## Verify APK Signature & Checksum

Every APK published here is signed with the official XITA release key, whose signing certificate SHA-256 fingerprint is:

```text
52:06:21:BD:F0:67:CC:8E:4B:86:AC:F3:36:30:56:FF:F0:30:E9:6F:8A:3C:2E:94:8F:75:4F:B7:39:CC:3C:86
```

Verify both the signing certificate and file hash before installing:

```sh
# 1. Verify the APK signing certificate matches the fingerprint above
apksigner verify --print-certs xita-v1.0.0-alpha.1-android.apk

# 2. Verify the file SHA-256 digest against SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

---

Designed and built by [Verne Ltd.](https://vernesystems.com)
