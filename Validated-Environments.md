This page documents the cross-platform validation of `swtpm-arch-docker`.

Windows via WSL2
----------------
Ubuntu 26.04 LTS running under WSL2 on Windows with Docker Desktop.

![Windows](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/windows.png)

Ubuntu
------
Ubuntu running natively with Docker.

![Ubuntu](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/ubuntu.png)

Raspberry Pi 4B
---------------
Raspberry Pi arm64 build running natively on real hardware.

![Raspberry Pi Build](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/rpi1.jpg)

TCTI verification over SSH.

![Raspberry Pi TCTI](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/rpi2.jpg)

Live PCR read loop confirming the reset state.

![Raspberry Pi PCR](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/rpi3.jpg)

Kali Linux
----------
Kali rolling Qemu/KVM Virtual Machine penetration testing oriented distro.

![Kali](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/kali.png)

Debian
------
Debian 13 (trixie) running inside a QEMU/KVM VM.

![Debian](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/debian.png)

Fedora
------
Fedora 44 Workstation running inside a QEMU/KVM VM.

![Fedora](https://raw.githubusercontent.com/SurendraS26/swtpm-arch-docker/refs/heads/main/screenshots/fedora.png)


References
----------
- Project repo — https://github.com/SurendraS26/swtpm-arch-docker
- SWTPM — https://github.com/stefanberger/swtpm
- libtpms — https://github.com/stefanberger/libtpms
- tpm2-tools — https://github.com/tpm2-software/tpm2-tools
- TCG TPM 2.0 Library Specification — https://trustedcomputinggroup.org/resource/tpm-library-specification/