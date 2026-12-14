# P104-100 PCIe Gen2 x4 Enforcer Daemon (Linux)

A native Linux background daemon that unlocks **PCIe Gen2 x4** on NVIDIA
**P104-100** mining GPUs (`10DE:1B87`) and keeps the link at Gen2 even when the
NVIDIA driver, a power-state transition or a bus reset drops it back to Gen1.

**Multi-GPU stability:** When multiple GPUs are present, the daemon handles
them sequentially. The daemon also inserts a configurable delay between cards
(stagger) so that link initialization does not overload the PCIe root ports.

The daemon uses only the Python 3 standard library and talks to hardware
through standard Linux interfaces:

| Resource | Linux interface |
|---|---|
| GPU discovery | `/sys/bus/pci/devices/*/vendor` and `.../device` |
| PCI configuration space | `/sys/bus/pci/devices/<BDF>/config` |
| GPU BAR0 MMIO registers | `/sys/bus/pci/devices/<BDF>/resource0` (mmap) |

No out-of-tree kernel module, no BYOVD driver and no external Python package
is required. Only **volatile** registers are written; a reboot or power cycle
restores the factory state.

## Measured results

### Test configuration

**Hardware:** AMD Phenom(tm) II X4 965 Processor (AM3), MSI 970A-G46, 12 GB
DDR3 (measured 3.54 GB/s), 4× NVIDIA P104-100 (two cards at x4, two at x1).

> The cards are attached differently:
>
> · GPU 0 is connected through a flexible ribbon-cable riser (an IDE-style ribbon cable), x4.<br>
> · GPU 1 is plugged directly into the PCIe x16 slot, x4.<br>
> · GPU 2 uses a mining riser with a 50 cm USB cable, x1.<br>
> · GPU 3 uses a mining riser with a 50 cm USB cable, x1.

**Software:** Debian 13 (kernel 6.12.117+deb13-amd64), NVIDIA driver 550.163.01.

| Direction | Gen1 (before) | Gen2 (after) |
|---|---|---|
| Host → Device | 0.74 GB/s | 1.48 GB/s |
| Device → Host | 0.84 GB/s | 1.70 GB/s |

Measured with `nvbandwidth` (`host_to_device_memcpy_ce` and
`device_to_host_memcpy_ce`). The two cards on x4 links reach ≈1.48 / 1.70 GB/s;
the two cards limited to x1 reach ≈0.36 / 0.43 GB/s.

<details>
<summary><b>nvbandwidth log</b></summary>

```text
nvbandwidth Version: v0.11.0
Built from Git version: v0.11.0

CUDA Runtime Version: 12.4 (12040)
CUDA Driver Version (API): 12.4 (12040)
Driver Version: 550.163.01

ai-node
Device 0: NVIDIA P104-100 (00000000:01:00)
Device 1: NVIDIA P104-100 (00000000:02:00)
Device 2: NVIDIA P104-100 (00000000:04:00)
Device 3: NVIDIA P104-100 (00000000:07:00)

Running host_to_device_memcpy_ce.
memcpy CE CPU(row) -> GPU(column) bandwidth (GB/s)
           0         1         2         3
 0      1.48      1.49      0.36      0.36

SUM host_to_device_memcpy_ce 3.69
COEFFICIENT_OF_VARIATION host_to_device_memcpy_ce 0.001041

Running device_to_host_memcpy_ce.
memcpy CE CPU(row) <- GPU(column) bandwidth (GB/s)
           0         1         2         3
 0      1.70      1.70      0.43      0.43

SUM device_to_host_memcpy_ce 4.26
COEFFICIENT_OF_VARIATION device_to_host_memcpy_ce 0.000250
```

</details>

**GPU latency matrix.** The P104-100 does not support PCIe peer-to-peer
transfers, so the matrix below uses the `P2P=Disabled` path. Local GPU latency
drops from ≈2.1 to ≈1.4 µs on the x4 cards and from ≈6.0–6.4 to ≈3.3–3.8 µs
on the x1 cards.

Gen1 (Latency Matrix, microseconds):

```text
   GPU     0      1      2      3 
     0   2.09  11.32  19.97  21.26 
     1  14.43   2.10  19.90  21.92 
     2  19.58  19.23   6.02  24.04 
     3  20.51  20.87  23.25   6.38 
```

Gen2 (Latency Matrix, microseconds):

```text
   GPU     0      1      2      3 
     0   1.41  11.56  15.52  18.63 
     1  13.30   1.42  15.18  18.73 
     2  12.54  14.60   3.26  19.44 
     3  16.52  17.25  17.35   3.79 
```

<details>
<summary><b>p2pBandwidthLatencyTest log</b></summary>

**=== PCIe GEN1 ===**

