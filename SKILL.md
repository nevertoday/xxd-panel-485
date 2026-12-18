---
name: xxd-panel-485
description: "XXD Panel 485｜Diagonal-Split Stipple: keeps the photo above and redraws its subject below as a simplified large form on a full-bleed tilted two-tone field, with a bright geometric colour field spilling from one area. Ultra-fine black ink lines sit unfilled across the diagonal split, paired with hard-edge flat fills and stippled fades; hues follow the photo at high-key value, contrasting a pale upper ground with a vivid lower one. Centred with even margins, book-spine type adds a concrete top-left title over a short rule and label note, a top-right circular badge, and a fresh bottom-left double-line archive code, any language, Chinese in simplified characters. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-485 or asks for diagonal-split stipple art or fine-line colour-block illustration from a photo."
---

# XXD Panel 485

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph above untouched and rebuilds its subject below as a contemporary line-and-colour-block illustration over a diagonally split two-tone field. Distilled into a simplified large form with a geometric bright colour field spilling from one focal area, it pairs ultra-fine black ink lines, hard-edge flat fills and dense-to-sparse stippled fades so unfilled transparent monoline contours sit over the diagonal boundary while colour dissolves from solid fill into fading stipples. Hues follow the photograph at a locked high-key value, contrasting a soft muted pale upper ground with a vivid high-chroma lower ground, clean, translucent, light and upbeat. On a gently tilted diagonal skeleton, the subject sits centred with lower-middle weight; the split ground runs full-bleed across the lower half, while artwork and type keep clear, even margins, generous negative space and nothing added to empty areas. Book-spine lettering matching the photograph's weight creates asymmetric balance in any language, Chinese in simplified characters: a top-left title naming an object, action or place over a thin short rule and exhibition-label note without platitudes, a top-right circular micro-text badge, and a bottom-left double-line rounded vertical frame with a fresh archive code per image. Reject low-key or muddy colours, soft gradients replacing stippled fades, thick outlines, horizontal or vertical splits, non-bleeding grounds, uneven margins, ornaments in empty space, sentimental platitudes, a missing rule, badge or double-line archive frame, reused codes, text on the photograph, and traditional Chinese characters.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-485/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-485-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
