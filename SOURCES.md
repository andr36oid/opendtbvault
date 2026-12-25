# Sources

Every file in this repo was collected from the places below. Device trees describe hardware and almost all
of them come from the Linux kernel or U-Boot, which are GPL-2.0 (mainline device trees are often GPL-2.0
or MIT). Credit goes to the people who wrote and shared them. Each group below says where the files came
from and which OS folder they sit in (the second level of the tree: `<console>/<os>/`).

The `source_group` column of index.tsv names the group of every file, and `upstream_path` says where in
the source it was found.

## dArkOSen

- Source: https://github.com/djparentx/dArkOSen-R36S
- Version: commit 28f5427f7ae953ee6e813618705baf569fef0f27
- Taken: boot/dtb (r36s/, clone/, soysauce/): kernel and U-Boot DTBs per console folder
- Files here: 114, in OS folders `dArkOSen` (114)
- Licence: GPL-2.0 (Linux kernel / U-Boot device trees)

## dArkOSen release images

- Source: https://github.com/djparentx/dArkOSen-R36S/releases
- Version: images dArkOSen_R36_10152026, 10312026, 11112026 and update zip 10152026
- Taken: BOOT partition DTBs and the DTBs inside the U-Boot area, only files not already in the repo
- Files here: 33, in OS folders `dArkOSen` (33)
- Licence: GPL-2.0

## dArkOSRE

- Source: https://github.com/southoz/dArkOSRE-R36
- Version: commit 3f372c85aa53a26b265c3dc0c2661ec0fae5faf0
- Taken: files/BOOT/dtb and the default files at the top of BOOT
- Files here: 97, in OS folders `dArkOSRE` (97)
- Licence: GPL-2.0

## christianhaitian/linux (the dArkOS kernel)

- Source: https://github.com/christianhaitian/linux
- Version: branch rg351 commit 14c877ff3390cc41bc7ed35af0d168a8c04ab639, branch odroidgoA-4.4.y commit daf063fc503be035a3df68ad59209ee62c57cfc9
- Taken: arch/arm64/boot/dts/rockchip rk3326-* and px30-* DTS source files (not compiled, the include tree is not here)
- Files here: 81, in OS folders `dArkOS` (81)
- Licence: GPL-2.0

## arkos4clone

- Source: https://github.com/lcdyk0517/arkos4clone
- Version: commit 2656e5b6c063dd16badd1f7642752f0b280dbdd3; newer files from commit 6ecaf5ba4f3e9bae068c6f4ba8f7bbfe6cdc535a (2026-12-23)
- Taken: boot/dArkOS/consoles: 4.4 and 5.10 DTB per console
- Files here: 193, in OS folders `dArkOS-arkos4clone` (193)
- Licence: GPL-2.0

## ArkOS4Clone and dArkOS4Clone release images

- Source: https://github.com/lcdyk0517/arkos4clone/releases
- Version: images ArkOS4Clone-20261008 and dArkOS4Clone-20261008
- Taken: DTBs not already in the repo (BOOT consoles/ and U-Boot area)
- Files here: 3, in OS folders `ArkOS-arkos4clone` (3)
- Licence: GPL-2.0

## AeolusUX R36S-DTB

- Source: https://github.com/AeolusUX/R36S-DTB
- Version: commit c2cceda38df84d872328d596aeff2646b1a56dc3
- Taken: R36S Panel 0-6, Panel 4-V22, R46H, RGB20S DTBs and DTS
- Files here: 51, in OS folders `ArkOS` (51)
- Licence: the repo README says CC BY-NC-ND 4.0; the device trees themselves derive from GPL-2.0 sources

## ArkOS release image

- Version: image ArkOS_R35S-R36S_v2.0_11072025_MultiPanel
- Taken: DTBs not already in the repo
- Files here: 1, in OS folders `ArkOS` (1)
- Licence: GPL-2.0

## EE-Clones-DTB

- Source: https://github.com/Vi-K36/EE-Clones-DTB
- Version: commit 73fb2cf
- Taken: stock and ArkOS DTBs per clone console
- Files here: 110, in OS folders `ArkOS` (16), `Gamely-Code` (14), `Refresh-Rate-Fix-by-mcasoo` (2), `stock` (78)
- Licence: GPL-2.0 (no licence file in the repo)

## Andr36oid-dtb-for-Clones

- Source: https://github.com/K4uanGP/Andr36oid-dtb-for-Clones
- Version: commit 316effe
- Taken: community andr36oid DTBs for clone consoles
- Files here: 11, in OS folders `andr36oid-community` (11)
- Licence: GPL-2.0

## R36S-K36-DTB-PATCH

- Source: https://github.com/immo2n/R36S-K36-DTB-PATCH
- Version: commit cdd88b8
- Taken: patched K36 DTBs and the stock rf3536k3ka DTS
- Files here: 3, in OS folders `dArkOS-arkos4clone-patched` (2), `stock` (1)
- Licence: GPL-2.0

## R36S-V30-DTB

