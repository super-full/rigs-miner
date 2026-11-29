# Third-Party Notices

RigsMiner includes and links the following third-party open-source components under their respective permissive licenses. All original copyright notices and license terms are preserved.

## RandomX (v2.0.1)
- **Source:** https://github.com/tevador/RandomX
- **Copyright:** tevador, SChernykh, The Monero Project, and contributors
- **License:** BSD-3-Clause
- Includes Argon2 and BLAKE2 reference components under CC0 (Daniel Dinu, Dmitry Khovratovich, Jean-Philippe Aumasson, Samuel Neves).
- Selected x64 JIT optimizations are derived from BSD-3-Clause RandomX contributions by tevador, SChernykh, and XMRig contributors.

## JSON for Modern C++ (`nlohmann/json` v3.12.0)
- **Source:** https://github.com/nlohmann/json
- **Copyright:** Niels Lohmann and contributors
- **License:** MIT

## OpenSSL (3.x)
- **Source:** https://www.openssl.org/
- **Copyright:** The OpenSSL Project Authors
- **License:** Apache-2.0

## PawnIO & PawnIO.Modules (Windows x64 MSR / RAPL driver support)
- **Driver Source:** https://github.com/namazso/PawnIO (v2.2.0, unmodified Microsoft WHQL-signed driver)
- **Modules Source:** https://github.com/namazso/PawnIO.Modules (v0.2.12, unmodified signed `AMDFamily17` and `IntelMSR` modules)
- **Copyright:** namazso and contributors
- **License:** PawnIO under GPL-2.0-or-later with the upstream independent-module `DeviceIoControl` interface exception (`licenses/LICENSE.PawnIO.GPL-2.0.txt`); PawnIO.Modules under LGPL-2.1-or-later (`licenses/LICENSE.PawnIO-Modules.LGPL-2.1.txt`).
- RigsMiner communicates with the unmodified PawnIO driver solely through its documented `DeviceIoControl` interface for optional hardware MSR prefetch tuning and read-only RAPL power telemetry on Windows.
