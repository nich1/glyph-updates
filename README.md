# glyph-updates

The update feed for [Glyph](https://github.com/nich1/glyph-browser), served by
GitHub Pages at `https://nich1.github.io/glyph-updates/`.

Glyph checks `update/<channel>/<build target>/update.xml`. Each file names the
newest signed update for that channel and target, or offers nothing
(`<updates></updates>`). The updates themselves are release assets of
`nich1/glyph-browser`, signed with Glyph's own key; Glyph refuses any update
that is not.

Managed by glyph-browser's release and nightly workflows: do not edit by hand.
