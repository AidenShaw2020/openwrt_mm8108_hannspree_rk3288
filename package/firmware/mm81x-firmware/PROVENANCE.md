# MM8108 firmware

All three payloads are byte-identical to the files added by [Morse Micro to OpenWrt](https://github.com/MorseMicro/openwrt/commit/5f0ee58e89d1e7e3d80703cc55f5c5a5dbeda964).
The upstream recipe declared BSD-3-Clause without a license file. Do not rely on that metadata alone for the vendor binaries.

The firmware and MF15457 BCF also match [Morse Micro 1.16.4](https://github.com/MorseMicro/morse-firmware/tree/68fcf18643b0fe12d1ff73ad03089b8c0b7d2979). That revision carries identical binary distribution terms in firmware/LICENSE and bcf/morsemicro/LICENSE. A verbatim copy is installed alongside this notice. Use the complete, unchanged software only with supported Morse Micro HaLow hardware and preserve notices.

The failsafe BCF was found in the vendor OpenWrt commit. Its separate board-specific terms were not independently confirmed. Verify them before publishing a hardware image.

## Source downloads

This optional package downloads all three original files from the vendor
commit above. OpenWrt caches them in DL_DIR with the prefix
`mm81x-5f0ee58e89d1-`. For offline builds put your authorized files there
using that prefix and the names below. Preparation checks SHA-256 again
before installation. The installed names and board links are unchanged.

The Hannspree profile uses the [Morse feed and board overlay](../../../files/usr/share/licenses/morse/)
instead. Its failsafe BCF has different bytes. Do not interchange the two sets.

## SHA-256

- bcf_failsafe.bin — 3ea09b433f20bb423c6a897f9bc83ac767a8c03618916c3ffb80646d0aa54571
- bcf_mf15457.bin — 60d66d5df39066c9b1bb08577b1de3d65b140a14d22ec1d70732dfd6c9622db5
- mm8108b2-rl.bin — db052f98380d43c99331e0e6efbceec4ae96aea57ec96c0d0d1d33b1c16c899c
