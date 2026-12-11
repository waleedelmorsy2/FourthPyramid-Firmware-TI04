# FourthPyramid TI04 firmware

Verified firmware files for this module. Every file below was checked with SHA-256
against the pin embedded in the vendor tool for this module before inclusion.

## Files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `TI04-fingerprints.json` | 834 | `6691242ede43b26cac65df4459cb2cb38322fb65e8356bcfd8124baa0a4b80b2` |
| `HORUS-kernel.fit` | 4444160 | `35441750f10ecd3b9b27aaca193ea42bee68b2ae7b9848b39f7cb591cd558081` |
| `HORUS-rootfs.squashfs` | 8869872 | `a8912c5c4410d888395d76ffc66d7199baa3e298a5d365b09e6c9757837f2198` |
| `BASEM-kernel.fit` | 4952064 | `7658adfd5f60efff1cc638be71b2033ce72aa5fccffad9b60ef355a3df1d2698` |
| `BASEM-rootfs.squashfs` | 7498158 | `bda6045d03d6008955d848f5e077ebadd83c6f1fda86510a792408a3f076b630` |
| `BASEM-39-60-133.ubi` | 13238272 | `796657219bd3893a2a66c88707af3670dcbf788ce8b41eb45007a63a39685dd3` |
| `HORUS-35-70-127.ubi` | 14942208 | `68d91e8fef70aa4bdd1a6ac92ff78adee8f20cc16bf5a069bfcc2f36ee9ffd4d` |

## Embedded / additional verified files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `embedded/compat-boot.bin` | 524288 | `2d7028a2ef3d7cc4f3a8b90a254666d75ce81c4539702da22237e00924467178` |
| `embedded/compat-mibib.bin` | 131072 | `0aa5aa693b758e4e8d4f0e7a2263fcf983b2c34aceb482e5f74f732a04e96371` |

## Provenance & notes

Source: secure transport, revision server-only-20261102, assets ti04-<id>.
Pins: firmware_pins.FILES, dual_bank.IMAGES, fingerprint_pin.FILES inside TI04.exe.
embedded/compat-*.bin are embedded boot/MIBIB partitions, pins from migration128_pins.

Total size: 54600928 bytes. Largest file: 14942208 bytes.
Verify with: `sha256sum -c SHA256SUMS.txt`
