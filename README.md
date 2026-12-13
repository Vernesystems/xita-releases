# xita-releases

Public Android downloads for XITA. This repo holds binaries, checksums and release notes only; the source is private.

Every APK here is signed with the XITA release key, whose certificate SHA-256 is:

`52:06:21:BD:F0:67:CC:8E:4B:86:AC:F3:36:30:56:FF:F0:30:E9:6F:8A:3C:2E:94:8F:75:4F:B7:39:CC:3C:86`

To check a download, run `apksigner verify --print-certs <file>.apk` and compare its certificate with the one above. Then compare the file's SHA-256 with `SHA256SUMS.txt` in the release.