```text
./p2pBandwidthLatencyTest
[P2P (Peer-to-Peer) GPU Bandwidth Latency Test]
Device: 0, NVIDIA P104-100, pciBusID: 1, pciDeviceID: 0, pciDomainID:0
Device: 1, NVIDIA P104-100, pciBusID: 2, pciDeviceID: 0, pciDomainID:0
Device: 2, NVIDIA P104-100, pciBusID: 4, pciDeviceID: 0, pciDomainID:0
Device: 3, NVIDIA P104-100, pciBusID: 7, pciDeviceID: 0, pciDomainID:0

Device=0 CAN Access Peer Device=1
Device=0 CAN Access Peer Device=2
Device=0 CAN Access Peer Device=3
Device=1 CAN Access Peer Device=0
Device=1 CAN Access Peer Device=2
Device=1 CAN Access Peer Device=3
Device=2 CAN Access Peer Device=0
Device=2 CAN Access Peer Device=1
Device=2 CAN Access Peer Device=3
Device=3 CAN Access Peer Device=0
Device=3 CAN Access Peer Device=1
Device=3 CAN Access Peer Device=2

***NOTE: In case a device doesn't have P2P access to other one, it falls back to normal memcopy procedure.
So you can see lesser Bandwidth (GB/s) and unstable Latency (us) in those cases.

P2P Connectivity Matrix
     D\D     0     1     2     3
     0	     1     1     1     1
     1	     1     1     1     1
     2	     1     1     1     1
     3	     1     1     1     1
Unidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 286.54   0.74   0.18   0.18 
     1   0.74 288.02   0.18   0.18 
     2   0.21   0.21 285.96   0.18 
     3   0.21   0.21   0.18 285.44 
Unidirectional P2P=Enabled Bandwidth (P2P Writes) Matrix (GB/s)
   D\D     0      1      2      3 
     0 287.01   0.68   0.66   0.66 
     1   0.67 288.07   0.67   0.68 
     2   0.20   0.20 285.96   0.20 
     3   0.20   0.20   0.20 285.34 
Bidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 130.46   1.07   0.27   0.27 
     1   1.07 287.78   0.27   0.27 
     2   0.28   0.28 283.50   0.26 
     3   0.28   0.28   0.26 283.60 
Bidirectional P2P=Enabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 286.83   1.31   0.40   0.40 
     1   1.33 287.12   0.40   0.40 
     2   0.39   0.40 284.25   0.39 
     3   0.40   0.40   0.39 283.70 
P2P=Disabled Latency Matrix (us)
   GPU     0      1      2      3 
     0   2.09  11.32  19.97  21.26 
     1  14.43   2.10  19.90  21.92 
     2  19.58  19.23   6.02  24.04 
     3  20.51  20.87  23.25   6.38 

   CPU     0      1      2      3 
     0   3.84   8.13   8.00   8.00 
     1   8.06   3.67   8.29   7.83 
     2   8.15   7.78   3.78   7.75 
     3   7.95   7.46   7.58   3.70 
P2P=Enabled Latency (P2P Writes) Matrix (us)
   GPU     0      1      2      3 
     0   2.10 49351.90 49351.87 49351.92 
     1 49352.95   2.10 49352.99 49352.94 
     2 49352.45 49352.47   5.96 49352.42 
     3 49353.37 49353.15 49353.17   6.43 

   CPU     0      1      2      3 
     0   3.76   2.77   2.82   2.78 
     1   2.91   3.74   2.87   2.86 
     2   3.02   2.92   3.96   2.85 
     3   2.99   2.93   2.88   3.89 

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

**=== PCIe GEN2 ===**

```text
./p2pBandwidthLatencyTest
[P2P (Peer-to-Peer) GPU Bandwidth Latency Test]
Device: 0, NVIDIA P104-100, pciBusID: 1, pciDeviceID: 0, pciDomainID:0
Device: 1, NVIDIA P104-100, pciBusID: 2, pciDeviceID: 0, pciDomainID:0
Device: 2, NVIDIA P104-100, pciBusID: 4, pciDeviceID: 0, pciDomainID:0
Device: 3, NVIDIA P104-100, pciBusID: 7, pciDeviceID: 0, pciDomainID:0
Device=0 CAN Access Peer Device=1
Device=0 CAN Access Peer Device=2
Device=0 CAN Access Peer Device=3
Device=1 CAN Access Peer Device=0
Device=1 CAN Access Peer Device=2
Device=1 CAN Access Peer Device=3
Device=2 CAN Access Peer Device=0
Device=2 CAN Access Peer Device=1
Device=2 CAN Access Peer Device=3
Device=3 CAN Access Peer Device=0
Device=3 CAN Access Peer Device=1
Device=3 CAN Access Peer Device=2

