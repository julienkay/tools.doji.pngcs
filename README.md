# PNGCS

Reads and writes PNG files in C#, including text metadata, which Unity's `EncodeToPNG` can't write.

[OpenUPM](https://openupm.com/packages/tools.doji.pngcs/) · [Documentation](https://docs.doji-tech.com/tools.doji.pngcs/) · [Changelog](tools.doji.pngcs/CHANGELOG.md) · [More packages](https://www.doji-tech.com/)

## Installation

<details>
<summary>Install from OpenUPM</summary>

1. In **Edit > Project Settings > Package Manager**, add a scoped registry:
   - Name: `OpenUPM`
   - URL: `https://package.openupm.com`
   - Scope: `tools.doji`
2. In **Window > Package Manager**, open **My Registries** and install **PNGCS**.

Or, with the [OpenUPM CLI](https://openupm.com/docs/getting-started-cli.html): `openupm add tools.doji.pngcs`

</details>

## Usage

```csharp
using Doji.Pngcs;

PngCS.AddMetadata("image.png", "parameters", "a cat, 20 steps, seed 42");
string parameters = PngCS.GetMetadata("image.png", "parameters");
```

`AddMetadata` rewrites an RGB or RGBA file with the new text chunks. For full control, `PngReader` and `PngWriter` read and write images row by row, with all standard chunks.

## Development

Open `projects/Pngcs` in Unity to work on the package.

## Acknowledgements

- [pngcs](https://github.com/leonbloy/pngcs) by Hernán J. González, which this package is a fork of. See [Third Party Notices](tools.doji.pngcs/Third%20Party%20Notices.md).
- Unity's [SharpZipLib](https://docs.unity3d.com/Packages/com.unity.sharp-zip-lib@latest) package, which compresses the image data.

---

<sub>Made by [Doji Technologies](https://www.doji-tech.com/)</sub>
