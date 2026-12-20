# vimental-tools

Prebuilt helper binaries that the Vimental app downloads on demand into its own tools folder.

| Release | Contents |
| --- | --- |
| `whisper-<ref>` | `whisper-cli` built from [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) at tag `<ref>`: one statically linked file per platform (macOS arm64 with embedded Metal, macOS x86_64, Linux x86_64, Windows x86_64), plus `SHA256SUMS`. |

Builds run only through the manual `whisper-cli` workflow. whisper.cpp is MIT licensed; its license applies to these binaries.
