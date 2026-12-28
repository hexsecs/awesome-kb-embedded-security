# Log

## [2026-11-01] init | Embedded Security (Awesome KB) created

Knowledge base created at the owner's direction ("Make the awesome-kb
for my awesome embedded security list"), following the network's
established pattern (hexsecs/awesome-kb-automotive-security): OpenShelf
`awesome` profile, the source list hexsecs/awesome-embedded-security as
canon, an ingester adapted from the automotive KB's (two-level
`##`/`###` category grammar; tolerance for the list's marker tokens),
standalone GitHub Pages render via the registry builder pinned at an
exact commit, and registry registration. Initial ingest brings every
list entry in as a stub page; deepening follows in slices.

## [2026-11-02] adopt | OpenShelf spec 1.4 adoption: uid backfill + restamp

Minted the KB `uid` and a `uid` for all 253 pages with `openshelf uid`
(the spec 1.4 adoption path, SPEC §4.1), restamped kb.yaml
`openshelf: "0.1"` → `"1.4"`, and taught tools/ingest.py the uid
lifecycle: mint on stub creation, preserve verbatim on rewrites.
Gates: ingest ×2 idempotent (0/0/0), `openshelf lint --strict` clean;
wiki diff is exactly one added `uid:` line per page.

## [2026-11-16] tooling | link_mine.py: mined `related:` cross-links for every entity page

The ingester creates each page as an island (no `related:`), and until
now links appeared only where a deepening pass wrote them by hand —
in this KB, nowhere: all 285 entity pages carried zero cross-links.
tools/link_mine.py is the missing machine pass: it scores page pairs
from title/summary token overlap (IDF-weighted), category, resource
org, and title mentions, and writes the strongest relations as a
reciprocal `related:` block (an author-owned field the ingester
preserves verbatim, verified: ingest reports 0/0/0 after mining).
First run: 284 pages linked, average 5.4 related per page, one page
(embeddedsecurity-io, a list-of-lists) with no qualifying relation.
The daily ingest sync now runs the miner after ingest so new stubs
land linked and neighbours gain the reciprocal link in the same
commit. Concept candidates are mined separately by
tools/concept_scan.py and filed as gated issues, never auto-built.

## [2026-11-23] scan | Weekly concept scan: no new candidates filed

`tools/concept_scan.py --min-pages 5 --top 25` over 290 entity pages / 0
existing concepts: 25 candidates, 0 filed, 25 declined. The five prior
filings are still open (issues #2-#6: USB, board-level debug & bus
interfaces, side-channel, TPM, SDR) and the rest were declined in issue
#7 with revisit triggers — none met this week: arm 18 (was 17), ble 12
(unchanged), cortex-m 8, esp32 8 / flipper zero 6 (combined
commodity-hardware trigger not met — counts not roughly doubled), qemu 6
(unchanged), x86 8, risc-v 7, mips 6, mifare 5, mqtt 5, gdb 5, fpga 5;
new below-bar entries afl 5, cli 5, mcu 5 (single-tool families / generic
vocabulary). No link pass in this job — links are maintained inside the
daily ingest sync.

## [2026-11-30] scan | Weekly concept scan: no new candidates filed

`tools/concept_scan.py --min-pages 5 --top 25` over 296 entity pages / 0
existing concepts: 25 candidates, 0 filed, 25 declined. The five prior
filings are still open (issues #2-#6: USB, board-level debug & bus
interfaces, side-channel, TPM, SDR); covered by them: jtag 13, uart 8,
i2c 7, spi 7. Declines, revisit triggers in issue #7 none met: arm 18,
ble 13 (trigger needs a wireless-stack synthesis spanning BLE/Zigbee/
Z-Wave), cortex-m 8, esp32 8 / flipper zero 6 (combined commodity-
hardware trigger not met — counts not roughly doubled), x86 8, risc-v 7,
mifare 6, mips 6, qemu 6 (emulation-substrate watch continues, still
below the ~8 bar), usa 6, bare-metal 7, afl 5, cli 5, fpga 5, gdb 5,
mcu 5. No link pass in this job — links are maintained inside the
daily ingest sync.

## [2026-12-07] scan | Weekly concept scan: no new candidates filed

