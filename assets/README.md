# Assets

[MapleStory](maplestory/) groups game artwork by category. Static images use descriptive filenames such as `hover.png`. Animation sequences keep their own directories with numbered frames, such as `magic-claw/hit/0.png`, `slime/die1/0.png`, and `cursor/pointer/0.png`. Frame indices follow the original WZ order; an animation with one frame still keeps its directory.

Each asset's README identifies the game locale, client version, and WZ source of the original artwork. A derived image adds a descriptive suffix and its README records the source and edit. For example, [the book banners](maplestory/ui/monster-book/page-info/) use `-banner` for a crop of the adjacent full overlay.
