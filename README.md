# Kingston KC3000 / FURY Renegade firmware EIFK31.7

Kingston ships firmware for these NVMe drives only through Kingston SSD Manager, a Windows app, and its download server answers 403 from some networks. This is the package the app downloads for drives on EIFK31.6, unchanged: [`EIFK31.7-240703.zip`](EIFK31.7-240703.zip), originally `https://media.kingston.com/support/downloads/EIFK31.7-240703.zip`.

sha256: `d3fb0decfdf4613ea903a42705e4b4c38c5dfa1e63167a91d87e5548e86abb0d`

Kingston's [release notes](https://media.kingston.com/support/downloads/SKC3000_SFYR_EIFK31.7_RN.pdf): "Improved decoding flow to prevent excessive latency found on certain platforms". Models: SKC3000S/512G, SKC3000S/1024G, SKC3000D/2048G, SKC3000D/4096G, SFYRS/500G, SFYRS/1000G, SFYRD/2000G, SFYRD/4000G, SFYRSK/500G, SFYRSK/1000G, SFYRDK/2000G, SFYRDK/4000G.

## Contents

| File | Firmware | sha256 |
|---|---|---|
| `bridge_1` | EIFK31T6 | `e446ed4a87f0dd27d7c9e807bee29ffcadd4acd75f1ff2b4db1f06361cd33fcf` |
| `bridge_2` | EIFK31.7 | `6b5a61645fc518b29be02444808e6573e79f0dbfa577c9c53003a060f982e10a` |
| `EIFK31.7.bin` | EIFK31.7, same file as `bridge_2` | `6b5a61645fc518b29be02444808e6573e79f0dbfa577c9c53003a060f982e10a` |
| `task.ini` | | `a916dfa77e8ea98b4ea986f5df7afabdcd18830d2645b8e225fb46909ac3a55b` |

`task.ini` limits the package to SKC3000/SFYR drives running exactly EIFK31.6 and sets `bridge_fw = bridge_1:bridge_2`: the update goes through the intermediate firmware `bridge_1` first, then EIFK31.7.

## How I flashed it

SFYRD2000G, EIFK31.6 → EIFK31.7, with Kingston SSD Manager in a Windows VM, the drive passed through to it whole over PCIe (vfio-pci). Back on the Linux host the drive reports EIFK31.7.

I have not flashed it with nvme-cli. In [this Arch Linux forum thread](https://bbs.archlinux.org/viewtopic.php?id=300478) an SFYRS1000G flashed with `EIFK31.7.bin` straight over EIFK31.6, without `bridge_1`, disappeared from the BIOS.

## Where the app finds it

Kingston SSD Manager picks the package by the table [`ssd-rules-latest.zip`](https://media.kingston.com/support/downloads/ssd-rules-latest.zip): a regex of the current firmware and the package name. For EIFK31.6 it is `EIFK31.7-240703.zip`.
