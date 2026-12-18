# pdf-ua-browser-checker

[![CI](https://github.com/PastLiiight/pdf-ua-browser-checker/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/pdf-ua-browser-checker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-181818.svg)](LICENSE)
[![Zero Upload](https://img.shields.io/badge/Privacy-100%25_Client--Side-123C70.svg)](#privacy--architecture)

Single-file, zero-dependency, **100% browser-local** structural pre-checker for **ADA Title II**, **EU EAA**, **WCAG 2.1 AA**, and **PDF/UA** document accessibility.

- **Zero-install hosted version:** [https://pastlight.dev/pdf-check.html](https://pastlight.dev/pdf-check.html)
- **Need manual deep PDF/UA remediation or accessible HTML5 conversion?** [https://pastlight.dev/pdf-accessibility.html](https://pastlight.dev/pdf-accessibility.html)

---

## What It Inspects Locally in Browser RAM

Drop any PDF (versions `1.3`–`2.0`, including Flate-compressed `/ObjStm` object streams via native browser `DecompressionStream`) to inspect internal PDF dictionary objects in ~200 ms with zero file uploads:

| Check | PDF Object / Signal | Standard Reference |
| --- | --- | --- |
| **Tagged Structure Tree** | `/StructTreeRoot` & `/MarkInfo` (`/Marked true`) | PDF/UA 7.1 · WCAG 1.3.1 |
| **Primary Language** | Document catalog `/Lang` | PDF/UA 7.2 · WCAG 3.1.1 |
| **Document Title Display** | `/Title` & `/ViewerPreferences` `/DisplayDocTitle true` | PDF/UA 7.1 · WCAG 2.4.2 |
| **Bookmarks / Outlines** | `/Outlines` navigation tree | WCAG 2.4.5 |
| **Reading-Order Tabbing** | Page `/Tabs /S` (Follow Document Structure) | PDF/UA 7.18 · WCAG 2.4.3 |
| **Figure Alternative Text** | `/Figure` vs. `/Alt` attribute presence estimation | PDF/UA 7.3 · WCAG 1.1.1 |
| **Export Pipeline Traps** | Producer/creator detection for macOS Quartz, Canva, PowerPoint, and InDesign untagged exports | Common remediation root causes |

Includes two built-in synthetic test fixtures (*untagged macOS Quartz brochure* and *compliant tagged PDF/UA*) so you can verify output immediately without supplying a local file.

## Local Usage (Zero Build Step)

No `npm`, no `pip`, no bundler, and no external CDN scripts:

```bash
git clone https://github.com/PastLiiight/pdf-ua-browser-checker.git
cd pdf-ua-browser-checker
python3 -m http.server 8000
```

Then open `http://localhost:8000/` (or open `index.html` directly in Chromium, Firefox, or Safari).

## Privacy & Architecture

- **Single self-contained file**: all HTML, CSS, binary PDF parser, and Flate `/ObjStm` decompression live inside [`index.html`](./index.html).
- **Zero server upload**: dropped PDFs are read solely via the browser `File` / `ArrayBuffer` API in local memory and work completely offline.
- **Bilingual & accessible UI**: supports English and Chinese (`EN` / `中文`), light/dark optical themes, keyboard skip links, and `aria-live` status updates.

## Scope & Limitations

This tool is a fast **structural pre-checker** for triaging untagged or misconfigured PDFs before publication or remediation scoping. Structural tags alone do not guarantee full human usability; final conformance audits should also verify logical reading order, table headers, color contrast, and screen-reader behavior (NVDA, JAWS, VoiceOver) alongside validators such as veraPDF or PAC.

For high-volume public-sector archives or complex forms requiring human-verified PDF/UA remediation and semantic HTML5 conversion, see [pastlight.dev/pdf-accessibility.html](https://pastlight.dev/pdf-accessibility.html).

## More Local-First Developer Tools & Enterprise MCP by Past Light

- **Zero-Port Offline IDE & AI-Agent Pre-Commit Gates (8 JetBrains Plugins, 55 Stdio MCP Tools):** [PastLiiight/local-precommit-mcp-gates](https://github.com/PastLiiight/local-precommit-mcp-gates)
- **Enterprise Self-Hosted Streamable-HTTP Docker MCP & Security Audits:** Fixed-scope `$490` MCP/AI-app security audits, `$1,800–$3,500` private OAuth + Audit Log Docker MCP builds, and team offline licensing at [pastlight.dev/ai-rescue.html](https://pastlight.dev/ai-rescue.html) · [pastlight.dev](https://pastlight.dev/)

## License

MIT — see [LICENSE](./LICENSE).
