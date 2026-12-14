![WildRig logo](assets/wildrig-logo.svg)\
**GPU mining for NVIDIA, AMD and Intel on Windows and Linux.**

Pick an algorithm, enter your pool and wallet, and start mining. WildRig brings live GPU statistics, automatic intensity, built-in overclocking and undervolting, backup pools and temperature protection into one terminal window. You can also use plain logs and a JSON statistics API for rig monitoring.

Algorithm availability depends on your GPU, driver and miner version. Check the compatibility tables below before starting.

## Contents

- [Quick start](#quick-start)
- [Supported graphics cards](#supported-graphics-cards)
- [Supported algorithms](#supported-algorithms)
- [Everyday examples](#everyday-examples)
- [HiveOS, mmpOS and SimpleMining](#hiveos-mmpos-and-simplemining)
- [Command-line options](#command-line-options)
- [Reading the mining screen](#reading-the-mining-screen)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Quick start

You need a supported GPU with its vendor driver installed, a wallet for the coin you want to mine, and the pool's connection details. For AMD and Intel cards, install a driver that includes OpenCL support. AMD Instinct accelerators need Linux with ROCm and its OpenCL runtime.

1. Extract the miner into a folder.
2. Open a terminal in that folder, or create a launch script using an example below.
3. Replace `POOL_HOST`, `PORT` and `YOUR_WALLET` with the details supplied by your pool. Choose the correct `--algo` from the algorithm table.
4. Start the miner and look for **accepted shares**.

**Windows — save as `start.bat` next to `wildrig-ng.exe`:**

```bat
@echo off
setlocal
cd /d "%~dp0" || exit /b 1

:restart
wildrig-ng.exe --algo kawpow --url stratum+tcp://POOL_HOST:PORT --user YOUR_WALLET --worker rig01 --pass x

timeout /t 5 /nobreak >nul
goto restart
```

**Linux — save as `start.sh` next to `wildrig-ng`:**

```sh
#!/bin/sh

cd -- "$(dirname -- "$0")" || exit 1
trap 'exit 0' INT TERM

while true; do
    ./wildrig-ng --algo kawpow --url stratum+tcp://POOL_HOST:PORT --user YOUR_WALLET --worker rig01 --pass x

    sleep 5
done
```

All pool addresses and wallets in this guide are placeholders. On Windows, double-click `start.bat`. On Linux, run `chmod +x wildrig-ng` once, then `sh start.sh`. The scripts restart the miner five seconds after it exits.

The worker name identifies your rig on the pool. WildRig sends it as `user.worker`; follow your pool's login format and avoid adding the same worker both to `--user` and to `--worker`. Some pools require a specific password instead of `x`.

Press **Ctrl+C** to stop the miner (confirm on Windows if prompted). When started with `--ui-enable-hotkeys`, **q** also exits the current miner run (a launch script restarts it after five seconds). For all options supported by your executable, run `wildrig-ng.exe --help` on Windows or `./wildrig-ng --help` on Linux.

To keep mining after disconnecting from SSH, run the Linux script in `screen` or `tmux`, or start it with `nohup sh start.sh > start.log 2>&1 &`.

## Supported graphics cards

Find your card below, then check the [supported algorithms](#supported-algorithms) to see what it can mine.

### NVIDIA

| Generation | Graphics cards |
| --- | --- |
| Pascal | GeForce **GTX 10 series** |
| Volta | **TITAN V** |
| Turing | GeForce **GTX 16 series**, **RTX 20 series**, NVIDIA **CMP 30HX**, **CMP 40HX**, **CMP 50HX** |
| Ampere | GeForce **RTX 30 series**, NVIDIA **CMP 70HX**, **CMP 90HX**, **CMP 170HX** |
| Ada Lovelace | GeForce **RTX 40 series** |
| Blackwell | GeForce **RTX 50 series** |

#### NVIDIA Data Center GPUs

| Architecture | Supported models |
| --- | --- |
| **Pascal** | Tesla **P4**, **P40**, **P100** |
| **Volta** | Tesla **V100** |
| **Turing** | NVIDIA **T4** |
| **Ampere** | NVIDIA **A2**, **A10**, **A16**, **A30**, **A40**, **A100**, **A800** |
| **Ada Lovelace** | NVIDIA **L4**, **L40**, **L40S** |
| **Hopper** | NVIDIA **H20**, **H100**, **H200**, **H800** |
| **Blackwell** | NVIDIA **B100**, **B200**, **B300** |

Available algorithms depend on the model and free GPU memory.

### AMD Radeon

| Generation | Graphics cards |
| --- | --- |
| Polaris | Radeon **RX 470 / 480 / 570 / 580 / 590** |
| Vega | Radeon **RX Vega 56 / 64**, **Radeon VII** |
| RDNA 1 | Radeon **RX 5000 series** |
| RDNA 2 | Radeon **RX 6000 series** |
| RDNA 3 | Radeon **RX 7000 series** |
| RDNA 4 | Radeon **RX 9000 series** |

Older **GCN 2/3** cards, including Hawaii and Fiji models, can use **KawPow** and **ProgPowZ**. The other listed algorithms require newer AMD cards.

#### AMD Instinct accelerators

| Architecture | Supported models |
| --- | --- |
| **CDNA 1** | Instinct **MI100** |
| **CDNA 2** | Instinct **MI210**, **MI250**, **MI250X** |
| **CDNA 3** | Instinct **MI300A**, **MI300X**, **MI308X**, **MI325X** |
| **CDNA 4** | Instinct **MI350X**, **MI355X** |

Instinct accelerators run on **Linux with ROCm** only. They can mine every AMD algorithm except **PearlHash**, **Noid** and **Nebhash**. An MI250 or MI250X appears as two GPUs. The MI300A is used like a discrete card, although its memory is shared with the CPU.

### Intel Arc

| Generation | Graphics cards |
| --- | --- |
| Alchemist | Arc **A-series**, including **A310–A770** |
| Battlemage | Arc **B570 / B580** |

Selected **Arc Pro** and **Flex** cards are also recognized. Check the algorithm table for Intel availability.

### Memory and integrated graphics

- **Available algorithms vary by card.** Check the algorithm table and compatibility notes before starting.
- **Free video memory matters.** Some algorithms need a large dataset called a DAG. Its size depends on the coin and block height, so there is no single minimum memory requirement for every algorithm. Other GPU applications reduce the memory available for mining.
- **Integrated graphics are skipped by default, except AMD BC-250.** BC-250 does not need `--gpu-allow-igpu`. Use this option to enable other eligible integrated GPUs. Every GPU still needs to support the selected algorithm and have enough available memory.

## Supported algorithms

Use the name in the first column with `--algo`. **Yes** means supported on compatible cards from that vendor, subject to the notes below. **—** means unavailable. Your card also needs enough free memory for the selected algorithm. The fee column shows the rate built into this version. A signed fee update can change the active rate; check the dashboard for the rate currently in effect.

| Algorithm | Coin | Developer fee | NVIDIA | AMD | Intel Arc |
| --- | --- | --- | --- | --- | --- |
| `autolykos2` | Ergo | 0% | Yes | Yes | Yes |
| `kawpow` | Ravencoin | 0% | Yes | Yes | Yes |
| `nebhash` | NEB | 2% / 0%* | Pascal or newer (except Tesla P100) | Yes | — |
| `nexapow` | Nexa | 0% | Yes | Yes | Yes |
| `noid` | Parano1d | 0% | Volta or newer | RDNA 1–4 | — |
| `octopus` | Conflux | 0% | Yes | — | — |
| `pearlhash` | Pearl | 0%\*\* | Pascal or newer (except Tesla P100) | RDNA 1–4 | Yes |
| `progpowz` | Zano | 0% | Yes | Yes | Yes |
| `qhash` | Qubitcoin | 0% | Yes | Yes | Yes |
| `quantus` | Quantus | 0% | Yes | Yes | Yes |
| `sha256d` | Bitcoin | 0% | Yes | Yes | Yes |
| `xelishashv3` | Xelis | 0% | Yes | Yes | Yes |

\* For `nebhash`, 0% developer fee applies only on [Pearlhash.io](https://pearlhash.io/coins/nebius).

\*\* For `pearlhash`, 0% developer fee applies only on [Pearlhash.io](https://pearlhash.io/coins/pearl).

Compatibility notes:

- NVIDIA support generally starts with Pascal (GTX 10 series).
- AMD support starts with Polaris for algorithms other than KawPow/ProgPowZ.
- Noid supports RDNA 1–4 with an OpenCL driver. It has been validated on RX 5600 XT, RX 6800 XT, RX 7900 XTX and RX 9070 XT. Other models in these families, including RX 9060 XT (`gfx1200`), have not yet been validated.
- AMD Instinct accelerators (CDNA 1–4) need Linux with ROCm and support every AMD algorithm except PearlHash, Noid and Nebhash.
- Nebhash uses the network's `neb-datasets.bin` dataset, which the miner downloads and verifies automatically on startup next to the executable. Use `--neb-folder` to store it elsewhere or copy `neb-datasets.bin` there manually on offline rigs.
- Autolykos2 currently needs at least 8 GB of GPU memory, and its requirement grows over time. Check that your card has enough free memory before mining.
- Use the pool address and port provided for your chosen coin and algorithm.

## Everyday examples

For mining examples below, replace the miner command inside the `start.bat` or `start.sh` loop above. On Windows, change `./wildrig-ng` to `wildrig-ng.exe`. Run benchmark examples separately because they have a fixed timeout.

### Add a backup pool

```sh
./wildrig-ng --algo kawpow --url stratum+tcp://PRIMARY_POOL:PORT --user YOUR_WALLET --worker rig01 --pass x --url stratum+tcp://BACKUP_POOL:PORT --pool-try-main
```

Pools are tried in the order listed. A backup inherits the login, password and worker of the pool before it unless you specify its own right after its `--url`. For different accounts:

```sh
./wildrig-ng --algo kawpow --url PRIMARY_POOL:PORT --user FIRST_WALLET --pass x --url BACKUP_POOL:PORT --user SECOND_WALLET --pass x
```

You can also pass pools, wallets and workers as comma-separated lists (repeat `--url` if pools need different passwords):

```sh
./wildrig-ng --algo kawpow --url PRIMARY_POOL:PORT,BACKUP_POOL:PORT --user FIRST_WALLET,SECOND_WALLET --pass x
```

By default, the miner stays on a working backup. `--pool-try-main` checks the primary about once a minute and switches back when it recovers. All listed pools should serve the selected algorithm.

### Select GPUs

```sh
./wildrig-ng --algo qhash --url POOL_HOST:PORT --user YOUR_WALLET --gpu-list 0,2
```

Use the GPU indices displayed by the miner. To use only NVIDIA cards, add `--gpu-no-amd --gpu-no-intel`; equivalent vendor switches are available for other rigs.

### Run an offline benchmark

```sh
./wildrig-ng --algo qhash --benchmark-timeout 60
```

This runs for 60 seconds without a pool, wallet or developer-fee session. For a DAG benchmark at a specific block:

```sh
./wildrig-ng --algo kawpow --benchmark-block 5000000 --benchmark-timeout 120
```

Startup, DAG generation and tuning take time. Let performance settle before comparing results; benchmark hashrate does not measure pool acceptance.

### Save logs and expose rig statistics

```sh
./wildrig-ng --algo qhash --url POOL_HOST:PORT --user YOUR_WALLET --ui-plain --log-file miner.log --api-port 4068 --api-worker-id rig01
```

Read JSON statistics at `http://127.0.0.1:4068/2/summary`. The API binds to **all network interfaces**, so it can also be reached through the rig's IP address. It has no authentication; use it on a trusted network and restrict access with your firewall. The API worker ID labels monitoring data and does not change the pool login.

## HiveOS, mmpOS and SimpleMining

Download the shared `wildrig-ng-custom-VERSION.tar.gz` from the [latest release](https://github.com/andru-kun/wildrig-ng/releases/latest). One archive contains the HiveOS and mmpOS integration scripts; each platform uses its own hooks. Both report GPU statistics automatically and use Bash, curl and jq; Python is not required on the rig.

### HiveOS flight sheet

Select **Custom** as the miner and enter:

- **Miner name:** `wildrig-ng-custom`.
- **Installation URL:** the direct download link for the shared custom-miner archive.
- **Hash algorithm:** the algorithm you want to mine, such as `qhash`; may be blank when set in Extra config.
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`, unless your pool requires another login format.
- **Pool URL / Pass:** your pool address and password, usually `x`.
- **Extra config arguments:** optional settings such as `--gpu-list 0,2 --gpu-memory-clock 405,810`.

If you leave **Hash algorithm** blank, set it in **Extra config arguments**, for example `--algo quantus`.

You can enter multiple pool URLs separated by spaces or newlines to add backups. The package manages logging and the API connection; do not add `--api-port` or `--log-file` to Extra config. `miner` shows the dashboard, while `motd watch` and the Log button show the plain log.

### mmpOS miner profile

Select **Custom miner**, enter the same shared archive download link, and choose your wallet and pool. Use:

```text
./mmp-launch.sh --coin %coin% %pool_protocol% --pool %pool_server%:%pool_port% --user %user% --password %password% --api-port %api_port%
```

Statistics cover the selected GPUs, including accepted/rejected shares and PCI bus numbers. HiveOS also receives temperature and fan readings. Both packages let the mining OS handle restarts.

### SimpleMining Custom miner

Use `wildrig-multi-VERSION.zip`. It contains the `wildrig-ng-custom/` directory with the Linux executable named `miner` and the same four HiveOS hook/config files. Select that ZIP as the Custom miner package.

## Command-line options

Options accept `--name value` or `--name=value`. Flags such as `--benchmark` take no value. Short forms are shown where available.

### Pool and wallet

| Option | What it does | Default |
| --- | --- | --- |
| `--algo`, `-a` NAME | Select an algorithm from the table above. | Required |
| `--url`, `-o` URL or LIST | Pool address. Repeat it or give a comma-separated list to add backups. `host:port` means TCP; use `stratum+ssl://host:port` for an encrypted connection when supported. | Required for pool mining |
| `--user`, `-u` LOGIN or LIST | Wallet or account for the preceding pool, or a comma-separated list with one per pool. Omitted backups inherit the previous pool's login. | Required for pool mining |
| `--pass`, `-p` PASSWORD | Password for the preceding pool (applies to every pool in a `--url` list and later pools without their own). | `x` |
| `--worker`, `-w` NAME or LIST | Worker name, sent as `user.worker`; accepts a comma-separated list matching `--url`. | Unset |

### Connection and failover

| Option | What it does | Default |
| --- | --- | --- |
| `--pool-retries` N | Connection attempts per pool before moving to the next; at least 1. | `1` |
| `--pool-retry-pause` SECONDS | Pause between connection attempts; at least 1. | `5` |
| `--pool-try-main` | Periodically try the primary while mining on a backup. | Off |
| `--pool-max-rejects` N | Disconnect after N consecutive rejected shares and follow retry/failover rules. Set `0` to disable. | `5` (`20` on `nebhash`) |
| `--pool-send-stale` | Always submit stale shares of the current pool session, overriding automatic detection. Shares from a previous session are still ignored. | Off |
| `--pool-timeout` SECONDS | Connection and handshake timeout; greater than 0. | `10` |
| `--proxy` ADDRESS | SOCKS5 proxy: `host:port`, `socks5://user:password@host:port` or `socks5h://user:password@host:port`. | Unset |
| `--tls-verify` | Verify pool TLS certificates. | Off |
| `--dns-over-https` [PROVIDER] | Resolve pool hosts via `google`, `cloudflare`, `alibaba` or `off`. Without a provider, uses Cloudflare. Ignored when `--proxy` is set. | Off (system DNS) |

Aliases for `--pool-send-stale`: `--send-stale`, `--send-stales`, `--pool-send-stales`. DNS aliases: `cf` for Cloudflare; `alidns` or `ali` for Alibaba; `none`, `0` or `system` for off.

The miner checks whether each pool accepts stale shares and adjusts submissions automatically. Use `--pool-send-stale` only if you need to override this behavior. `xelishashv3` uses its own stale-share policy.

### GPU selection

| Option | What it does | Default |
| --- | --- | --- |
| `--gpu-list`, `-d` LIST | Comma-separated GPU indices shown by the miner, such as `0,2,3`. List each GPU once. Alias: `--devices`. | All eligible GPUs |
| `--gpu-allow-igpu` | Include eligible integrated GPUs. AMD BC-250 is already included by default. | Off |
| `--gpu-no-amd` | Skip AMD cards. | Off |
| `--gpu-no-nvidia` | Skip NVIDIA cards. | Off |
| `--gpu-no-intel` | Skip Intel cards. | Off |
| `--gpu-no-cuda` | Disable NVIDIA mining; useful when its driver causes startup problems. | Off |
| `--gpu-no-opencl` | Disable AMD/Intel mining; useful when their drivers cause startup problems. | Off |

### Performance and temperature

| Option | What it does | Default |
| --- | --- | --- |
| `--gpu-intensity`, `-i` N or LIST | Control mining intensity (`1..31`). Higher values may use more GPU memory. Leave unset for automatic selection. | Automatic |
| `--gpu-limit-compute` N or LIST | Request `1..100` percent of GPU compute units. This is not a power limit. | `100` |
| `--qhash-kernel` 1/2 | Choose QHash mode `1` (float) or `2` (fixed math). Falls back to `1` if unavailable. | `1` |
| `--pearlhash-kernel` 1/2 | Choose PearlHash kernel on NVIDIA Turing tensor-core cards (RTX 20 / CMP): `1` is default, `2` is efficient (auto-selected when memory is locked to `405` or `810` MHz). Other GPUs use their single built-in kernel. | Automatic |
| `--quantus-kernel` 1/2 | Choose Quantus kernel: `1` is default, `2` is efficient where available. | `1` |
| `--noid-kernel` 1/2 | Choose Noid kernel: `1` is default, `2` is efficient where available. | `1` |
| `--neb-folder` DIR | Folder where the miner stores and reads `neb-datasets.bin` for Nebhash. | Next to the miner |
| `--neb-protocol` MODE | Nebhash pool protocol: `auto`, `pearl`, `neb-pool`, or `suprnova`. | `auto` |
| `--neb-dataset` URL | Custom HTTPS URL for the Nebhash dataset (`neb-datasets.bin` or ZIP). | Official NEB release |
| `--neb-sha256sum` HASH | Expected SHA-256 (`HEX` or `sha256:HEX`) of the Nebhash dataset or ZIP. | Built-in hash |
| `--nebhash-memlimit` N or LIST | Cap Nebhash VRAM usage at `1..100`% of total GPU memory. On Windows, automatic mode stays within the WDDM budget; set lower to leave room for desktop apps, or `100` to override the cap. | Automatic |
| `--gpu-temp-limit` C | Pause a GPU at this temperature (`1..150`). `0` disables the thermal guard completely. | `90` |
| `--gpu-temp-resume` C | Resume a paused GPU once it cools to this temperature; must be lower than `--gpu-temp-limit`. | `65` |

Start with automatic intensity. Higher values do not always improve hashrate and may use more GPU memory. If compute limiting is unavailable, the miner warns and uses the full GPU. Temperature protection requires working hardware monitoring.

### Clocks, power and fans

Built-in tuning works without third-party tools:

- **NVIDIA:** all options below (voltage, XBAR and MSVDD controls depend on GPU generation).
- **AMD:** core clock maximum (except RX 9000), core voltage (`--gpu-vddc` / `--gpu-vddc-offset` on RX 5000–9000), power limit, fans and `--gpu-reset-oc`. On Linux, AMD OverDrive requires the kernel parameter `amdgpu.ppfeaturemask=0xffffffff`.
- **Intel Arc:** core clock lock, power limit, fans and `--gpu-reset-oc`.

Most settings require running as **Administrator** on Windows or **root** on Linux. Check the startup log to confirm what each GPU accepted.

On normal exit, the miner restores every setting it changed while leaving settings applied by external tools untouched. After a crash, low-level changes (voltage, XBAR, MSVDD and NVIDIA `405`/`810` MHz memory locks) are automatically undone on the next start; ordinary clock locks, offsets, power limits and fixed fan speeds remain until reset (`--gpu-reset-oc`, `--gpu-powerlimit 0`, `--gpu-fan-speed 0`) or reboot.

For options accepting a list, a single value applies to all selected GPUs. Multiple comma-separated values follow the **selected GPU order** (`--gpu-list`), and empty entries leave that GPU untouched (for example, `,1500` sets only the second GPU). Passing `0` restores the driver default for that option.

| Option | What it does | Accepted range / default |
| --- | --- | --- |
| `--gpu-core-clock` N or LIST | Lock core clock in MHz (sets maximum core clock on AMD). | `0..10000`; unset |
| `--gpu-core-offset` N or LIST | Core clock offset in MHz. | `-2000..2000`; unset |
| `--gpu-memory-clock` N or LIST | Lock memory clock in MHz. Supports `405` MHz (and `810` MHz on CMP cards) on supported NVIDIA GPUs. | `0..20000`; unset |
| `--gpu-memory-offset` N or LIST | Memory clock offset in MHz, in the driver's units (same scale as HiveOS). | `-5000..5000`; unset |
| `--gpu-vddc` N or LIST | Target core voltage in mV (undervolt only; values above stock are refused). Requires `--gpu-core-clock` on NVIDIA. Supported on NVIDIA GTX 16, RTX 20–50, CMP 30HX–90HX and AMD RX 5000–7000 (on AMD Linux, RX 6000 and newer use `--gpu-vddc-offset` instead). Takes priority over `--gpu-vddc-offset` on the same GPU. | `0` or `500..1500`; unset |
| `--gpu-vddc-offset` N or LIST | Core voltage offset in mV (undervolt only). Requires `--gpu-core-clock` on NVIDIA. Supported on NVIDIA GTX 16, RTX 20–50, CMP 30HX–90HX and AMD RX 5000–9000. | `-250..0`; unset |
| `--gpu-msvdd-offset` N or LIST | MSVDD rail voltage offset in mV on NVIDIA cards with a separate MSVDD rail (RTX 3080/3090, CMP 90HX, RTX 50). Adds the **Msvdd** column. | `-250..0`; unset |
| `--gpu-msvdd-min` N or LIST | Lower the MSVDD rail voltage floor in mV on NVIDIA cards with a separate MSVDD rail (RTX 3080/3090, CMP 90HX, RTX 50). Values above the stock floor are refused. Adds the **Msvdd** column. | `0` or `500..1000`; unset |
| `--gpu-xbar-offset` N or LIST | XBAR (crossbar / L2) clock offset in MHz. Requires `--gpu-core-clock`. Supported on NVIDIA GTX 16, RTX 20–50 and CMP cards. Adds the **Xbar** column. | `-1000..1000`; unset |
| `--gpu-xbar-limit` N or LIST | Maximum XBAR clock in MHz on NVIDIA cards whose driver supports it (such as RTX 30/40/50). Does not require `--gpu-core-clock`. Adds the **Xbar** column. | `0` or `200..3500`; unset |
| `--gpu-powerlimit` N or LIST | Power limit in watts (`1..100`% of default TDP on AMD Windows). Out-of-range values are clamped to the card's limits. | `0..2000`; unset |
| `--gpu-fan-speed` N or LIST | `0` restores driver control; `1..100` sets fixed fan speed in percent while mining. | `0..100`; unset |
| `--gpu-fan-target` C or LIST | Automatically adjust fan speed to hold the target core temperature. Overrides `--gpu-fan-speed` on that GPU. Use with caution. | `1..150` °C; unset |
| `--gpu-fan-min` N or LIST | Minimum fan speed for `--gpu-fan-target`. | `0..100`%; default `10` |
| `--gpu-fan-max` N or LIST | Maximum fan speed for `--gpu-fan-target`. | `0..100`%; default `100` |
| `--gpu-reset-oc` | Reset clocks, offsets, voltage, XBAR and MSVDD settings to driver defaults at startup before applying options. Does not reset power limits or fans. | Off |
| `--gpu-delay-oc` SECONDS | Delay applying `--gpu-core-offset`, `--gpu-vddc` and `--gpu-vddc-offset` after startup. | `0..3600`; default `0` |
| `--gpu-no-oc-monitor` | Disable automatic clock-lock monitoring (no relock, rollback or **OC FAIL** pause if a clock runs above its lock). | Off |

Practical notes:

- **Voltage steps and decimals:** voltage options accept decimals (for example `762.5` or `-6.25`), and each GPU rounds to its own supported voltage step. On NVIDIA RTX 40 cards, lock memory clock together with `--gpu-vddc` so memory state does not raise the voltage floor.
- **Memory and XBAR limits:** NVIDIA memory locks only use clocks supported by the driver (`nvidia-smi -q -d SUPPORTED_CLOCKS`). Setting `--gpu-xbar-offset` or `--gpu-xbar-limit` too low or too high can reduce hashrate, raise voltage or cause instability depending on the card—test changes gradually.
- **Clock-lock protection:** while mining, the miner watches the clock locks it set. If a GPU's core clock runs above its lock and relocking fails, the miner removes its undervolt and positive core/XBAR offsets, or pauses that GPU as **OC FAIL** if recovery fails. Use `--gpu-no-oc-monitor` to disable this check.
- **Fan control and temperature safety:** for example, `--gpu-fan-target 65 --gpu-fan-min 30 --gpu-fan-max 85` aims for 65 °C within 30–85%. While the miner controls a fan, losing the core temperature reading pauses that GPU until readings return; with `--gpu-temp-limit 0`, mining continues and `--gpu-fan-target` holds `--gpu-fan-max`.

#### Live tuning hotkeys

Start the miner with `--ui-enable-hotkeys` to adjust settings live in the full-screen dashboard (not available in `--ui-plain`):

- `0`..`9` (or `Ctrl+0`..`Ctrl+9` for GPUs `10`..`19`) — select a GPU (`Esc` to unselect)
- `c` / `Shift+C` — core clock offset (- / + 5 MHz)
- `v` / `Shift+V` — core voltage offset, or target voltage when `--gpu-vddc` is set (steps by the card's voltage grid or step, else 5 mV)
- `x` / `Shift+X` — XBAR clock offset (- / + 5 MHz)
- `m` / `Shift+M` — MSVDD voltage offset (- / + 5 mV)
- `w` / `Shift+W` — power limit (- / + 5 W, or % on AMD Windows; requires `--gpu-powerlimit`)
- `f` / `Shift+F` — fixed fan speed (- / + 5%; requires `--gpu-fan-speed`)
- `r` — revert the selected GPU to its starting values
- `s` — save active tuning options as a command line to `tuning.txt` next to the executable
- `q` — quit the miner

### Interface and logging

| Option | What it does | Default |
| --- | --- | --- |
| `--ui-plain` | Use plain logs instead of the full-screen dashboard. Also used automatically when stdout is redirected, no terminal is attached, or a mining GPU drives the local desktop display (redrawing the dashboard costs that GPU hashrate). | Dashboard when available |
| `--ui-full` | Keep the dashboard even when a mining GPU drives the desktop display. That GPU may mine slower. | Off |
| `--ui-wide` | Expand pool and GPU tables to the full console width (applies to `--ui-plain` as well). | Off |
| `--ui-font-size` PX | Classic Windows console font height in pixels (`1..32767`). | `18` |
| `--ui-print-time` SECONDS | Seconds between status panels in plain-log mode (`0..86400`; `0` = only on `h`). Alias: `--print-time`. | `60` |
| `--ui-raw-diff` | Display raw pool difficulty instead of expected hashes per share. | Off |
| `--ui-no-pool-list` | Hide the pool table. | Off |
| `--ui-no-color` | Disable colors in the dashboard and plain logs (bold, dim and inverse text stay). | Off |
| `--ui-enable-hotkeys` | Enable `q` to quit and interactive GPU tuning keys in the dashboard. Without it, only `Ctrl+C`, log scrolling and `h` (plain log) are active. | Off |
| `--log-file` PATH | Append logs and a GPU status report every minute to a file. | Unset |
| `--ui-plain-file` PATH | Append the plain log and status panel to a file even while the dashboard runs. | Unset |
| `--print-debug` | Include extra details for troubleshooting. Logs may contain wallet/login information. | Off |
| `--help`, `-h` | Print help and exit. | — |
| `--version`, `-V` | Print version and exit. | — |

A GPU that is still starting appears as `INIT`. Use `--ui-plain` to see driver startup messages. In plain-log mode, press **h** at any time to print the status panel.

### Monitoring and recovery

| Option | What it does | Default |
| --- | --- | --- |
| `--api-port` PORT | Enable HTTP JSON statistics on port `1..65535`. | `0` = off |
| `--api-worker-id` NAME | Rig name reported by the API. | Machine hostname |
| `--no-watchdog` | Turn off the built-in watchdog: failed GPUs stay in **ERROR** while healthy GPUs mine. | Watchdog on |
| `--watchdog-log` PATH | File where the watchdog records failed GPUs and miner crashes. | `watchdog_log.txt` beside the executable |
| `--watchdog` [SCRIPT] | Restart the miner with every GPU whenever any GPU fails or hangs, instead of excluding the failed GPU. Optional script runs before each start (first start included). Alias: `--watchdog-force-restart`. | Off (failed GPUs are excluded) |
| `--no-adl` | Disable AMD temperature, fan and power monitoring. | Off |
| `--no-nvml` | Disable NVIDIA temperature, fan and power monitoring. | Off |
| `--no-igcl` | Disable Intel temperature, fan and power monitoring. | Off |

The built-in watchdog is enabled by default (except in benchmark mode), so you may see two `wildrig-ng` processes. After a driver failure that needs a restart, it restarts the miner without the failed GPU and logs the reason; restart the miner manually to retry an excluded GPU. If a GPU fails within 5 minutes of a live hotkey change, the watchdog rolls back that recent change and restarts with all GPUs instead of excluding it. If no GPU is detected at startup, the watchdog retries detection automatically.

A GPU shows **STUCK** if mining or driver calls stop making progress, and **ERROR** if a job or GPU fails (such as insufficient free VRAM for a DAG). Healthy GPUs continue mining, and if a hung GPU recovers it resumes automatically.

With `--watchdog`, no GPU is excluded: any failure or hang restarts the miner after a 5-second pause with all GPUs. If you pass a script path (`--watchdog restart.sh` or `--watchdog=restart.sh`), the supervisor waits for it to finish before each start and passes:

- `WILDRIG_RESTART` — number of restarts so far (`0` on the first start)
- `WILDRIG_RESTART_GPU` — PCI address of the GPU that triggered the restart (empty on first start or crash)
- `WILDRIG_RESTART_REASON` — recorded reason for the restart

On Windows, `.ps1` scripts run in PowerShell and other scripts/executables through `cmd`. On Linux, the script runs directly or via `/bin/sh` if not executable. `--watchdog` has no effect with `--no-watchdog`.

Disabling hardware monitoring (`--no-adl`, `--no-nvml`, `--no-igcl`) may also remove temperature, fan, power and tuning controls. On Windows, unsupported AMD sensors show `n/a`.

### Offline benchmarking

| Option | What it does | Default |
| --- | --- | --- |
| `--benchmark` | Measure mining speed without connecting to a pool; requires `--algo`. | Off |
| `--benchmark-epoch` N | Enable benchmarking and select a DAG epoch where applicable. | Algorithm default |
| `--benchmark-block` N | Enable benchmarking and select a block height; overrides `--benchmark-epoch`. | Algorithm default |
| `--benchmark-timeout` SECONDS | Enable benchmarking and exit after this duration. | `0` = until stopped |

Each `--benchmark-*` option enables benchmark mode by itself and ignores pool settings. Nebhash has no offline benchmark; measure it on a pool.

Benchmark mode automatically enables CPU verification of PearlHash shares on CUDA and OpenCL.

## Reading the mining screen

The dashboard shows GPU hashrates, sensor readings, share counters, pool information and a scrolling log.

- **Accepted:** shares accepted by the pool — the main sign that mining is working.
- **Rejected:** shares refused by the pool. Repeated rejects need investigation; check the log for the reason.
- **Stale / ignored:** work became outdated before submission, or the connection closed before the pool replied.
- **Device:** board maker (such as ASUS, Gigabyte or Sapphire) and GPU model, or NVIDIA / AMD / Intel for reference and unrecognized cards.
- **Hashrate:** local mining speed. A GPU that is not mining shows its state instead: **INIT**, **IDLE**, **HOT**, **OC FAIL**, **STUCK** or **ERROR**.
- **CClk / MClk:** current core and memory clocks in MHz. Active offsets appear in grey under **COff / MOff**.
- **Vddc:** current core voltage in mV.
- **Xbar / Msvdd:** current XBAR clock (with **XOff** offset) and MSVDD rail voltage in mV; shown when their tuning options are used.
- **Bottom line:** active algorithm, developer fee, uptime, detected GPU driver versions (**N** NVIDIA, **A** AMD, **I** Intel) and WildRig version. Narrow consoles hide optional columns and driver badges automatically.
- **DAG generation / tuning:** startup preparation before normal hashrate is reached. Allow it to finish before comparing performance.
- **HOT:** the GPU reached `--gpu-temp-limit` and is paused until it cools to `--gpu-temp-resume`.
- **OC FAIL:** a locked core clock could not be held safely; see [Clocks, power and fans](#clocks-power-and-fans).
- **STUCK / ERROR:** the GPU stopped making progress or failed; see [Monitoring and recovery](#monitoring-and-recovery).

Use **Page Up / Page Down**, **Up / Down**, **Home / End** or the mouse wheel to scroll the log.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No usable GPU found | Install the vendor driver with OpenCL support for AMD/Intel, and check GPU selection options. Integrated GPUs are skipped by default except AMD BC-250. With the watchdog enabled, the miner retries detection automatically. |
| Missing kernel / unsupported GPU | Check the algorithm and family tables. Your card may be detected but unable to run the chosen algorithm. Check that your miner version supports this combination. |
| Not enough GPU memory / DAG allocation failed | Close other GPU applications and check the block/epoch memory requirement. Lower intensity may reduce memory use, but cannot reduce the size of the required DAG. |
| Cannot connect to a pool | Check hostname, port, TCP versus TLS, proxy settings and network access. Add a backup pool. |
| `Can't fetch dev-fee info` / `Can't connect to a devfee pool` | Check network access, DNS, TLS and proxy settings, and the system clock. If only dev-fee info is unreachable, mining continues with the built-in dev-fee while the miner retries automatically. |
| Login rejected | Check the coin's wallet format, pool account rules, worker syntax and required password. |
| Repeated invalid shares / self-test failure | Return clocks, offsets and voltage to stock, check driver compatibility and read the exact error. |
| GPU pauses with `HOT` or `OC FAIL` | For **HOT**, check cooling, fans and power settings. For **OC FAIL**, check your core clock lock, offset and undervolt (or check if another OC tool is overriding clocks). |
| Tuning setting rejected | Run as Administrator (Windows) or root (Linux), enable `amdgpu.ppfeaturemask=0xffffffff` for AMD Linux, and check card/driver support in the log. |
| Dashboard looks wrong in a service or terminal | Add `--ui-plain`; use `--log-file` to retain output. |
| A parameter seems to have no effect | Read startup warnings and run `--help`. Invalid settings may be ignored or stop startup. |

When reporting a problem, include the miner version, operating system, GPU model, driver version, algorithm and relevant log lines. Remove passwords and proxy credentials before sharing logs.

## License

WildRig, including its binaries, embedded GPU kernels, optimizations and related materials, is proprietary software and the intellectual property of its authors. All rights not expressly granted are reserved. You are granted a limited, non-exclusive, revocable license to use unmodified official releases of WildRig for cryptocurrency mining and to adapt the accompanying launch scripts and configuration examples for running it.

Except to the extent expressly permitted by applicable law, you may not reverse engineer, decompile, disassemble, decrypt, dump, extract or otherwise attempt to derive source code, GPU kernels or internal logic from WildRig; modify, patch, tamper with or create derivative works of its binaries; bypass, disable or circumvent any developer fee, integrity check or protection mechanism; or sell, sublicense, repackage, rebrand or redistribute modified versions of WildRig without prior written permission.

WildRig and its accompanying scripts and configuration examples are provided "AS IS", without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose and non-infringement. You use them entirely at your own risk. To the maximum extent permitted by applicable law, the authors and contributors are not liable for any claims, damages or losses arising from their use, including hardware damage, data loss, electricity costs or lost mining income.

---

**Made in Ukraine** ![Flag of Ukraine](assets/ukraine.svg)