***NOTE: In case a device doesn't have P2P access to other one, it falls back to normal memcopy procedure.
So you can see lesser Bandwidth (GB/s) and unstable Latency (us) in those cases.

P2P Connectivity Matrix
     D\D     0     1     2     3
     0	     1     1     1     1
     1	     1     1     1     1
     2	     1     1     1     1
     3	     1     1     1     1
Unidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 287.97   1.41   0.36   0.34 
     1   1.36 288.34   0.36   0.35 
     2   0.43   0.43 287.22   0.36 
     3   0.43   0.43   0.36 287.22 
Unidirectional P2P=Enabled Bandwidth (P2P Writes) Matrix (GB/s)
   D\D     0      1      2      3 
     0 287.33   0.82   0.81   0.72 
     1   0.80 288.34   0.74   0.79 
     2   0.37   0.37 287.17   0.37 
     3   0.38   0.37   0.37 287.38 
Bidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 286.07   2.12   0.55   0.54 
     1   2.12 287.99   0.55   0.53 
     2   0.55   0.56 285.34   0.51 
     3   0.55   0.55   0.52 285.26 
Bidirectional P2P=Enabled Bandwidth Matrix (GB/s)
   D\D     0      1      2      3 
     0 287.41   1.47   0.75   0.74 
     1   1.57 287.93   0.75   0.74 
     2   0.74   0.75 286.43   0.75 
     3   0.75   0.75   0.75 286.04 
P2P=Disabled Latency Matrix (us)
   GPU     0      1      2      3 
     0   1.41  11.56  15.52  18.63 
     1  13.30   1.42  15.18  18.73 
     2  12.54  14.60   3.26  19.44 
     3  16.52  17.25  17.35   3.79 

   CPU     0      1      2      3 
     0   3.79   8.08   8.18   7.94 
     1   7.99   3.80   7.51   7.70 
     2   7.95   7.56   3.72   7.67 
     3   8.34   7.64   7.47   3.80 
P2P=Enabled Latency (P2P Writes) Matrix (us)
   GPU     0      1      2      3 
     0   1.40 49351.95 49351.82 49351.88 
     1 49352.98   1.44 49353.00 49352.88 
     2 49352.56 49352.39   3.26 49352.39 
     3 49353.24 49353.16 49353.10   3.77 

   CPU     0      1      2      3 
     0   3.80   2.75   2.83   2.78 
     1   2.83   3.92   2.75   2.77 
     2   3.16   2.80   3.85   2.76 
     3   2.89   2.85   2.84   3.91 

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

</details>

### Inference throughput after the Gen2 unlock

The screenshot below shows `nvtop` during `llama.cpp` inference of
Qwen3.6-35B-A3B.

<a href="img/nvtop.png"><img src="img/nvtop.png" width="900" alt="nvtop during llama.cpp inference: all P104-100 cards at PCIe Gen2"></a>

Two models were tested: the sparse MoE model Qwen3.6-35B-A3B
using pipeline parallelism (`-sm layer`) and the dense model
Qwen3.8-27B using tensor parallelism (`-sm tensor`). The
tensor-parallel runs were launched with `NCCL_P2P_DISABLE=1`.

Both models were benchmarked with `llama-bench` using an 8192-token prefill and
512-token generation (`-p 8192 -n 512 -r 3`, 3 repetitions) and flash attention
enabled (`-fa on`). In both tables the first row is prefill and the second row
is generation.

**MoE model — Qwen3.6-35B-A3B (Q4_K_M, 35.51 B total, ~3 B active per token), pipeline parallelism (`-sm layer`):**

| Model | Type | Gen1 (t/s) | Gen2 (t/s) | Speed-up vs Gen1 |
|---|---|---|---|---|
| Qwen3.6-35B | MoE | 1885.11 ± 1.30 | 1989.46 ± 8.54 | **+5.5%** |
| Qwen3.6-35B | MoE | 33.68 ± 0.15 | 38.90 ± 0.24 | **+15.5%** |

> With MTP (multi-token prediction) enabled, the same model reached ≈59–60 t/s
> generation while writing software code, with ~5,500 tokens generated, versus
> 38.90 t/s without MTP in the table above.

**Dense model — Qwen3.8-27B (Q4_K_XL, 27.32 B total), tensor parallelism (`-sm tensor`):**

| Model | Type | Gen1 (t/s) | Gen2 (t/s) | Speed-up vs Gen1 |
|---|---|---|---|---|
| Qwen3.8-27B | Dense | 63.94 ± 0.01 | 113.13 ± 0.04 | **+76.9%** |
| Qwen3.8-27B | Dense | 12.50 ± 0.01 | 17.57 ± 0.03 | **+40.6%** |

