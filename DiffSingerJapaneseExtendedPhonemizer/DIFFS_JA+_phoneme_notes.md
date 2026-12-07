PHONEMES:
Extremely common:
- Virtually every model supporting Japanese will have these.
- a, i, u, e, o, N,
- k, s, t, n, h, f, m, y, r, w,
- g, z, d, b, p, j, sh, ch, ts
Common:
- Most models will have these, but some choose to split them.
- ky, gy, ny, hy, by, py, my, ry
Unusual:
- Many models will not have these tagged with `ja/`, and may require replacement entries to phonemize properly.
- v (Accessible through romaji, or graphemes beginning with ヴ or ゔ)
- l (Accessible through romaji, or the katakana R-series)
- dz (Accessible through romaji, or graphemes beginning with づ or ぢ)
Outright weird:
- Many models will not have an equivalent for these at all, but they are used in such rare cases that it usually won't matter.
- sy, zy, ty, dy, fy(Accessible through romaji or graphemes containing ゃゅょ/ャュョ)


This phonemizer is made with the hope that one to many replacements are better supported soon, hence the overuse of Cy phonemes.

NOTE ON REPLACEMENT FORMATTING:
- When working with multi-dict DiffSingers, replacements should always go from untagged to tagged.
- {from: v, to: en/v} (to compensate for a missing ja/v)
- {from: fy, to: [ja/f, ja/y]} (in versions supporting one-to-many replacements, to compensate for a missing ja/fy)
