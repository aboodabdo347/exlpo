# PS4 14.05 WebKit host (fork)

**Discord (help / chat / updates): https://discord.gg/vQj4yzU266**

Fork of [mansoor0x/exlpo](https://github.com/mansoor0x/exlpo).
All exploit code and the original page are by **mansoor0x** (X: [@ZeroMan_1](https://x.com/ZeroMan_1)).
The GoldHEN payload (`goldhen.bin`) is by **SiSTRo** (GoldHEN 2.4b19.3).
All credit for the 14.05 chain goes to them.

## Changes in this fork

1. LOGSOCK blocking connect (speed fix)
2. Kernel panic fix (sigprocmask on the 35 park workers)

### 1. LOGSOCK blocking connect (speed fix)

In `index.html`, right after `X1408S-PARKS`, the page opens a socket and calls a
blocking `connect()` to the hardcoded address `192.168.0.111:1992`:

```js
// before (upstream)
RW.write8(SADDR+2n,0x07); RW.write8(SADDR+3n,0xc8);              // port 1992
RW.write8(SADDR+4n,192); RW.write8(SADDR+5n,168); RW.write8(SADDR+6n,0); RW.write8(SADDR+7n,111); // 192.168.0.111
```

On any network where that address does not answer, the `connect()` waits for the
TCP timeout (minutes). That stalls the chain right after `X1408S-PARKS`, so the
GoldHEN activation takes minutes instead of seconds.

Fix (now): point it to a closed loopback port, so `connect()` fails immediately
with `ECONNREFUSED` and the chain keeps going with no wait:

```js
RW.write8(SADDR+2n,0x00); RW.write8(SADDR+3n,0x01);              // port 1
RW.write8(SADDR+4n,127); RW.write8(SADDR+5n,0); RW.write8(SADDR+6n,0); RW.write8(SADDR+7n,1); // 127.0.0.1
```

The return value of that `connect()` is not used; the chain later uses fd 3.
Result: GoldHEN loads much faster (`PARKS -> LOGSOCK -> SETUP -> PREFILL` with no delay).

Tested on PS4 14.05.

### 2. Kernel panic fix (sigprocmask on the 35 park workers)

During the DCE race (`/dev/dce` ioctl `0xC0588212`), each park worker calls `op=0`
and can end up sleeping in `msleep("dceffmmi", pri=0x1000, 100)` at `0x51C82A`.
If that sleep is interrupted by a signal (`EINTR`/`ERESTART`) after `op=1` from rig2
already unlinked the same object, the error path takes the NULL deref at `0x50ECE9`
(`mov rax, [rax+0x628]` with `rax=0`) -> kernel panic / console shuts down.

Fix: block all signals with `sigprocmask` (syscall 340, `SIG_SETMASK=3`, 16 x `0xff`)
prefixed right before the `op=0` ioctl in each of the 35 park worker chains.

Notes:
- This fixes the most common shutdown cause only. Kernel panics can still happen
  (other causes were not fixed).
- Tested on PS4 14.05 (base model). Not tested on PS4 Pro.
- In 10 attempts, 8 worked on the first try.

### 3. Speedups (pre-race only)

Only the phases before the DCE race were optimized; `doRace`, the 35-park sigprocmask,
QMODE/GETSOCK and STAGE14 are byte-identical to the build above.

- **MC-ENUM batched**: `mincore()` runs in batches of 48 probes per ROP trigger instead of
  one syscall per page (~500 ms -> ~80 ms; runs 2x for the marker scans + once over
  the 18432 pages for the 36 park workers: ~1.2 s -> ~0.2 s).
- **Marker scan (w1/w2)**: socket readability check (`write()` return == 8, stored in RES)
  and the JS page read are interleaved in batches of 16 pages, so the page is read right
  after being checked; page searched with `Uint32Array.indexOf(sLo)`. scan w2: ~1.77 s -> ~0.12 s.
- **Park marker scan**: same interleaved batch scheme (before: 1.18 s enum + 1.07 s scan -> 0.61 s total).
- **Gadget scan**: fast path with the known WebKit 14.05 offsets when a byte check passes
  (~440 ms -> ~10 ms); falls back to the original full module search otherwise.

Measured on the same console (PS4 Fat/Slim, 14.05): IFRAME -> race went from ~7.95 s to
~2.73 s (~65% less time, ~2.9x faster). Total scan times vary a bit per boot with the
number of mapped pages.

### 4. Post-race speed improvements

- **Direct RW writes**: replaced ~100+ async `wrChunk` worker RPC round-trips with direct
  `RW.write64`/`RW.writeBytes` for fake-file, fileops, shell, noop, and high-map setup (~1-2s saved).
- **Batched socket spray**: 80 individual `doSys(97,...)` calls batched into 4 ROP chains
  of 20 `socket()` calls each (~0.5s saved).
- **Batched high-map mmap**: 61 sequential `mmap(idx*0x100000000)` calls batched into groups
  of 8 per ROP trigger (8 fires instead of 61), saving ~1-2s.
- **Cached enumMappedFast**: reuses mapped-page results for 3 seconds between consecutive
  marker scans instead of re-enumerating the entire heap (~200-400ms saved).
- **Reduced post-race delay**: nanosleep+getpid loop cut from 24x16 to 10x8 cycles (~0.3s saved).
- **GoldHEN prefetch**: `goldhen.bin` is fetched at startup alongside font loading, not after
  RW setup (~200-500ms saved by overlapping network I/O with exploit setup).
- **Kernel read cache**: `qReadDword` results are cached so repeated reads of the same kernel
  address skip the getsockopt ROP chain (~0.5-1s saved in the kernel phase).
- **Direct DataView access**: `readBytes`/`writeBytes`, `zR` zeroing, RBUF zeroing, SAFE_OPS
  table, and fake-struct setup all bypass per-byte/per-qword `_o()` window checks by calling
  `setWindow()` once and writing directly to the DataView (~100-400ms saved across setup).
- **Auto-start by default**: no manual START button click needed (use `?auto=0` to disable).

### 5. Stability improvements

- **3 race attempts per run**: the DCE race loop now tries up to 3 times within the same
  run instead of 1, reusing already-setup workers/rigs/parks. Biggest stability win.
- **Race retry fix**: `qMode===0` now `continue`s to the next attempt instead of `return`ing
  from the entire function. The `win` flag is properly set on success.
- **8 page reloads** (up from 5) with 300ms delay (down from 600ms). Combined with 3
  in-loop attempts = 24 total tries before giving up.
- **Wider CSSFontAccessor scan**: ±0x5000 (up from ±0x3000) catches more heap layouts.
- **Butterfly walk extended to 12 slots** (up from 8) in all 3 locations to catch GC-moved objects.
- **Heap spray pool increased to 96** ArrayBuffers per font size (up from 64).
- **Three-pass string reclaim**: if 128 rounds of `"B".repeat(850)` miss, tries 64 rounds of
  `"C".repeat(848)` then 48 rounds of `"D".repeat(852)`, each targeting a different freelist bucket.
- **Vtable candidate spray increased to 96** ArrayBuffers per candidate (up from 64), with
  keep array doubled to 2048.
- **Vtable marker retry**: if the first CSSFontAccessor vtable spray+trigger loop misses,
  retries the entire candidate set with fresh font families.
- **UAF hit validation**: checks that self/acc pointers fall within expected heap range
  (0x200000000–0x210000000) before accepting, rejecting corrupt/stale hits.
- **Extended qMode probe**: 10 additional high-byte code values (14–21, 24, 31) are tried
  if both PUA and initial fallback sets fail to find a working measureText trigger.
- **Adaptive busyWait**: scales the race timing (0.2-0.8ms) based on FLG2 latency for
  better results on both PS4 Pro and base models.
- **28 park workers on low-memory boots**: reduces from 36 when >14000 pages are mapped
  to avoid OOM conditions.
- **30s worker RPC timeout** (up from 20s) prevents timeout failures on slow boots.

### Expected success rate

Upstream reports ~8/10. This fork targets ~9.5/10 with noticeably faster runs
(~3-5s faster end-to-end).

## f.ttf

Upstream repository does not include `f.ttf` (it 404s on the original GitHub Pages).
A copy from the distributed site is added here so the page works when self-hosted.
If you are the author and want it removed, open an issue.
