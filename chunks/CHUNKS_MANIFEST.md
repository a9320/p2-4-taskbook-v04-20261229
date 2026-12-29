# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13098 字节，SHA-256 `1bd1f2442ba8d3017015561882f0c0dd00c72d238825a1531eb81c1d9b2d54c9`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17464 个字符的 base64 串；`base64.b64decode(...)` 后应为 13098 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `c1d0c2bf4075b9a0f991fac8fec79edb33588dddb7688d33157b9924eb0cf489` | 6000 | `3490ddd50ce4399cb44918d58ac62d18ded942af1053a361a83b3f649ea6178f` |
| `part02.txt` | 8000 | `d3b0d5cc2e8b435a9ca97a2cc9370db168833764335611aea34a2e582be11181` | 6000 | `82b2df0adc86cdd407c6df23f6bdfee7e05ef6e3e831b5d0671bee55e0e7a834` |
| `part03.txt` | 1464 | `a69fce1d69ff9a35977853af806b865644ed64448fd19b9cc048cd17659db4f8` | 1098 | `8fadb67dd71316ad53b01127c0a9f1b49b58fc6406a6e0b9963201bf0ab19332` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "c1d0c2bf4075b9a0f991fac8fec79edb33588dddb7688d33157b9924eb0cf489", "decoded_bytes": 6000, "decoded_sha256": "3490ddd50ce4399cb44918d58ac62d18ded942af1053a361a83b3f649ea6178f"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "d3b0d5cc2e8b435a9ca97a2cc9370db168833764335611aea34a2e582be11181", "decoded_bytes": 6000, "decoded_sha256": "82b2df0adc86cdd407c6df23f6bdfee7e05ef6e3e831b5d0671bee55e0e7a834"}, {"part": "part03.txt", "chars": 1464, "text_sha256": "a69fce1d69ff9a35977853af806b865644ed64448fd19b9cc048cd17659db4f8", "decoded_bytes": 1098, "decoded_sha256": "8fadb67dd71316ad53b01127c0a9f1b49b58fc6406a6e0b9963201bf0ab19332"}]
```

