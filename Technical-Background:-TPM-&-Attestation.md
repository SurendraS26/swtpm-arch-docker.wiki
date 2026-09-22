Documentation on Trusted Platform Module
========================================

This page covers the theoretical foundations behind `swtpm-arch-docker`


Trusted Platform Module (TPM)
-----------------------------

A **Trusted Platform Module (TPM)** is a dedicated microcontroller designed to secure hardware through integrated cryptographic keys. It is standardized by the **Trusted Computing Group (TCG)** in the TPM 2.0 Library Specification.

A TPM provides:

- **Secure storage** for keys, certificates, and secrets.
- **Platform measurement** via Platform Configuration Registers (PCRs).
- **Remote attestation**, allowing a remote party to verify the integrity of a system.
- **Sealing**, which binds data to a specific platform state.
- **Random number generation** and cryptographic primitives (RSA, ECC, SHA).

In modern systems, TPMs are used for disk encryption (BitLocker, LUKS), Secure Boot, Windows Hello, and measured boot. They are either discrete chips, firmware TPMs (fTPM), or emulated (swtpm).


Software TPM (swtpm)
--------------------

`swtpm` is a software-based TPM 2.0 emulator built on top of `libtpms`. It implements the TPM 2.0 command set and exposes it over a socket (TCP or Unix), which allows tools like `tpm2-tools` to communicate with it exactly as they would with a real TPM.

**Why use swtpm?**

- No physical hardware required.
- Allows development and testing in CI/CD pipelines.
- Useful for prototyping attestation workflows.
- Reproducible environments in Docker or VMs.

The emulator is backed by a state file and exposes two ports:

- **2321** — TPM command server.
- **2322** — Control channel (reset, init, etc.).

Communication uses the **TCTI** (TCG TSS 2.0 Transport Interface) protocol, e.g. `swtpm:host=127.0.0.1,port=2321`.


Platform Configuration Registers (PCRs)
---------------------------------------

PCRs are the core of TPM-based integrity measurement. They are 24 (or more) registers that store cryptographic hashes of software and configuration data.

**Key properties:**

- PCRs cannot be written directly.
- They are updated via `PCR Extend`, which computes `new = hash(old || new_data)`.
- This makes the final value dependent on the entire history of extensions — any change in the sequence produces a different final hash.
- PCRs are reset at boot, and some are reset on DRTM (Dynamic Root of Trust for Measurement) events.

**Standard PCR assignments (TPM 2.0, UEFI systems):**

| PCR | Measures |
|-----|----------|
| 0   | UEFI firmware |
| 1   | UEFI firmware configuration |
| 2   | Option ROMs |
| 3   | Option ROM configuration |
| 4   | MBR / GPT and boot loader |
| 5   | GPT / partition table |
| 6   | Power state transitions |
| 7   | Secure Boot policy |
| 8–15 | Boot loader and OS-specific |
| 16  | Debug |
| 17–22 | DRTM and locality-specific |
| 23  | Application-specific |


Remote Attestation
------------------

Remote attestation allows a remote party (the **verifier**) to check the integrity of a system (the **prover**) using TPM-generated evidence.

**Flow:**

1. The verifier sends a random **nonce** to the prover.
2. The prover uses the TPM to generate a **quote** over selected PCRs, signed with an **Attestation Identity Key (AIK)**.
3. The quote includes the PCR values and the nonce.
4. The verifier checks the signature, the nonce freshness, and compares the PCR values against known-good measurements.
5. If they match, the system is considered trustworthy.

This mechanism is the foundation of technologies like:

- **Measured Boot**
- **Confidential Computing** (Intel TDX, AMD SEV)
- **Zero Trust architectures**
- **Secure enclaves and AI agent integrity verification**


References
----------

- TCG TPM 2.0 Library Specification — https://trustedcomputinggroup.org/resource/tpm-library-specification/
- swtpm — https://github.com/stefanberger/swtpm
- libtpms — https://github.com/stefanberger/libtpms
- tpm2-tools — https://github.com/tpm2-software/tpm2-tools
- TCG TSS 2.0 TCTI — https://github.com/tpm2-software/tpm2-tss
