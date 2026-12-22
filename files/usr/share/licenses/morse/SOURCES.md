# Hannspree MM8108 firmware inputs

The board profile selects morse-board-config and the three morse-fw-8108 variants.
SHA256SUMS identifies the files under /lib/firmware/morse after installation,
including the contents of upstream links copied as ordinary files.

- [Pinned feed](https://github.com/MorseMicro/morse-feed/tree/fc332b01aa2df952e057efe73763de3ff71cb3b0/essentials) supplies the failsafe override and LICENSE.binaries.
- [Firmware mm8108-2.0.0](https://github.com/MorseMicro/morse-firmware/tree/29fc28b2902ae71648757573caf148152fb31b50) supplies the other files. The attached license matches firmware/LICENSE, bcf/morsemicro/LICENSE and bcf/azurewave/LICENSE as well as both feed license copies.
- The firmware repository directs readers to each vendor's license. This revision has no separate license under bcf/netprisma or bcf/quectel. Check those five files with their suppliers before distribution. The attached license does not establish their terms.

| Installed filename | Source within the firmware repository or feed |
| --- | --- |
| `bcf_aw_hm593.bin` | `bcf/azurewave/bcf_aw_hm593.bin` |
| `bcf_aw_hm593_4v3.bin` | `bcf/azurewave/bcf_aw_hm593_4v3.bin` |
| `bcf_aw_hm677.bin` | `bcf/azurewave/bcf_aw_hm677.bin` |
| `bcf_boardtype_0801.bin` | `bcf/morsemicro/bcf_boardtype_0801.bin` |
| `bcf_boardtype_0802.bin` | `bcf/morsemicro/bcf_boardtype_0802.bin` |
| `bcf_boardtype_0804.bin` | `bcf/morsemicro/bcf_boardtype_0804.bin` |
| `bcf_boardtype_0807.bin` | `bcf/morsemicro/bcf_boardtype_0807.bin` |
| `bcf_boardtype_0a01.bin` | `bcf/azurewave/bcf_boardtype_0a01.bin` |
| `bcf_boardtype_0a02.bin` | `bcf/azurewave/bcf_boardtype_0a02.bin` |
| `bcf_failsafe.bin` | `morse-feed override` |
| `bcf_fgh100maamd.bin` | `bcf/quectel/bcf_fgh100maamd.bin` |
| `bcf_fgh100mabmd.bin` | `bcf/quectel/bcf_fgh100mabmd.bin` |
| `bcf_fgh100mhaamd.bin` | `bcf/quectel/bcf_fgh100mhaamd.bin` |
| `bcf_fgh100mjaamd.bin` | `bcf/quectel/bcf_fgh100mjaamd.bin` |
| `bcf_mf08651_4v3_us.bin` | `bcf/morsemicro/bcf_mf08651_4v3_us.bin` |
| `bcf_mf08651_jp.bin` | `bcf/morsemicro/bcf_mf08651_jp.bin` |
| `bcf_mf08651_us.bin` | `bcf/morsemicro/bcf_mf08651_us.bin` |
| `bcf_mf15457.bin` | `bcf/morsemicro/bcf_mf15457.bin` |
| `bcf_mf28551.bin` | `bcf/morsemicro/bcf_mf28551.bin` |
| `bcf_mm_hl1.bin` | `bcf/morsemicro/bcf_mm_hl1.bin` |
| `bcf_mm_hl1_4v3.bin` | `bcf/morsemicro/bcf_mm_hl1_4v3.bin` |
| `bcf_mm_hl2_ext.bin` | `bcf/morsemicro/bcf_mm_hl2_ext.bin` |
| `bcf_wcx040_fc.bin` | `bcf/netprisma/bcf_wcx040_fc.bin` |
| `mm8108b2-flm-rl.bin` | `firmware/mm8108b2-flm-rl.bin` |
| `mm8108b2-rl.bin` | `firmware/mm8108b2-rl.bin` |
| `mm8108b2-tlm-rl.bin` | `firmware/mm8108b2-tlm-rl.bin` |
