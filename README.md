特にコードは無いけど

- `uv sync`
- `./demucs-xpu <曲.mp3>`

するだけで以下環境で簡単にdemucsするためのプロジェクト。

Acer Swift Go 14 AI/Intel Core Ultra 7 258V/Intel Arc 140V/32GB RAM
Kubuntu 26.04 LTS

## 注意: システムのoneAPIと混ぜない

XPU版torchのwheelはIntelランタイム（intel-sycl-rt等）を自前で持っている。
`/opt/intel/oneapi/setvars.sh` を読み込んだシェルで実行すると、
`LD_LIBRARY_PATH` 経由でシステム側の `libur_loader.so` が優先され、
以下のエラーになる。

```
ImportError: ... libsycl.so.9: undefined symbol: urKernelSetArgLocal, version LIBUR_LOADER_0.12
```

`./demucs-xpu` は `LD_LIBRARY_PATH` を外して実行するラッパー。
直接叩くなら:

```bash
env -u LD_LIBRARY_PATH uv run demucs --device xpu <曲.mp3>
```