> With MTP enabled, the same model reached ≈21 t/s generation while writing
> software code, with ~6,000 tokens generated, versus 17.57 t/s without MTP in
> the table above.

After the Gen2 unlock, the pipeline-parallel MoE model gains **+5.5%** in
prefill and **+15.5%** in generation. The tensor-parallel dense model gains
**+76.9%** in prefill and **+40.6%** in generation.

<details>
<summary><b>llama-bench log — Qwen3.6-35B-A3B (pipeline parallelism)</b></summary>

**=== PCIe GEN1 ===**

```text
llama-bench -m ~/models/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf -fa on -p 8192 -n 512 -r 3 -sm layer --load-mode dio 
ggml_cuda_init: found 4 CUDA devices (Total VRAM: 32437 MiB):
  Device 0: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 1: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 2: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 3: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
| model                          |       size |     params | backend    | ngl |  fa |         lm |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | --: | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B Q4_K - Medium |  21.10 GiB |    35.51 B | CUDA       |  -1 |   1 |        dio |          pp8192 |       1885.11 ± 1.30 |
| qwen35moe 35B.A3B Q4_K - Medium |  21.10 GiB |    35.51 B | CUDA       |  -1 |   1 |        dio |           tg512 |         33.68 ± 0.15 |

build: 18b74fa41 (12425)
```

**=== PCIe GEN2 ===**

```text
llama-bench -m ~/models/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf -fa on -p 8192 -n 512 -r 3 -sm layer --load-mode dio 
ggml_cuda_init: found 4 CUDA devices (Total VRAM: 32437 MiB):
  Device 0: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 1: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 2: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 3: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
| model                          |       size |     params | backend    | ngl |  fa |         lm |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | --: | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B Q4_K - Medium |  21.10 GiB |    35.51 B | CUDA       |  -1 |   1 |        dio |          pp8192 |       1989.46 ± 8.54 |
| qwen35moe 35B.A3B Q4_K - Medium |  21.10 GiB |    35.51 B | CUDA       |  -1 |   1 |        dio |           tg512 |         38.90 ± 0.24 |

build: 18b74fa41 (12425)
```

</details>

<details>
<summary><b>llama-bench log — Qwen3.8-27B (tensor parallelism)</b></summary>

**=== PCIe GEN1 ===**

```text
NCCL_P2P_DISABLE=1 llama-bench -m ~/models/Qwen3.8-27B-UD-Q4_K_XL.gguf -fa on -p 8192 -n 512 -r 3 -sm tensor --load-mode dio 
ggml_cuda_init: found 4 CUDA devices (Total VRAM: 32437 MiB):
  Device 0: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 1: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 2: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 3: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
| model                          |       size |     params | backend    | ngl |     sm |  fa |         lm |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | -----: | --: | ---------: | --------------: | -------------------: |
| qwen35 27B Q4_K - Medium       |  16.34 GiB |    27.32 B | CUDA       |  -1 | tensor |   1 |        dio |          pp8192 |         63.94 ± 0.01 |
| qwen35 27B Q4_K - Medium       |  16.34 GiB |    27.32 B | CUDA       |  -1 | tensor |   1 |        dio |           tg512 |         12.50 ± 0.01 |

build: 18b74fa41 (12425)
```

**=== PCIe GEN2 ===**

```text
NCCL_P2P_DISABLE=1 llama-bench -m ~/models/Qwen3.8-27B-UD-Q4_K_XL.gguf -fa on -p 8192 -n 512 -r 3 -sm tensor --load-mode dio 
ggml_cuda_init: found 4 CUDA devices (Total VRAM: 32437 MiB):
  Device 0: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 1: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 2: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
  Device 3: NVIDIA P104-100, compute capability 6.1, VMM: yes, VRAM: 8109 MiB
| model                          |       size |     params | backend    | ngl |     sm |  fa |         lm |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | -----: | --: | ---------: | --------------: | -------------------: |
| qwen35 27B Q4_K - Medium       |  16.34 GiB |    27.32 B | CUDA       |  -1 | tensor |   1 |        dio |          pp8192 |        113.13 ± 0.04 |
| qwen35 27B Q4_K - Medium       |  16.34 GiB |    27.32 B | CUDA       |  -1 | tensor |   1 |        dio |           tg512 |         17.57 ± 0.03 |

build: 18b74fa41 (12425)
```

</details>

## Attribution

This project is a Linux port of the Windows tool **p104-unlock-v3**:

- Original project: <https://github.com/skbskhud/p104-unlock-v3>
- The register recipes, safety rules and measured behaviour come from the
  original author's work and notes.

## How it works

