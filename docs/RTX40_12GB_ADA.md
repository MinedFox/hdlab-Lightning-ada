# RTX 4000-Series 12 GB (Ada Lovelace `sm_89`, Windows 11) Notes

Branch `rtx40-12gb-ada` collects RTX 4070 Ti 12 GB (`sm_89`, `12,282 MiB` WDDM) profiles, build settings, and optional tuning patches on top of `upstream/main` (`v0.92.2`).

## What is in this branch

- **Upstream PR branches (submitted separately to `pora1245/hdlab-Lightning`)**
  - `fix/win-build-and-priority-graphs`: link `quant_fitq20` in Windows `hdlab_backend.dll`, add MSVC `/Zc:preprocessor`, capture priority adaptive DFlash-2 CUDA graphs (`decode[1]` -> `verify[max]` -> `{8, 4, 2}` -> descending; draft `{limit+1, 8, 4, 2}`).
  - `fix/serve-queue-timeout-and-tools-limit`: wire up `--queue-timeout` (`HDLAB_QUEUE_TIMEOUT_SECS`) admission wait and raise tool limit via `HDLAB_MAX_TOOLS` (default `256`, `1..=2048`).
  - `feat/win32-vram-cap-override`: opt-in `HDLAB_IGNORE_DXGI_BUDGET=1` and `HDLAB_WINDOWS_VRAM_CAP_MIB` overrides.
- **Fork-only RTX 4000-series 12 GB additions**
  - `configs/glimmer15_fitq20_dflash2_4070ti_12gb.toml`: tight 12 GB `guard_bytes = 32 MiB`, `n_active = 1`, `chunk_tokens = 128`, embedded `fq4` streaming vision, `rht_int8_kv`, `ddtree`.
  - `configs/glimmer15_fitq20_nodraft_4070ti_12gb.toml`: target-only long-context profile (`65K-99K` KV on 12 GB).
  - `cuda/quant/fitq20/fitq20_kernels.cu`: `L2::evict_first` + `L1::no_allocate` streaming weight load hint (`a16_ld_w_priv_v4`) for `linear_a16_plain8_tc_kernel` on SM80+.
  - `crates/hdlab-serve/src/response.rs`: opt-in `HDLAB_REQUEST_LOG=1` one-line per-request timing/draft summary on stderr.

## Windows 11 Build Flags (RTX 4070 Ti `sm_89`)

```powershell
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_CUDA_ARCHITECTURES="89-real" `
  -DHDLAB_WITH_CUDA=ON -DHDLAB_FAST_FMAD=ON `
  -DHDLAB_ENABLE_QUANT_FITQ20=ON `
  -DHDLAB_ENABLE_MODEL_QWEN38=OFF `
  -DHDLAB_ENABLE_MODEL_QWEN4_35B=OFF
cmake --build build
```

## Measured Benchmarks (RTX 4070 Ti 12 GB, Windows 11, Muse-Glimmer-1.5-30B FITQ 2.0 `3.20 bpw`)

| Config | `HDLAB_WINDOWS_VRAM_CAP_MIB` | Live KV | `conv` | `struct` | `prose` | `code` | Avg (`T=0.6`, 384 tok) | GPU / Power |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Uncensored + `5L` DFlash-2 | `11550` | `26,112` | `100.5` | `141.3` | `119.0` | `89.8` | **`112.7 tok/s`** | `99% / 135 W` |
| Uncensored + `3L` DFlash-2 | unset | `19,712` | `79.2` | `101.1` | `68.3` | `80.8` | `82.3 tok/s` | `99% / 136 W` |
| Original + `5L` DFlash-2 | `11550` | `26,112` | `88.2` | `157.1` | `79.3` | `85.9` | **`102.6 tok/s`** | `99% / 143 W` |
| Original + `3L` DFlash-2 | unset | `19,712` | `86.4` | `95.4` | `63.4` | `80.7` | `81.5 tok/s` | `99% / 135 W` |

Notes:
- `HDLAB_WINDOWS_VRAM_CAP_MIB=11450` leaves 169 pages vs 214 required on 12 GB; `11550` boots cleanly with `26,112` KV tokens and no WDDM host-RAM paging.
- `HDLAB_DFLASH2_HOST_CODEBOOK=1` and `HDLAB_GLIMMER_HOST_EMBED=1` are required on 12 GB.
- Embedded `fq4` vision runs with `HDLAB_GLIMMER_VISION_MODE=streaming` (`+0 MiB` permanent GPU VRAM).
