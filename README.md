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

- Supports both **TCP** (`stratum+tcp://`) and **SSL/TLS** (`stratum+ssl://` or `--tls`) Stratum connections.
- Supports running **CPU (RandomX)** and **GPU (Autolykos2)** instances simultaneously on the same machine.
- The 1.0% developer fee runs a 60-second round at startup and once every 100 minutes of active mining (60 s dev / 5,940 s user). Initialization, pauses, and reconnect waits never count toward the fee.

---

## Downloads

Download the latest release and verify integrity with `SHA256SUMS.txt` from the [Releases](https://github.com/super-full/rigs-miner/releases/latest) page:

- **Windows x64:** `rigsminer-1.4.1-windows-x64.zip`
- **Linux x64:** `rigsminer-1.4.1-linux-x64.tar.gz`
- **HiveOS Custom Miner:** `rigsminer-1.4.1.tar.gz`
- **Checksums:** `SHA256SUMS.txt`

---

## Quick Start

### Windows x64

1. Extract `rigsminer-1.4.1-windows-x64.zip`.
2. Edit `start-xmr.bat` / `start-zecnero.bat` (CPU) or `start-ergo.bat` (NVIDIA GPU) with your pool, wallet, and worker name, or run directly:

```bat
REM CPU — RandomX
rigsminer.exe --algo randomx --pool stratum+ssl://YOUR_POOL:PORT --wallet YOUR_WALLET --worker rig1

REM CPU — Zecnero (ZMR)
rigsminer.exe --algo randomzecnero --pool stratum+ssl://YOUR_ZECNERO_POOL:PORT --wallet YOUR_ZECNERO_WALLET.rig1 --huge-pages

REM NVIDIA GPU — Autolykos2 (Ergo)
rigsminer.exe --algo autolykos2 --pool YOUR_ERGO_POOL:PORT --wallet YOUR_ERGO_WALLET --worker rig1 --gpus 0
```

> Run as **Administrator** for automatic Huge Pages, MSR optimization, and GPU clock/power controls (all settings are automatically restored on exit).

### Linux x64

```bash
tar -xzf rigsminer-1.4.1-linux-x64.tar.gz
cd rigsminer-1.4.1-linux-x64

# CPU — RandomX
sudo ./setup-linux.sh   # optional: prepares Huge Pages and MSR access
./rigsminer --algo randomx --pool stratum+ssl://YOUR_POOL:PORT --wallet YOUR_WALLET --worker rig1

# CPU — Zecnero (ZMR)
./rigsminer --algo randomzecnero --pool stratum+ssl://YOUR_ZECNERO_POOL:PORT --wallet YOUR_ZECNERO_WALLET.rig1 --huge-pages

# NVIDIA GPU — Autolykos2 (Ergo)
./rigsminer --algo autolykos2 --pool YOUR_ERGO_POOL:PORT --wallet YOUR_ERGO_WALLET --worker rig1 --gpus 0
```

### HiveOS (Custom Miner)

In your HiveOS **Flight Sheet** → **Custom** miner → **Setup Miner Config**:

| Field | Value |
| --- | --- |
| **Miner name** | `rigsminer` *(auto-filled from URL)* |
| **Installation URL** | `https://github.com/super-full/rigs-miner/releases/download/v1.4.1/rigsminer-1.4.1.tar.gz` |
| **Hash algorithm** | `randomx`, `randomzecnero`, or `autolykos2` |
| **Wallet and worker template** | `%WAL%.%WORKER_NAME%` |
| **Pool URL** | `stratum+ssl://YOUR_POOL:PORT` *(or `YOUR_POOL:PORT` for TCP)* |
| **Pass** | `x` |
| **Extra config arguments** | *(optional, e.g. `--threads 16` for CPU, or `--lock-cclock 1400 --lock-mclock 5001 --power-limit 170` for GPU)* |

---

## Command-Line Options

```text
Usage: rigsminer --algo ALGO --pool HOST:PORT --wallet ADDRESS [OPTIONS]
```

### General & CPU Options

| Option | Description |
| --- | --- |
| `--algo ALGO` | Algorithm: `randomx` / `rx/0` (default), `rx/2`, `randomzecnero` / `rx/zecnero2`, or `autolykos2` / `ergo` |
| `--pool URL` | Pool address (`host:port`, `stratum+tcp://host:port`, or `stratum+ssl://host:port`) |
| `--wallet ADDR` | Mining wallet / pool username |
| `--pass TEXT` | Pool password (default: `x`) |
| `--worker NAME` | Worker identifier (`rigid`) |
| `--tls` / `--no-tls` | Enable or disable SSL/TLS Stratum transport |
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

### NVIDIA GPU Options (`--algo autolykos2`)

All GPU clock, offset, fan, and power-limit settings are applied via NVML (requires root/Administrator) and **automatically restored to their original state on exit**.

| Option | Description |
| --- | --- |
| `--gpus IDS` | Comma-separated NVIDIA GPU indices to mine on (e.g. `--gpus 0` or `--gpus 0,1`; default: all) |
| `--lock-cclock MHZ` | Lock GPU core clock in MHz (e.g. `--lock-cclock 1400`) |
| `--lock-mclock MHZ` | Lock GPU memory clock in MHz (e.g. `--lock-mclock 5001`) |
| `--cclock-offset MHZ` | Signed GPU core clock offset in MHz (e.g. `--cclock-offset 200` or `-100`) |
| `--mclock-offset MHZ` | Signed GPU memory clock offset in MHz (e.g. `--mclock-offset 1000`) |
| `--fan 0-100` | Fixed GPU fan speed percentage (e.g. `--fan 70`; restores auto fan on exit) |
| `--power-limit WATTS` | GPU power limit in Watts (e.g. `--power-limit 100`) |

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