- Source: https://github.com/basyair7/R36S-V30-DTB
- Version: commit 9ea3ca4
- Taken: R36S V30 DTBs
- Files here: 10, in OS folders `ArkOS` (10)
- Licence: GPL-2.0

## ROCKNIX

- Source: https://github.com/ROCKNIX/distribution
- Version: boot files of a build with a kernel dated 2025-07-05
- Taken: mainline DTBs and overlays not already in the repo
- Files here: 36, in OS folders `ROCKNIX` (36)
- Licence: GPL-2.0 or MIT (mainline Linux device trees)

## Armbian images for the R36S

- Version: images armbian-r36s-noble-xfce and armbian-r36s-bookworm-xfce (kernel 6.12.32)
- Taken: ScreenFiles panel DTBs from the FAT partition and every DTB in /boot/dtb of the root file system
- Files here: 167, in OS folders `Armbian` (167)
- Licence: GPL-2.0 or MIT (mainline Linux device trees)

## BadgeOS

- Version: release image
- Taken: rk3326-r36s.dtb
- Files here: 1, in OS folders `BadgeOS` (1)
- Licence: GPL-2.0

## stock firmware images

- Version: RG28XX V1.1.3, Mini 28 V2.1, a D-28S eMMC backup
- Taken: DTBs found in the bootloader, boot and resource areas
- Files here: 16, in OS folders `stock` (16)
- Licence: vendor files, shared for reference

## files shared by console owners

- Taken: stock and CFW DTBs sent in by owners
- Files here: 25, in OS folders `dArkOSRE` (7), `EmuELEC` (1), `ROCKNIX` (1), `stock` (16)
- Licence: vendor or CFW files, shared for reference

## files sent to andr36oid

- Taken: stock DTBs sent by owners of the consoles
- Files here: 9, in OS folders `stock` (9)
- Licence: vendor files, shared for reference

## issue reports

- Taken: DTBs attached to issue reports (stock, CFW and fixed versions)
- Files here: 250, in OS folders `andr36oid-community` (1), `ArchR` (3), `ArkOS` (40), `ArkOS-arkos4clone` (1), `Aurknix` (1), `dArkOS-arkos4clone` (1), `dArkOS-arkos4clone-patched` (5), `dArkOSRE` (3), `JELOS` (1), `ROCKNIX` (1), `stock` (59), `unknown-system` (134)
- Licence: vendor or CFW files, shared for reference

## other files

- Taken: DTBs whose origin was not recorded when they were collected
- Files here: 11, in OS folders `ArkOS` (1), `ROCKNIX` (1), `unknown-system` (9)
- Licence: unknown, shared for reference

## ArkOS-G80CA-MB

- Source: https://github.com/southoz/ArkOS-G80CA-MB
- Version: commit bba59ab8926a18bdb5fb68a044fca1d79ec8d1ba (2026-01-22)
- Taken: ArkOS DTBs for the G80CA-MB V1.2 with panel 8 and panel 9
- Files here: 4, in OS folders `ArkOS` (4)
- Licence: GPL-2.0

## arkos4clone DTB tool page

- Source: https://github.com/lcdyk0517/lcdyk0517.github.io
- Version: commit 4adf7de25d92af32e7c6e09a028d8544a302dc61 (2026-11-24)
- Taken: images/: stock DTBs in folders named after the marking on the board
- Files here: 14, in OS folders `stock` (14)
- Licence: vendor files, shared for reference

## AeolusUX K36-DTB and ArkOS-K36

- Source: https://github.com/AeolusUX/K36-DTB
- Version: commit 2a3b134b60158bf8de9b6967e430295e3942da70 (2026-03-24)
- Taken: K36 and clone DTBs per panel
- Files here: 16, in OS folders `ArkOS` (16)
- Licence: GPL-2.0

## ArkOS (christianhaitian)

- Source: https://github.com/christianhaitian/arkos
- Version: commit dedf42784e4e3646413c029f0efdedc093cb4b86 (2025-08-01)
- Taken: DTBs from the repo
- Files here: 8, in OS folders `ArkOS` (8)
- Licence: GPL-2.0

## dArkOS (christianhaitian)

- Source: https://github.com/christianhaitian/dArkOS
- Version: commit e15a55d21c179338f93b5bb81a0ed5b4e3f868e4 (2026-12-20)
- Taken: DTBs from the BOOT partition of the release images
- Files here: 23, in OS folders `dArkOS` (23)
- Licence: GPL-2.0

## christianhaitian/RG353VKernel (the ArkOS and dArkOS kernel for RK3566)

- Source: https://github.com/christianhaitian/RG353VKernel
- Version: commit 93faf7329ef92772ee048b594c773d2500850bdc (2026-02-21)
- Taken: device tree source files of the RG353 series and the RK2023
- Files here: 5, in OS folders `dArkOS` (5)
- Licence: GPL-2.0

## Arch-R

