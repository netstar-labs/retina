<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="retina -- Hash logos &amp; favicons, catch visual clones."/></picture>
</p>

<p align="center">
  <a href="#two-fingerprints-two-questions"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-two-fingerprints.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-two-fingerprints-light.svg"/><img src="./brand/readme/nav-two-fingerprints.svg" alt="Two Fingerprints"/></picture></a>&nbsp;
  <a href="#reading-real-favicons"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-real-favicons.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-real-favicons-light.svg"/><img src="./brand/readme/nav-real-favicons.svg" alt="Real Favicons"/></picture></a>&nbsp;
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>
</p>

<p align="center">
  <a href="#two-fingerprints-two-questions"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-phash-dhash-ahash-favicon.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-phash-dhash-ahash-favicon-light.svg"/><img src="./brand/readme/card-phash-dhash-ahash-favicon.svg" width="48.8%" alt="PHash, DHash, AHash &amp; Favicon"/></picture></a>&nbsp;
  <a href="#reading-real-favicons"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-pure-go-ico-bmp-decoders.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-pure-go-ico-bmp-decoders-light.svg"/><img src="./brand/readme/card-pure-go-ico-bmp-decoders.svg" width="48.8%" alt="Pure-Go ICO &amp; BMP Decoders"/></picture></a>
</p>

---
<!-- markframe:end -->

Visual fingerprinting for Go — **hash a brand's logo or favicon so a phishing page
that clones the pixels gives itself away, even when the domain and text do not**. Pure
Go, **zero dependencies**, `image/*` standard library only (no CGO). retina is the
**visual axis** of the netstar brand-protection family: `snare`/`unmask`/`echo` match a
*name* by edits, glyphs, and sound — retina matches the *image*.

```go
img, _ := retina.Decode(iconBytes)    // PNG/JPEG/GIF/ICO/BMP, decompression-bomb guarded
h := retina.PHash(img)                // 64-bit perceptual (DCT) hash
retina.Distance(h, brandPHash)        // small ⇒ looks like the brand

retina.Favicon(iconBytes)             // Shodan-compatible favicon hash (int32)
```

<!-- markframe:block:sec-two:start -->
<a id="two-fingerprints-two-questions"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-two.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-two-light.svg"/><img src="./brand/readme/section-sec-two.svg" width="100%" alt="01 -- Two Fingerprints, Two Questions"/></picture>
</p>
<!-- markframe:block:sec-two:end -->

<!-- markframe:block:retina-kinds:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-retina-kinds.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-retina-kinds-light.svg"/><img src="./brand/readme/table-retina-kinds.svg" width="100%" alt="TABLE 1 — PERCEPTUAL SIMILARITY VS EXACT-CONTENT FAVICON PIVOTING"/></picture>
</p>

<details>
<summary>Copy as Markdown</summary>

| Question | Function(s) | Kind |
| :--- | :--- | :--- |
| Does this look like the brand? | `PHash · DHash · AHash + Distance` | `perceptual (scale/edit robust)` |
| Who else serves this icon? | `Favicon` | `exact (Shodan http.favicon.hash)` |

<sub>TABLE 1 — PERCEPTUAL SIMILARITY VS EXACT-CONTENT FAVICON PIVOTING</sub>

</details>
<!-- markframe:block:retina-kinds:end -->

`PHash` is the most robust (brightness-invariant, DCT low-frequency); `AHash` the
cheapest coarse pre-filter; `DHash` keys on gradients. `Favicon` matches Shodan/Censys
exactly, so a hit **pivots straight into a Shodan search** for every host reusing the
icon.

<!-- markframe:block:sec-favicons:start -->
<a id="reading-real-favicons"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-favicons.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-favicons-light.svg"/><img src="./brand/readme/section-sec-favicons.svg" width="100%" alt="02 -- Reading Real Favicons"/></picture>
</p>
<!-- markframe:block:sec-favicons:end -->

