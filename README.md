# RigsMiner

High-performance **CPU & NVIDIA GPU** cryptocurrency miner for **Windows x64**, **Linux x64**, and **HiveOS**.

> **Official distribution repository.** This repository publishes verified precompiled releases, configuration templates, and user documentation. Source code is proprietary and external pull requests are not accepted.

---

## Supported Algorithms & Dev Fee

| Algorithm | CLI Value | Hardware | Dev Fee |
| --- | --- | --- | --- |
| RandomX (Monero, Zephyr, etc.) | `randomx` / `rx/0` | CPU (x64) | **1.0%** |
| RandomX v2 | `rx/2` | CPU (x64) | **1.0%** |
| Zecnero (ZMR) | `randomzecnero` / `rx/zecnero2` | CPU (x64) | **1.0%** |
| Autolykos2 (Ergo) | `autolykos2` / `ergo` | NVIDIA GPU (GTX 10xx – RTX 50xx, 8 GB+ VRAM) | **1.0%** |
| Octopus (Conflux CFX) | `octopus` / `cfx` | NVIDIA GPU (RTX 20xx – RTX 50xx, 10 GB+ VRAM) | **1.0%** |
| TenQ (Tenrai TRAI) | `tenq` / `tenrai` / `trai` | NVIDIA GPU (RTX 30xx / 40xx / 50xx) | **1.0%** |

- **Automatic TCP / SSL (TLS) & Stratum V2 detection:** paste any pool address (`host:port`, `stratum+tcp://...`, `stratum+ssl://...`, `stratum+tls://...`, or `stratum2+tls://...` for Tenrai Stratum V2 TLS 1.3) and RigsMiner automatically selects the right transport without requiring `--tls` (explicit `--tls` / `--no-tls` remain supported).
- Supports running **CPU (RandomX / Zecnero)** and **GPU (Autolykos2 / Octopus / TenQ)** instances simultaneously on the same machine.
- In mixed GPU rigs on **Octopus**, GPUs with insufficient VRAM (e.g. 8 GB cards) are skipped cleanly without stopping compatible 10 GB+ GPUs.
- The 1.0% developer fee runs a 60-second round at startup and once every 100 minutes of active mining (60 s dev / 5,940 s user). Initialization, pauses, and reconnect waits never count toward the fee.

---

## Downloads