`tools/concept_scan.py --min-pages 5 --top 25` over 314 entity pages / 0 existing concepts: 25 candidates, 0 filed, 25 declined. The five prior filings are still open (issues #2-#6: USB, board-level debug & bus interfaces, side-channel, TPM, SDR); covered by them: usb 14, jtag 13, uart 8, i2c 7, spi 7, side-channel 10, tpm 8, sdr 9. Declines, revisit triggers in issue #7 none met: arm 19, ble 14 (wireless-stack synthesis spanning BLE/Zigbee/Z-Wave still absent), cortex-m 8, esp32 8 / flipper zero 6 (combined commodity-hardware trigger not met — counts unchanged), x86 8, risc-v 8, mips 7, qemu 6 (emulation-substrate watch continues, still below the ~8 bar), bare-metal 7, mifare 6, afl 5, api 5. Venue/geographic tokens: hardwear usa talk 9, hardwear usa 9, usa 12. New below-bar entry: wi-fi 7 (wireless-protocol facet). No link pass in this job — links are maintained inside the daily ingest sync.

## [2026-12-14] scan | Weekly concept scan: no new candidates filed

`tools/concept_scan.py --min-pages 5 --top 25` over 331 entity pages / 0 existing concepts: 25 candidates, 0 filed, 25 declined. The five prior filings are still open (issues #2-#6: USB, board-level debug & bus interfaces, side-channel, TPM, SDR); covered by them: usb 16, jtag 13, uart 8, i2c 7, spi 7, side-channel 11, tpm 9, sdr 9. Declines, revisit triggers in issue #7 none met: arm 19, ble 16 (wireless-stack synthesis spanning BLE/Zigbee/Z-Wave still absent — growth is inside the existing Bluetooth/BLE category), cortex-m 8, esp32 10 / flipper zero 6 (combined commodity-hardware trigger not met — counts have not roughly doubled from 7/5), x86 9, risc-v 8, mips 7, qemu 7 (emulation-substrate watch continues, still below the ~8 bar), wi-fi 7, mcu 6, mifare 6. Venue/geographic tokens: hardwear usa talk 9, hardwear usa 9, usa 12. New below-bar entries: uefi 7 (revisit if it reaches ~8 with a firmware-trust synthesis distinct from the TPM filing), rp2040 6 (platform facet; revisit with the combined commodity-hardware candidate). No link pass in this job — links are maintained inside the daily ingest sync.

## [2026-12-21] scan | Weekly concept scan: no new candidates filed

`tools/concept_scan.py --min-pages 5 --top 25` over 356 entity pages / 0 existing concepts: 25 candidates, 0 filed, 25 declined. The five prior filings are still open (issues #2-#6: USB, board-level debug & bus interfaces, side-channel, TPM, SDR); covered by them: usb 17, jtag 14, uart 9, spi 9, i2c 7, side-channel 12, tpm 11, sdr 9. Declines, revisit triggers in issue #7 none met: arm 20, ble 17 (wireless-stack synthesis spanning BLE/Zigbee/Z-Wave still absent — zigbee 7 is new to the table but below the ~8 bar, z-wave has 1 page, and growth remains inside the existing Bluetooth/BLE, Zigbee / Z-Wave, Wi-Fi Tools and NFC and RFID categories), cortex-m 8, esp32 10 (combined commodity-hardware trigger not met — esp32 has not roughly doubled from 7 and flipper zero dropped out of the top 25), x86 9, risc-v 9, mips 7, qemu 7 (emulation-substrate watch continues, still below the ~8 bar), wi-fi 8 (at the count bar but a protocol facet restating the Wi-Fi Tools category; revisit only as part of a wireless-stack synthesis), uefi 7 (revisit if it reaches ~8 with a firmware-trust synthesis distinct from the TPM filing), api 7, mcu 7. New below-bar entries: nfc 7, zigbee 7 (protocol facets with existing categories; revisit with the wireless-stack candidate). Venue/geographic tokens: hardwear usa talk 9, hardwear usa 9, usa 12. No link pass in this job — links are maintained inside the daily ingest sync.

## [2026-12-28] scan | Weekly concept scan

`tools/concept_scan.py --min-pages 5 --top 25` over 381 entity pages / 0 existing concepts: 25 candidates, 1 filed, 24 declined. Filed: [Concept candidate: UEFI firmware semantics reconstruction (gated)](https://github.com/hexsecs/awesome-kb-embedded-security/issues/9) — uefi reached 8 pages, meeting the revisit trigger recorded 2026-12-14/21 (~8 with a firmware-trust synthesis distinct from the TPM filing); stub-level evidence flagged, build gate names behemoth, cert-uefi-parser, fwhunt, uefitool, and vulhunt reaching `full` first. The five prior filings are still open (issues #2-#6: USB, board-level debug & bus interfaces, side-channel, TPM, SDR); covered by them: usb 19, jtag 14, uart 9, spi 10, i2c 7, side-channel 15, tpm 11, sdr 9. Declines, revisit triggers in issue #7 none met: arm 21, ble 18 (wireless-stack synthesis spanning BLE/Zigbee/Z-Wave still absent), cortex-m 8, esp32 10 (combined commodity-hardware trigger not met — esp32 has not roughly doubled from 7 and flipper zero remains out of the top 25), x86 9, risc-v 10, wi-fi 9 (protocol facet restating the Wi-Fi Tools category; revisit only as part of a wireless-stack synthesis), api 8 and mcu 9 (generic vocabulary; revisit only with a named synthesis claim), fpga 7 (below the ~8 bar; revisit if it grows with a synthesis beyond the platform facet). Venue/geographic tokens: hardwear usa talk 9, hardwear usa 9, usa 12, hardwear netherlands talk 7, hardwear netherlands 7, netherlands talk 7. No link pass in this job — links are maintained inside the daily ingest sync.
