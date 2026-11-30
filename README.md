# Maximoog

Model D-3 Synth – JUCE-basierter VST3-Synthesizer.

## Builds (CI)

- **Windows VST3**: Artefakt `Model-D-3-Synth-Windows-VST3` (gepacktes Zip: `dist/Model-D-3-Synth-Windows-VST3.zip`)
- **macOS VST3** (Universal Binary, arm64 + x86_64): Artefakte `Model-D-3-Synth-macOS-VST3` bzw. `Model-D-3-Synth-macOS-VST3-zip`

## Lokal bauen

### macOS

```bash
cmake -B build -G Xcode -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
cmake --build build --config Release --target ModelD3Synth_VST3
```

### Windows

```bash
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --target ModelD3Synth_VST3
```