Download the latest release and verify integrity with `SHA256SUMS.txt` from the [Releases](https://github.com/super-full/rigs-miner/releases/latest) page:

- **Windows x64:** `rigsminer-1.6.1-windows-x64.zip`
- **Linux x64:** `rigsminer-1.6.1-linux-x64.tar.gz`
- **HiveOS Custom Miner:** `rigsminer-1.6.1.tar.gz`
- **Checksums:** `SHA256SUMS.txt`

---

## Quick Start

### Windows x64

1. Extract `rigsminer-1.6.1-windows-x64.zip`.
2. Edit the included `.bat` templates or run directly:

```bat
REM CPU — RandomX
rigsminer.exe --algo randomx --pool YOUR_POOL:PORT --wallet YOUR_WALLET --worker rig1

REM CPU — Zecnero (ZMR)
rigsminer.exe --algo randomzecnero --pool YOUR_ZECNERO_POOL:PORT --wallet YOUR_ZECNERO_WALLET.rig1 --huge-pages

REM NVIDIA GPU — Autolykos2 (Ergo)
rigsminer.exe --algo autolykos2 --pool YOUR_ERGO_POOL:PORT --wallet YOUR_ERGO_WALLET --worker rig1 --gpus 0

REM NVIDIA GPU — Octopus (Conflux CFX)
rigsminer.exe --algo octopus --pool YOUR_CFX_POOL:PORT --wallet YOUR_CFX_WALLET --worker rig1 --gpus 0

REM NVIDIA GPU — TenQ (Tenrai TRAI, Stratum V2 TLS)
rigsminer.exe --algo tenq --pool stratum2+tls://YOUR_TRAI_POOL:PORT --wallet YOUR_TRAI_WALLET.rig1
```

> Run as **Administrator** for automatic Huge Pages, MSR optimization, and GPU clock/power controls (all settings are automatically restored on exit).

### Linux x64

```bash
tar -xzf rigsminer-1.6.1-linux-x64.tar.gz
cd rigsminer-1.6.1-linux-x64

# CPU — RandomX
sudo ./setup-linux.sh   # optional: prepares Huge Pages and MSR access
./rigsminer --algo randomx --pool YOUR_POOL:PORT --wallet YOUR_WALLET --worker rig1

# CPU — Zecnero (ZMR)
./rigsminer --algo randomzecnero --pool YOUR_ZECNERO_POOL:PORT --wallet YOUR_ZECNERO_WALLET.rig1 --huge-pages

# NVIDIA GPU — Autolykos2 (Ergo)
./rigsminer --algo autolykos2 --pool YOUR_ERGO_POOL:PORT --wallet YOUR_ERGO_WALLET --worker rig1 --gpus 0

# NVIDIA GPU — Octopus (Conflux CFX)
./rigsminer --algo octopus --pool YOUR_CFX_POOL:PORT --wallet YOUR_CFX_WALLET --worker rig1 --gpus 0

# NVIDIA GPU — TenQ (Tenrai TRAI, Stratum V2 TLS)
./rigsminer --algo tenq --pool stratum2+tls://YOUR_TRAI_POOL:PORT --wallet YOUR_TRAI_WALLET.rig1
```

### HiveOS (Custom Miner)

In your HiveOS **Flight Sheet** → **Custom** miner → **Setup Miner Config**:

| Field | Value |
| --- | --- |
| **Miner name** | `rigsminer` *(auto-filled from URL)* |
| **Installation URL** | `https://github.com/super-full/rigs-miner/releases/download/v1.6.1/rigsminer-1.6.1.tar.gz` |
| **Hash algorithm** | `randomx`, `randomzecnero`, `autolykos2`, `octopus`, or leave blank and pass `--algo tenq` in *Extra config arguments* |
| **Wallet and worker template** | `%WAL%.%WORKER_NAME%` *(or `%WAL%/%WORKER_NAME%` for Kryptex)* |
| **Pool URL** | `YOUR_POOL:PORT` or `stratum2+tls://YOUR_TRAI_POOL:PORT` *(TCP, SSL/TLS, and Stratum V2 are auto-detected)* |
| **Pass** | `x` |
| **Extra config arguments** | *(e.g. `--algo tenq` for Tenrai, `--threads 16` for CPU, or `--lock-cclock 2000 --power-limit 150` for GPU)* |

---

## Command-Line Options

```text
Usage: rigsminer --algo ALGO --pool HOST:PORT --wallet ADDRESS [OPTIONS]
```

### General & CPU Options

| Option | Description |
| --- | --- |
| `--algo ALGO` | Algorithm: `randomx` / `rx/0` (default), `rx/2`, `randomzecnero` / `rx/zecnero2`, `autolykos2` / `ergo`, `octopus` / `cfx`, or `tenq` / `tenrai` / `trai` |
| `--pool URL` | Pool address (`host:port`, `stratum+tcp://...`, `stratum+ssl://...`, `stratum+tls://...`, or `stratum2+tls://...`; TCP/TLS auto-detected) |
| `--wallet ADDR` | Mining wallet / pool username |
| `--pass TEXT` | Pool password (default: `x`) |
| `--worker NAME` | Worker identifier (`rigid`) |
| `--tls` / `--no-tls` | Force SSL/TLS or plain TCP Stratum transport (optional; auto-detected by default) |
| `--threads N` | Number of CPU mining threads (default: automatic L3-aware selection) |
| `--init-threads N` | Number of dataset initialization threads |
| `--huge-pages` / `--no-huge-pages` | Require or disable OS Large / Huge Pages (default: automatic with fallback) |
| `--no-1gb-pages` | Disable 1 GiB HugeTLB pages on Linux |
| `--no-pin` / `--no-numa` | Disable CPU thread affinity or NUMA binding |
| `--msr auto\|off` | Automatic MSR prefetch optimization with restore on exit (default: `auto`) |
| `--nicehash` | Enable NiceHash extranonce mode |
| `--api-port PORT` | Enable local read-only HTTP JSON API on `127.0.0.1:PORT` (`/1/summary`) |
| `--config FILE` | Load configuration from a JSON file (see `config.example.json`) |
| `--color` / `--no-color` | Force ANSI colors on or off |
| `--json` / `--console` | Structured NDJSON output or interactive console view |
| `--check-config` | Validate configuration and exit without mining or connecting |
| `--help` | Show CLI usage summary |

### NVIDIA GPU Options (`--algo autolykos2`, `--algo octopus`, `--algo tenq`)

All GPU clock, offset, fan, and power-limit settings are applied via NVML (requires root/Administrator) and **automatically restored to their original state on exit**.

| Option | Description |
| --- | --- |
| `--gpus IDS` | Comma-separated NVIDIA GPU indices to mine on (e.g. `--gpus 0` or `--gpus 0,1`; default: all) |
| `--lock-cclock MHZ` | Lock GPU core clock in MHz (e.g. `--lock-cclock 1400`) |
| `--lock-mclock MHZ` | Lock GPU memory clock in MHz (e.g. `--lock-mclock 5001`) |
| `--cclock-offset MHZ` | Signed GPU core clock offset in MHz (e.g. `--cclock-offset 150` or `-100`) |
| `--mclock-offset MHZ` | Signed GPU memory clock offset in MHz using standard NVML/HiveOS 2× scale (e.g. `--mclock-offset 2000` = `+1000 MHz` effective on both Linux & Windows) |
| `--fan 0-100` | Fixed GPU fan speed percentage (e.g. `--fan 70`; restores auto fan on exit) |
| `--power-limit WATTS` | GPU power limit in Watts (e.g. `--power-limit 105`) |

---

## Interactive Console Hotkeys

While running in console mode:

| Key | Action |
| --- | --- |
| `h` | Detailed hashrate (10s / 60s / 15m and per-thread / per-GPU breakdown) |
| `s` | Session, shares, hardware, and CPU/GPU telemetry (MHz / °C / Watts / efficiency) |
| `c` | Pool connection status |
| `p` | Pause / resume mining |
| `q` | Graceful shutdown (restores MSR & GPU clocks) |
| `?` | Show hotkey help |

---

## Security & Third-Party Notices

- Always verify downloaded archives against the official `SHA256SUMS.txt` file attached to each release.
- Third-party open-source component licenses and attributions are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
