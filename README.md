# ecommerce-image

Turn one Temu / Amazon product link or photo into a ready-to-list image set.

Default set, 6 images:
- 1 white-background main image
- 1 size chart
- 4 lifestyle scenes

## How it works

Fixed pipeline, in order:

1. **Read the product page, lock the product.** Read-only: count the gallery, deduplicate it, note colour, pattern, text, angle, scene, and the listed sizes. Write a product identity lock and calculate the front ratio (length ÷ height) before generating anything.
2. **Replicate the product, cut it out on white.** The white-background image is the replicated product on pure white — not the original photo with its background removed. This image is the master for the whole set.
3. **Size chart.** Numbers only from the listed sizes, cm/inch, one row per size.
4. **4 lifestyle scenes.** Same product as the white-background master, different real-use scenes, no faces.
5. **Verify each image, then deliver.** Wrong text or a stretched product means regenerating that one image only.

Canvas vs. product ratio are separate: the canvas is 1:1, the product keeps its listed ratio (e.g. 35×25 cm = 1.4:1). Do not stretch the product to fill the square.

Seller overlays (e.g. `2D FLAT PRINTING`) are not part of the product and are removed by default. Add one back only on the image the user names.

## Install

### Claude Code / Codex / Cursor (Agent Skills)

```bash
npx skills add dpw6x2m/ecommerce-image
```

Or copy the folder manually:

```bash
cp -r ecommerce-image ~/.claude/skills/
```

### Muse

Copy the folder to `~/workspace/custom-skills/` and use the alias “电商出图”.

## Use

Send a product link or a product photo and say what you want, for example:

- “按这个链接出一套 6 张图”
- “帮我做一张白底主图”
- “换个厨房场景”

The skill asks for a plan first, then generates in batches if the platform limits images per response (e.g. 4 + 2).

## Files

- `SKILL.md` — the skill itself
- `skill.yaml` — metadata
- `assets/` — worked-example before/after images
- `LICENSE` — MIT

## License

MIT