The P104-100 boots with its PCIe capability pinned to Gen1 (`LCAP2 = 0x02`).
The code treats the Gen2 declaration as `(LCAP2 & 0x6) == 0x6`. According to
p104-unlock-v3, the NVIDIA driver
rewrites several volatile BAR0 registers whenever it initialises or wakes the
GPU, which is what causes the link to fall back to Gen1. The daemon applies the
same "live write group" that was measured to work on the original hardware:

```
0x8C040 SPEED[19:18] = 1        (5.0 GT/s)
0x8872C[3:0] = 6
0x2241C |= 0x81
0x8841C &= ~0x6000
0x8C2C0 &= ~0x04
0x8C300 &= ~0x10
0x8C1C0[19:16] = 2              (target link speed Gen2)
0x88610 |= 0x01, clear bit 12
```

The order is significant: `0x8C040` is written first. The daemon does not add
an extra read before `0x8C040`, and it does not reorder or split the steps.

After the group completes, the daemon:

1. Writes `LNKCTL2[3:0] = 2` (target speed Gen2) on **both** the endpoint and
   its upstream root port, skipping a link-control register whose TLS field is
   already `2`.
2. Triggers a link retrain on the root port and on the endpoint, then waits up
   to 4 s for the link to report Gen2. In the one-shot path this runs even if
   the Gen2 declaration did not latch.
3. **Optionally** arms the x16 width declaration with the safe whole-word recipe
   `0x8C040 = (cur & ~0xF8000000) | 0x80000000` — only when ``--x16`` is passed.
4. Retrains once and checks whether the physical width reached x16.

The watchdog then re-checks the link on every polling tick (default 20 ms).
While the link is Gen2 and the declaration is present, it only rewrites
`0x8C040` when the speed field has deviated. If the declaration is lost it
replays the full group (debounced by `--min-gap`). While the link is Gen1 it
disarms an armed x16 declaration and retriggers TLS+retrain every
`--retrain-gap` (20 ms by default, i.e. 50 attempts/s). After 100 consecutive
failed retrains (~2 s, configurable with `--gen2-attempts`) it logs a warning,
pauses for `--group-retry` seconds, then starts a new cycle with a full-group
replay. Each card has its own counters. If 3 such cycles (300 retrains total,
~18 s) fail to reach Gen2, the daemon logs an error and stops touching that
card until the service is restarted; a successful Gen2 recovery resets the
counters.

### Safety rules inherited from the original tool

