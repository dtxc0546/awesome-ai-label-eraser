# Awesome AI Label Eraser

A practical reference and lightweight client-side script for inspecting and removing embedded AI labels and image metadata (PNG generation prompts/workflows, EXIF/GPS, XMP, text chunks) and checking Content Credentials (C2PA) containers—without uploading your photos to a server.

> **Online Zero-Upload Version (No Install Required):** Try **[AI Label Eraser](https://ailabeleraser.com/)** directly in your browser. It is 100% client-side, free, requires no account, supports JPG/PNG/WebP/HEIC/AVIF (lossless container rewrite, no pixel re-encoding), and handles batch processing up to 10 photos exported as a ZIP archive.

## What Embedded Metadata Lives in AI & Camera Photos?

| Metadata Type | Typical Contents | Common Sources |
| --- | --- | --- |
| **PNG Text Chunks (`tEXt` / `iTXt` / `zTXt`)** | Prompts, negative prompts, seed, CFG, sampler, workflow JSON | Stable Diffusion, ComfyUI, Automatic1111, NovelAI |
| **EXIF** | Camera model, timestamps, GPS coordinates, software tags | Smartphones, DSLRs, image editors |
| **XMP** | Creator credits, editing history, AI generation tags | Adobe tools, DAM software, generative platforms |
| **C2PA / Content Credentials** | Provenance manifests stored in JUMBF/APP11 containers | Content-credentials-enabled generators & cameras |

## Lightweight Client-Side PNG Metadata Stripper (Browser JS)

If you only need a minimal PNG chunk stripper in the browser (removing `tEXt`, `iTXt`, `zTXt`, and `eXIf` chunks without re-encoding pixels):

```js
/**
 * Losslessly removes PNG text & EXIF chunks in-browser without re-encoding pixels.
 * @param {ArrayBuffer} buffer - Raw PNG file bytes
 * @returns {Blob} Cleaned PNG Blob
 */
export function stripPngMetadata(buffer) {
  const bytes = new Uint8Array(buffer);
  const view = new DataView(buffer);
  const PNG_SIG = [137, 80, 78, 71, 13, 10, 26, 10];
  for (let i = 0; i < 8; i++) {
    if (bytes[i] !== PNG_SIG[i]) throw new Error("Not a valid PNG file");
  }

  const STRIP_TYPES = new Set(["tEXt", "iTXt", "zTXt", "eXIf"]);
  const chunks = [bytes.slice(0, 8)];
  let offset = 8;

  while (offset < bytes.length) {
    const length = view.getUint32(offset);
    const type = String.fromCharCode(
      bytes[offset + 4],
      bytes[offset + 5],
      bytes[offset + 6],
      bytes[offset + 7]
    );
    const totalLength = 12 + length;
    if (!STRIP_TYPES.has(type)) {
      chunks.push(bytes.slice(offset, offset + totalLength));
    }
    offset += totalLength;
  }

  return new Blob(chunks, { type: "image/png" });
}
```

## Need Multi-Format, Selective Cleaning & C2PA Inspection?

The snippet above only handles PNG text/EXIF chunks. For full multi-format support (**JPG, PNG, WebP, HEIC, AVIF**), selective group removal (e.g., clearing GPS while keeping orientation/credits), C2PA container inspection, byte-for-byte pixel verification, and batch processing (up to 10 photos to ZIP), use the free browser app:

- **Live Tool:** [https://ailabeleraser.com/](https://ailabeleraser.com/)
- **Privacy:** 100% client-side in browser memory — zero uploads, no account required.
- **Note:** Metadata cleaning removes embedded container data; it does not remove visible pixel watermarks or alter platform-side labels.

## License

MIT
