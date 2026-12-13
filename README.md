# sts-resmgr

**A Feetech STS serial-bus servo driver as a QNX 8.0 resource manager, with a byte-level bus emulator and a codelab.**

Low-cost robot arms such as the open-source SO-100/SO-101 move with Feetech STS servos: six of them share one
half-duplex serial line. `sts-rm` turns that bus into files on QNX 8.0:

```text
/dev/sts/servo1   cat it to read the servo; echo "goal 2600" to move it; or devctl()
/dev/sts/servo2
...
/dev/sts/bus      the driver's own counters: packets, timeouts, retries, checksum errors
```

You need no robot and no serial adapter: `src/sts_emu.py` emulates six servos byte for byte (Python 3 standard
library), on a TCP port that a host program or a QEMU guest UART connects to, with optional faults (corrupted
replies, line noise, a silent servo).

## Quick start (host only, no QNX)
```bash
cd src
make            # stsctl and the protocol unit tests, with your host C compiler
./check.sh      # 14 checks: protocol, the emulated bus, corrupted / noisy / silent servos
```

## On QNX 8.0
- **QNX version:** QNX SDP 8.0 (QNX OS 8.0), with your own free QNX Everywhere licence.
- **Target:** an x86_64 guest in QEMU built with `mkqnximage`, with the emulator on its second serial port
  (aarch64le is cross-built only).
- **Toolchain:** `qcc` from SDP 8.0 (`-Wall -Wextra -Werror`), after sourcing your SDP's `qnxsdp-env.sh`.

Follow the codelab, `codelab/qnx-servo-bus-driver.md` (steps 8 to 12): build with `make qnx QNX_ARCH=x86_64`, boot
the QEMU target, then `./sts-rm -b /dev/ser2 &`.

## Files
| Path | What it is | Runs on |
|---|---|---|
| `src/sts.c`, `src/sts.h` | packet encoder and byte-at-a-time parser, pure C | host and QNX |
| `src/bus.c`, `src/bus.h` | serial (`termios` + `readcond()`) or TCP bus, timeouts, retries | host and QNX |
| `src/sts_rm.c`, `src/sts_devctl.h` | the resource manager and its `devctl()` commands | QNX |
| `src/stsctl.c` | command-line tool (`scan`, `hexping`, `read`, `goal`) | host and QNX |
| `src/servo_wave.c` | a `devctl()` client | QNX |
| `src/sts_emu.py` | the byte-level emulator | host |
| `src/check.sh`, `src/test_sts.c`, `src/checksum_exercise.c` | the checker, unit tests and the codelab exercise | host |
| `codelab/` | the codelab text (claat markdown for qnx/codelabs) | |
| `evidence/qnx-x86_64/transcript.json` | every QNX command of the codelab and its output, captured on the target | |

## Status (honest)
- **[HOST]** `./check.sh` passes 14/14 on macOS (Apple Silicon); it is meant to pass on Linux too.
- **[QNX]** Built with `qcc -Wall -Wextra -Werror` for x86_64 and aarch64le. Run on **QNX 8.0 x86_64 in QEMU (TCG)**
  against the emulator: scan, the `/dev/sts/*` nodes, read/write/devctl, a corrupted reply retried, a silent servo
  reported as `ETIMEDOUT`, the driver killed under a client. Outputs: `evidence/qnx-x86_64/transcript.json`.
- **Not done:** no real servo or serial adapter has been tested; the aarch64 build has not been booted; no echo
  cancellation for one-wire adapters; no sync-read. This is a research/hackathon driver, not a certified product.
- The target transcript was produced by a lane script in the Lockstep repository (our other entry), which boots the
  image and types the codelab's commands; it is not part of this repository.

## Licence
Apache-2.0 (`LICENSE`). See `NOTICE-QNX.md`.