- `0x8C040` is only ever written as a whole 32-bit word. The ordinary speed
  update changes only `SPEED[19:18]` and preserves bits 31 and 29; the x16 arm
  path builds the word with bit31 = 1 and bit29 = 0 (the value is constructed
  as `(cur & ~0xF8000000) | 0x80000000` which clears bits 27–31 then sets
  bit31, leaving bit29 = 0). The original tool observed that writing both
  bit31 = 0 and bit29 = 0 can knock the card off the bus; the daemon checks
  this condition with an `Is8C040Legal()` guard (`bit31 || bit29` must be true)
  and refuses any write that would set both to 0. Writing both bits to 1 is
  also known to be dangerous (1/1 observed case in the C# reference), but the
  daemon does not prevent this combination explicitly.
- To roll back an armed width declaration, the **whole word**
  `0x8C040 = 0x20085800` is written. Bit31 is never cleared with a mask.
- The daemon discovers only devices whose sysfs IDs are exactly `10DE:1B87`
  and re-checks the vendor/device ID before each write group. Non-target
  hardware is never touched.
- The daemon reads the upstream root port's PCIe capability to set `LNKCTL2`
  and to trigger the retrain, but it does **not** verify the root port's
  maximum link speed. If the root port is Gen1-only, the unlock simply fails
  instead of being refused up front.
- Any configuration-space or BAR0 read that returns all ones (`0xFFFFFFFF` /
  `0xFFFF`) is treated as "device gone". The daemon does not report a false
  `PASS` and aborts the current operation; the watchdog may retry or remap the
  device instead of exiting.
- The Linux port does **not** perform a PCI hot-reset. If the card ever drops
  off the bus, reboot the machine (power-cycle it only if a reboot is not
  enough). This has not been observed with the current version.
- BAR0 is mapped while the NVIDIA driver is bound. This is the same approach
  as the original tool but is not an officially supported kernel use case;
  keep backups and use it on a machine you can safely power-cycle.

### x16 width declaration vs. physical x16

The x16 width declaration is **disabled by default**. The ``--x16`` flag sets
the bus width declaration to 16 lanes (`LnkCap maxwidth = 16`). The tool
retrains the link, but the physical width stays at x4 — tested directly on
the card and confirmed: adding AC coupling capacitors does not enable x16
mode.

To enable the x16 width declaration, pass ``--x16``:

```bash
sudo python3 /usr/local/p104-100/p104-100.py --once --x16
```

The daemon logs the actual `LNKSTA` width and stops retraining after two
consecutive misses in the same process.

## Requirements

- Linux with sysfs PCI support (any modern distribution).
- Python 3.9 or newer.
- Root privileges (raw PCI configuration-space and BAR0 access).
- The NVIDIA driver loaded with the Gen2 driver policy enabled
  (`RmForceEnableGen2=1`, `RMPcieLinkSpeed=0x1`); see
  [NVIDIA driver policy](#nvidia-driver-policy-gen2-enable). The daemon does
  not require `nvidia-smi`, but the driver must have bound the GPU for the
  link to be initialised.
- An x86_64 host is recommended. The code handles non-4 KiB page sizes, but
  the register map was verified on x86_64.
- Kernel BAR0 access: kernels built with `CONFIG_IO_STRICT_DEVMEM` (the
  default on Ubuntu and many other distributions) refuse `mmap()` of
  `resource0` while the NVIDIA driver has claimed the BAR. Add
  `iomem=relaxed` to the kernel command line; see
  [Kernel access to BAR0](#kernel-access-to-bar0-iomemrelaxed) below.

## Kernel access to BAR0 (`iomem=relaxed`)

Since Linux 5.12 (commit `636b21b50152`, "PCI: Revoke mappings like devmem"),
kernels with `CONFIG_IO_STRICT_DEVMEM=y` reject user-space mappings of a sysfs
PCI resource whose region is already owned by a kernel driver. On such a
system the daemon fails with an error such as:

```
0000:01:00.0: [Errno 22] Invalid argument
```

even when run as root, because the NVIDIA driver has requested the BAR. The
supported way to allow the daemon to map it is to boot with the kernel
parameter `iomem=relaxed`:

```bash
# GRUB-based distributions (Debian, Ubuntu, Arch, Fedora)
# Add iomem=relaxed to GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub, e.g.:
#   GRUB_CMDLINE_LINUX_DEFAULT="quiet splash iomem=relaxed"
sudo update-grub
sudo reboot
```

For systemd-boot or a custom bootloader, append `iomem=relaxed` to the kernel
`options`/`linux` line instead. After reboot, verify it is active:

```bash
grep -o 'iomem=relaxed' /proc/cmdline
```

`iomem=relaxed` is machine-wide: it also relaxes `/dev/mem` filtering for
other devices, so treat it as a **deliberate security trade-off**. It does not
unprotect system RAM, and it does not bypass Secure Boot or kernel lockdown.
If Secure Boot/lockdown is enabled, the mmap can still fail with `EPERM`;
disable Secure Boot or use a kernel without lockdown for this machine.

If the mmap fails with `EINVAL`, boot with `iomem=relaxed` as described above.
If it fails with `EPERM`, disable Secure Boot/kernel lockdown instead; the
`iomem=relaxed` parameter does not bypass lockdown.

## NVIDIA driver policy (Gen2 enable)

The Windows original writes the display driver's registry policy before every
unlock:

```
RMPcieLinkSpeed = 1
RmForceEnableGen2 = 1
RmEnableGen2 = 1
```

On Linux the same settings are passed to the proprietary NVIDIA module through
`NVreg_RegistryDwords`. Without them the driver may keep clamping the PCIe
link to Gen1 and can undo or fight the BAR0 declaration. Create
`/etc/modprobe.d/p104-100.conf`:

```bash
echo 'options nvidia NVreg_RegistryDwords="RmForceEnableGen2=1;RMPcieLinkSpeed=0x1;RmEnableGen2=1"' \
  | sudo tee /etc/modprobe.d/p104-100.conf
sudo update-initramfs -u
sudo reboot
```

Verify after reboot:

```bash
grep RegistryDwords /proc/driver/nvidia/params
```

The daemon does not verify this policy at startup.

> **Warning:** these registry dwords are global and affect **every** NVIDIA
> GPU in the machine (they tell the driver to allow Gen2). On a mixed rig with
> newer cards, use `NVreg_RegistryDwordsPerDevice="pci=0000:01:00.0;..."` if
> your driver version supports these keys per device, or accept that all GPUs
> will be allowed to negotiate Gen2.

## Installation

1. Copy the daemon to a stable location:

   ```bash
   sudo install -d -m 0755 /usr/local/p104-100
   sudo install -m 0755 p104-100.py /usr/local/p104-100/p104-100.py
   ```

2. Verify the current link state (read-only):

   ```bash
   sudo python3 /usr/local/p104-100/p104-100.py --status
   ```

   On the test hardware, a factory card reports `LNKSTA=0x0041`
   (`2.5GT/s (Gen1) x4`).

3. Try a single unlock before installing the service:

   ```bash
   sudo python3 /usr/local/p104-100/p104-100.py --once --bdf 0000:01:00.0
   ```

   The daemon logs a `PASS` line (add `--log-level DEBUG` for group steps).
   Re-run `--status` to confirm Gen2.

4. Install and start the systemd service:

   ```bash
   sudo install -m 0644 p104-100.service /etc/systemd/system/p104-100.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now p104-100.service
   ```

## Running and monitoring

```bash
# Service status and recent log lines
systemctl status p104-100.service
journalctl -u p104-100.service -f

# Follow the structured log
journalctl -u p104-100.service -n 100 --no-pager

# Current link state (read-only)
sudo python3 /usr/local/p104-100/p104-100.py --status
```

The default `INFO` level shows card discovery, the first Gen2 confirmation per
card, lifecycle messages (signals and watchdog shutdown), `PASS` lines in
`--once`, x16 announcements when `--x16` is used, and problems: a link that
stays below Gen2, a warning after each failed retrain cycle, MMIO/config-space
errors, and the give-up error after 3 cycles (~18 s by default). Gen2
retrains and recoveries are logged at `DEBUG`; use `--log-level DEBUG` to see
the full per-step register and retrain trace.

Typical successful log lines:

```
2026-11-15 05:40:13 INFO     found 4 P104-100 card(s): 0000:01:00.0, ...
2026-11-15 05:40:13 INFO     0000:01:00.0: Gen2 active (5.0GT/s (Gen2) x4)
```

## Configuration

All options are command-line flags. Edit `ExecStart` in the unit file to change
the defaults.

| Option | Default | Description |
|---|---|---|
| `--interval SECONDS` | `0.02` | Hold-loop tick. `0.02` is the 20 ms tick copied from the C# `HoldLoop`. |
| `--min-gap SECONDS` | `0.2` | Debounce between full-group replays. |
| `--retrain-gap SECONDS` | `0.02` | Debounce between TLS+retrain triggers while the link is Gen1 (`0.02` = 50 attempts/s). |
| `--speed-gap SECONDS` | `0.2` | Debounce between fast `0x8C040` speed rewrites. |
| `--group-retry SECONDS` | `6` | Pause after a failed retrain cycle before the next cycle; also the full-group replay cadence. |
| `--gen2-attempts N` | `100` | Retrain attempts per Gen1 recovery cycle before a warning and pause (`100` at the default 20 ms gap ≈ 2 s per cycle). |
| `--x16` | off | Arm the x16 width declaration on the bus (announcement only). |
| `--once` | off | Apply the full unlock once and exit. |
| `--status` | off | Print the current link state of every P104-100 and exit. |
| `--bdf BDF` | all | Only operate on this PCI address (repeatable). |
| `--force` | off | Bypass the single-instance lock (unsafe; concurrent instances can corrupt the link state). |
| `--stagger SECONDS` | `1.0` | Delay between cards during `--once` only. |
| `--log-level LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. |

Examples:

```bash
# Watchdog with the 20 ms hold loop (default)
sudo python3 /usr/local/p104-100/p104-100.py

# One-shot unlock of a single card
sudo python3 /usr/local/p104-100/p104-100.py --once --bdf 0000:01:00.0

# x16 width declaration (announcement only)
sudo python3 /usr/local/p104-100/p104-100.py --once --x16 --bdf 0000:01:00.0

# Pause longer between Gen1 retrain cycles on a noisy link
sudo python3 /usr/local/p104-100/p104-100.py --group-retry 10

# Use more retrain attempts per recovery cycle before pausing
sudo python3 /usr/local/p104-100/p104-100.py --gen2-attempts 200

# One-shot diagnostic
sudo python3 /usr/local/p104-100/p104-100.py --once --log-level DEBUG --bdf 0000:01:00.0
```

## Multi-GPU systems

The daemon discovers all P104-100 cards at startup and keeps one instance per
card. Each tick (20 ms by default) visits the cards sequentially and configures
only the two ends of that card's link. New cards are not hot-added; restart the
service after changing the hardware.

Initializing several cards at once can overload the PCIe root ports, so
`--once` staggers the full-group unlock between cards (`--stagger`, default
1 s). The watchdog itself does not stagger: it polls each card on every tick
and may perform speed writes, TLS+retrain, a full-group replay, or a BAR0
remap when needed.

**Recommended settings for a 4-card rig:**

- `--interval 0.02` (20 ms tick; this is the default)
- no `--x16` unless you want the bus width announcement
- validate `--once --bdf <addr>` on one card before running the watchdog on
  all four

## Single instance

The watchdog and `--once` take an exclusive `flock` on
`/run/lock/p104-100.lock`. A second writer exits with code `3` and logs
the PID of the running instance; the lock is released automatically on exit or
crash. `--status` is read-only and never takes the lock. Use `--force` only to
override the lock intentionally.

## systemd unit notes

The provided `p104-100.service` is intentionally hardened:

- Runs as `root` with a minimal capability bounding set
  (`CAP_SYS_ADMIN`, `CAP_SYS_RAWIO`).
- `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`,
  `PrivateDevices=yes`, `NoNewPrivileges=yes`, `MemoryDenyWriteExecute=yes`,
  `RestrictAddressFamilies=AF_UNIX`.
- `ProtectKernelTunables=no` is **required**. Enabling it remounts `/sys`
  read-only and would prevent PCI configuration-space writes.

If your distribution starts the service before the NVIDIA driver is ready,
increase `RestartSec` or add a suitable `After=` dependency. If no card is
found at startup the daemon exits with code 4 and systemd restarts it.
`RestartPreventExitStatus=3` stops the restart loop when another instance
already holds the lock; stop that instance and restart the unit manually.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `no NVIDIA P104-100 (10DE:1B87) found` | The GPU is not visible in `lspci`; check `lspci -nn | grep 10de`, the driver and the power cabling. |
| Config-space writes fail (`EPERM`, `EACCES`, `EIO`, ...) | Run as root. Check `ls -l /sys/bus/pci/devices/<BDF>/config` and the kernel log. |
| Writes fail with `EPERM` even as root | Kernel lockdown (Secure Boot) blocks userspace PCI config access (`LOCKDOWN_PCI_ACCESS`). Disable Secure Boot or kernel lockdown for this machine. |
| `cannot open: ...` or a `resource0` error | BAR0 is not assigned or the resource is unavailable. Check `lspci -vv` and the kernel log. |
| `[Errno 22] Invalid argument` while mapping `resource0` | The kernel blocks user-space mappings of a driver-owned BAR (`CONFIG_IO_STRICT_DEVMEM`). Boot with `iomem=relaxed`; see [Kernel access to BAR0](#kernel-access-to-bar0-iomemrelaxed). |
| `[Errno 1] Operation not permitted` while mapping `resource0` | Kernel lockdown (Secure Boot) or an LSM (AppArmor/SELinux) blocked the mapping. Disable Secure Boot/kernel lockdown. |
| Gen2 declaration is present but the link stays Gen1 | Check the log with `--log-level DEBUG`; the card or slot may not support Gen2. The daemon already retrains the root port, so try `--interval 0.02` and verify the root port's `LnkCap`. |
| `Gen2 not reached after 3 cycles x 100 retrain attempts` | The card could not train to Gen2 within ~18 s (3 cycles of 100 attempts at 20 ms, with 6 s pauses; bad riser, loose card, USB cable, or Gen1-only slot). The daemon has stopped touching that card to avoid a CPU-consuming retrain loop. Fix the hardware, then restart the service to retry. |
| `FAIL - still ...` after all retries | The card or slot may not support Gen2 on this platform, or the link partner is a PCH port. |
| Gen2 is not retained after the driver loads | The `NVreg_RegistryDwords` policy may be missing. Add it as described in [NVIDIA driver policy](#nvidia-driver-policy-gen2-enable) and reboot. |
| Gen2 never appears and the root port is Gen1-only | The daemon does not pre-check the root port, so the unlock simply fails. Move the GPU to a Gen2-capable slot/riser. |
| `config space is gone after unlock`, `read 0xFFFFFFFF -> link is down`, `link dropped during ...`, or `NVRM: Xid ... GPU has fallen off the bus` | The GPU stopped responding to PCIe access, so the daemon aborts instead of writing more registers or reporting a false `PASS`. Reboot the machine; if the card does not return, power off and boot again, then check the upstream port's `LnkCap` and the riser/slot. |
| Link drops during CUDA work | Expected. The NVIDIA driver rewrites the volatile registers; the daemon restores Gen2 on the next poll (20 ms tick by default). |
| Card disappeared from the bus | This has not been observed. If it ever happens, a normal reboot is enough; if the card does not return, power off and boot again. |

## Uninstall

```bash
sudo systemctl disable --now p104-100.service
sudo rm -f /etc/systemd/system/p104-100.service
sudo systemctl daemon-reload
sudo rm -rf /usr/local/p104-100
```

A reboot (or power cycle) is enough to revert all register changes. The daemon
never modifies the VBIOS, EEPROM or fuses.

## Disclaimer

For learning, research and your own hardware only. Modifying PCIe link
configuration can cause device loss or system instability. Use at your own
risk. No VBIOS, EEPROM or fuse-level persistent changes are made; all writes
target volatile registers and disappear after a reboot or power cycle.

This project is not affiliated with NVIDIA or with the original author of
`p104-unlock-v3`; it is an independent Linux port published under the same
spirit of open research.

This software is provided "as is", without warranty of any kind, and is
distributed under the terms of the [MIT License](LICENSE).
