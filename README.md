# audio-mcp-releases

Public wheel releases for the `Qing-Audio` modular audio MCP servers.

> Source repositories are private under `Qing-Audio`:
> `ardour-mcp`, `sv2-mcp`, `komplete-mcp`, `sonic-mcp`, `vocaloid-mcp`, `cubase-mcp`, `audio-hub-mcp`, `music-rag-mcp`.

## Included Wheels (`v0.1.0`)

| Package | Wheel | Purpose |
| --- | --- | --- |
| `ardour-mcp` | `ardour_mcp-0.1.0-py3-none-any.whl` | Ardour 9 MCP proxy, CLI wrappers, Lua timespan/stem/A-B export & mailbox bridge |
| `sv2-mcp` | `sv2_mcp-0.1.0-py3-none-any.whl` | Synthesizer V Studio 2 Pro `.svp` R/W, vocal presets & resident Lua mailbox bridge |
| `komplete-mcp` | `komplete_mcp-0.1.0-py3-none-any.whl` | Native Instruments Komplete Kontrol / Kontakt catalog, NKSF parser & two-tier RAG sync |
| `sonic-mcp` | `sonic_mcp-0.1.0-py3-none-any.whl` | Audio analysis JSON metrics, vision-model PNG plots (waveform/spectrogram/A-B diff), `.sv` & Piper/Vamp |
| `vocaloid-mcp` | `vocaloid_mcp-0.1.0-py3-none-any.whl` | VOCALOID 6/7 project inspection, `.vprx` writer & `.vsqx` validation |
| `cubase-mcp` | `cubase_mcp-0.1.0-py3-none-any.whl` | Cubase install/plugin/key-command inspection & MIDI Remote bridge scaffold |
| `audio-hub-mcp` | `audio_hub_mcp-0.1.0-py3-none-any.whl` | Monolithic orchestrator MCP (`stem`, `render`, `audit`, `analyze_audio`) + Streamable HTTP `:4830` & CLI |
| `music-rag-mcp` | `music_rag_mcp-0.1.0-py3-none-any.whl` | Semantic FTS5/RAG search over instruments, chords, and mixing tips |

## Install

Download any `.whl` (and `SHA256SUMS.txt`) from the [Releases](https://github.com/Qing-Audio/audio-mcp-releases/releases) page and install with `uv` or `pip`:

```bash
uv pip install https://github.com/Qing-Audio/audio-mcp-releases/releases/download/v0.1.0/audio_hub_mcp-0.1.0-py3-none-any.whl
```

Verify checksums before installing:

```powershell
Get-FileHash *.whl -Algorithm SHA256
```