`Decode` takes the format from the **bytes, not the filename** — a `favicon.ico` in the
wild is as often a PNG, a GIF, or a bare BMP as an actual icon. **ICO and BMP are decoded
here**, the standard library having no decoder for either: an icon's largest image wins
(ties by colour depth), the payload being an embedded PNG or a classic DIB at 1/4/8/16/24/32
bpp with its transparency mask. The colour depth comes from the bitmap header, never from
the icon directory's `bpp` field, which real icons leave at 0 or fill in wrongly.

**Transparency composites over white.** A logo or favicon usually ships on a transparent
background; hashed as-is that background reads as *black*, so the hash keys on the alpha
silhouette instead of the artwork — a dark and a white mark of the same shape then collide,
and neither matches a screenshot of the page. retina composites over white first, which is
what an unstyled page shows. Need a different backdrop? Composite it yourself with
`image/draw` before hashing.

WebP is the one format left out: decoding it would cost retina its zero dependencies.

## Where it fits

`vigil` surfaces a brand-adjacent domain from Certificate Transparency; `snare`/`unmask`/`echo`
score its *name*; retina scores the *page it serves* — a logo `PHash` close to the
brand's, or a favicon hash that Shodan shows on a hundred other hosts. Pairs with
`ditto` (text near-duplicate) for full page-clone detection, and feeds a visual signal
to `mirage`.

<!-- markframe:block:sec-quickstart:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-quickstart-light.svg"/><img src="./brand/readme/section-sec-quickstart.svg" width="100%" alt="03 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-quickstart:end -->

```go
// Match a candidate logo against a brand asset:
brand, _ := retina.Decode(brandLogoPNG)
cand, _ := retina.Decode(candidatePNG)
if retina.Distance(retina.PHash(brand), retina.PHash(cand)) <= 10 {
    // visually close — likely a clone
}

// Pivot on a favicon (compare to Shodan's http.favicon.hash):
fmt.Println(retina.Favicon(faviconBytes))
```

```sh
go run ./app/retina hash logo.png candidate.png   # file⇥phash⇥dhash⇥ahash (hex)
go run ./app/retina favicon favicon.ico            # file⇥shodan-hash
go run ./app/retina distance 30ba31cfceba3038 323233cdcc3233ce   # bit distance
```

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="04 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md)
- **Examples** — [example/README.md](example/README.md)

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="05 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| File | Purpose |
|---|---|
| [retina.go](retina.go) | `PHash`/`DHash`/`AHash`, `Distance`, `Decode`, and the grayscale-downscale + DCT internals |
| [ico.go](ico.go) | the ICO and BMP decoders the standard library lacks (icon directory, DIB, transparency mask) |
| [favicon.go](favicon.go) | `Favicon` — the Shodan-compatible MurmurHash3 favicon hash |
| [doc.go](doc.go) | package doc — the visual-axis metaphor and the two fingerprint kinds |
| [app/retina/](app/retina/main.go) | the CLI — `hash` · `favicon` · `distance` · `version` |

## Notes

- Go module `github.com/netstar-labs/retina`. **Standard library only** — no
  dependencies, no CGO. Build standalone with `GOWORK=off`.
- **Hostile-input safe.** `Decode` rejects an over-`MaxPixels` image at the header
  stage (decompression-bomb guard); the hashers and `Favicon` never panic on arbitrary
  input (fuzzed). Every offset an icon or bitmap declares is bounds-checked before use.
- **Verified against real icons.** The ICO/BMP decoders were checked over 4,756 `.ico`
  files found on a developer machine: 4,737 decode (the 19 that do not are WebP), and every
  genuine icon is **pixel-identical to Pillow's** decode of the same frame — bar the cases
  where Pillow trusts the directory's `bpp` field and retina does not, where retina is
  right and Pillow renders a legacy mask over a live alpha channel or fails outright.
- **Batch exit status.** The CLI reports a per-file error on stderr and keeps going, but
  exits non-zero if any file failed — `exit 0` means everything hashed.
- **Scope.** Fingerprinting only — retina does not fetch pages or screenshots (a
  `worker`/consumer job), do OCR, or run logo-detection ML. See
  [docs/architecture.md](docs/architecture.md) § "Deliberately out".

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