- Source: https://github.com/archr-linux/Arch-R
- Version: commit 7445bfe5d0fb54eb3b2ad07f7f47e08f49bfcddb (2026-12-22)
- Taken: DTBs and panel overlays
- Files here: 19, in OS folders `ArchR` (19)
- Licence: GPL-2.0 or MIT (mainline Linux device trees)

## AmberELEC

- Source: https://github.com/AmberELEC/AmberELEC
- Version: commit 6564772b54d11ee1baba9e5c937d839829405c80 (2026-10-16)
- Taken: DTBs from the BOOT partition of the release images, device tree source files from its kernels (AmberELEC/kernel_rg351 and kernel-rk356x)
- Files here: 29, in OS folders `AmberELEC` (29)
- Licence: GPL-2.0

## EmuELEC

- Source: https://github.com/EmuELEC/EmuELEC
- Taken: DTBs from the BOOT partition of the release images
- Files here: 2, in OS folders `EmuELEC` (2)
- Licence: GPL-2.0

## Batocera

- Source: https://github.com/batocera-linux/batocera.linux
- Version: commit 7e5e22d28d5ff08fae5d332bbcb2679207eb2300 (2026-12-25)
- Taken: device tree source files for RK3326 and RK3566 handhelds
- Files here: 26, in OS folders `Batocera` (26)
- Licence: GPL-2.0 or MIT (Linux device trees)

## KNULLI

- Source: https://github.com/knulli-cfw/distribution
- Version: commit ab3a6809286b3cff1648fb8c96a0200bc869beb6 (2026-06-16)
- Taken: device tree source files for RK3326 and RK3566 handhelds
- Files here: 8, in OS folders `KNULLI` (8)
- Licence: GPL-2.0 or MIT (Linux device trees)

## UnofficialOS

- Source: https://github.com/RetroGFX/UnofficialOS
- Taken: DTBs from the release images
- Files here: 31, in OS folders `UnofficialOS` (31)
- Licence: GPL-2.0 or MIT (Linux device trees)

## JELOS

- Source: https://github.com/JustEnoughLinuxOS/distribution
- Version: commit d4d7335a5ca18fc216a29712d5c6cecfb86147d2 (2024-02-06)
- Taken: device tree source files from its kernels (rk3326-kernel and rk356x-kernel)
- Files here: 15, in OS folders `JELOS` (15)
- Licence: GPL-2.0

## MustardOS (muOS)

- Source: https://github.com/MustardOS/roux
- Version: commit 859c265f006ba81bbbaefd1bd8491b63a9334b4b (2026-12-24)
- Taken: DTBs of the RK3326 and RK3562 handhelds it supports
- Files here: 5, in OS folders `MustardOS` (5)
- Licence: GPL-2.0

## dArkOS for RK3562 handhelds

- Source: https://github.com/llj503/dArkOS4RK3562
- Version: commit 10f5c7b68288e33ca2cbc4f83a69cce5eb7885d9 (2026-06-24)
- Taken: DTBs of the RG43, RG52 Mini, XF55H and NGP45HT, and of bmdhacks/dArkOS_rg52mini
- Files here: 8, in OS folders `dArkOS` (8)
- Licence: GPL-2.0

## other GitHub repositories

- Taken: stock and changed DTBs from small repositories, `upstream_path` names the repository and the file
- Files here: 44, in OS folders `andr36oid-community` (2), `ArkOS` (17), `ArkOS-arkos4clone` (2), `dArkOS` (1), `dArkOS-arkos4clone` (1), `dArkOS-arkos4clone-patched` (1), `dArkOSen` (8), `Gamely-Code` (1), `ROCKNIX` (3), `stock` (7), `unknown-system` (1)
- Licence: vendor or CFW files, shared for reference

## andr36oid

- Source: https://github.com/andr36oid
- Version: Season 4.1 (beta1224a, released 2026-12-24)
- Taken: the kernel DTB and the U-Boot logo DTB of every console profile. A few consoles without a profile of their own keep the kernel DTB of the November test build (kernel 5.10 candidate 12)
- Files here: 134, in OS folders `andr36oid` (134)
- Licence: GPL-2.0

## OS folder names

- `stock`: the firmware the console shipped with (also "original SD" and "stock SD" files)
- `AmberELEC`, `ArchR`, `ArkOS`, `Armbian`, `Aurknix`, `BadgeOS`, `Batocera`, `dArkOS`, `dArkOSen`, `dArkOSRE`, `EmuELEC`,
  `JELOS`, `KNULLI`, `MustardOS`, `ROCKNIX`, `UnofficialOS`: that CFW
- `ArkOS-arkos4clone`, `dArkOS-arkos4clone`: the arkos4clone builds of ArkOS and dArkOS
- `dArkOS-arkos4clone-patched`: arkos4clone DTBs with a community patch
- `andr36oid`, `andr36oid-community`: andr36oid, and DTBs others made for it
- `darkos4all`, `unknown-system`: from an issue report, the CFW named there or none

A folder below that, such as `arkos4clone-55` or `Arch-R-101`, is the project and number of the issue the file is from.
