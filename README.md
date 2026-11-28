# EFI Hackintosh Big Sur for Lenovo IdeaPad 130-14IKB

EFI folder and instructions for running **macOS Big Sur** on a **Lenovo IdeaPad 130-14IKB** (hackintosh).

## Contents

- OpenCore/Clover style EFI configuration (see the repo files)
- Notes and links in the README

## Hardware Target

- Laptop: Lenovo IdeaPad 130-14IKB
- macOS version: Big Sur

## Usage

Clone or download the repo, mount your EFI partition, and copy the EFI folder over:

```bash
git clone https://github.com/maybeenang/efi-hackintosh-bigsur-lenovo-ideapad-130-14IKB.git
```

Then follow the standard hackintosh guide for your bootloader, adjusting kexts/ACPI patches to your exact hardware revision. USB port mapping and BIOS settings are usually required; consult the OpenCore install guide.

## Warning

Hackintosh setups are hardware specific. Always back up your data and verify BIOS compatibility before attempting an install. Neither macOS nor hackintoshing on unsupported hardware is supported by Apple.

## License

No license declared.
