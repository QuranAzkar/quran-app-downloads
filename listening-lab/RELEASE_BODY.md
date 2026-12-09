**Listening lab files (test builds only).** Downloaded once by the Quran & Adhkar app's
listening lab, only in a test build and only when the tester asks; checked by size and SHA-256
before use. Nothing is uploaded: the voice never leaves the phone.

| File | Bytes | SHA-256 | From |
|---|---|---|---|
| `tilawa-v2-lite-c16-l128-int8.onnx` | 24,684,101 | `46a9eb19dd20174dd7236364202f98d6f35027c6aba9e1c550d4ad69f34557af` | Tilawa v2 lite, `https://tilawa.dev/v2/models/tilawa-v2-lite-c16-l128-int8/1/model.onnx` (renamed only) |
| `tilawa-v2-full-c16-l128-int8.onnx` | 67,805,289 | `755f72bd74d7a1867823ad1a5849c04439454a0fbf571713a49168a01c157f8a` | Tilawa v2 full, `https://tilawa.dev/v2/models/tilawa-v2-full-c16-l128-int8/1/model.onnx` (renamed only) |
| `ref-v3.json` | 8,517,218 | `e99a307aec4fd5d5d5bf8f3ad0d9dcb7f6f92c92f3e98c56a0ece874482d1c37` | Tilawa's word list, `@tilawa/core` 2.1.0 `assets/ref-v3.json` (also `https://tilawa.dev/v2/reference/ref-v3.json`) |
| `TILAWA_LICENSE.txt` | 1,065 | `aaba1020f09b4d3798b1d6965d7ead0c0ddbaf5252a949fa5cc8120c2b8f27e5` | Tilawa's `LICENSE` (MIT), unchanged |
| `TILAWA_NOTICE.md` | 7,256 | `d0ab594f055ec8075648c309938850e198f557ac89619f5509b44b1e42ef6adf` | Tilawa's `NOTICE.md`, unchanged |

**Credit.** Listening models and word list: **Tilawa (tilawa.dev)**, by yazinsai,
<https://github.com/yazinsai/tilawa>. The model weights are released under
**CC BY 4.0** (<https://creativecommons.org/licenses/by/4.0/>); the code and the word list
under the **MIT License** (`TILAWA_LICENSE.txt`). The files are unchanged; only the two model
files are renamed (both are called `model.onnx` on tilawa.dev). The models are trained on the
sources listed in `TILAWA_NOTICE.md` (tlog by Tarteel, CC BY 4.0; MIT, CC0-1.0 and Apache-2.0
datasets; consented recordings). The word list is phonemised from the Tanzil Uthmani text
with quran-transcript (MIT); Tanzil (<https://tanzil.net>) is its source. In the app it is a
hidden index only: the words shown are always the app's own Quran text.

Hafs only. Children's voices and fast recitation (hadr) were not evaluated by Tilawa.
