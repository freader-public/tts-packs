# FReader TTS Voice Packs

Offline neural TTS voice packs downloaded on demand by FReader.

| Pack | Language | Archive Size | License |
| --- | --- | --- | --- |
| `ru-vosk07-hybrid` | Russian (Vosk 0.7 Hybrid INT8 + `.vdict`) | 68.1 MB | [Apache 2.0](licenses/Apache-2.0.txt) |
| `ru-omographs-turbo31-int8` | Russian homographs (RUAccent turbo3.1 INT8) | 55.1 MB | [MIT](licenses/MIT.txt) |
| `intl-supertonic3-hybrid` | English + 29 languages (Supertonic-3 INT8 Hybrid) | 100.5 MB | [OpenRAIL-M](licenses/OpenRAIL-M.txt) |

The app fetches `manifest.json` from the latest GitHub Release (or `main`) and verifies SHA-256 before unpacking.

## Licensing & Notices

See [LICENSE](LICENSE), [NOTICE](NOTICE), and the full license texts in [`licenses/`](licenses/).
In particular, `intl-supertonic3-hybrid` contains INT8-quantized weights derived from `Supertone/supertonic-3` and is subject to the OpenRAIL-M use-based restrictions (Section 5 and Attachment A).
