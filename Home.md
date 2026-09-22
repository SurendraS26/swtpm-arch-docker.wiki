Welcome to swtpm-arch-docker Wikipage.
--------------------------------------

- Github: **SurendraS26** (-_-)
- Checkout: https:github.com/SurendraS26/swtpm-arch-docker

> This page documents cross-platform testing of `swtpm-arch-docker`an Arch Linux based container image that ships a ready-to-go **Software TPM (SWTPM)**, exposed over TCP TCTI so that any TPM2 tool can talk to it without touching the real hardware.

---

Trusted Platform Module
=======================
It is a secure crypto processor used to store keys, measure boot state (PCR's), and provide hardware-backed attestation. These are phsysical chips or firmware modules soldered to the motherboard.

`swtpm` is a software based TPM emulator backed by `libtpms`, which speaks the same TCTI protocol `swtpm:host=<ip>,port=<port>` that `tpm2-tools` and real applications except and use them to store cryptographic keys.

| Port | Purpose |
|------|---------|
|`2321`| TPM command server |
|`2322`| Control channel |

> This image packages that emulator inside Arch Linux, so it can be dropped into any Docker host.

---

