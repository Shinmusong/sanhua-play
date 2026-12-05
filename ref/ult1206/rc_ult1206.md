# 散花一投 · 12/6 出图指示：奥义收尾爆炸 3 个方向的示意图（只是给制作人挑方向的样板，不进游戏）

## 目的
制作人觉得奥义（必杀）最后「炸出来」那一下很僵：现在是一张静止的爆炸贴纸从小放大到满屏，然后停着慢慢变透明。
要出 3 个方向的示意图给他挑：A 漫画冲击帧、B 漆弹炸开糊墙、C 逐帧翻页爆炸。一共 4 张图。

## 先注意（很重要，出过两次事故）
- 只用 Chrome 里的 Claude in Chrome 扩展，**新开一个标签页**操作 chatgpt.com，不动制作人已经打开的标签页。
- 每次打开新聊天后，**先读输入框**：如果里面已经有字（制作人没发出去的草稿），先把原文完整存成 `C:\Users\tlsql\Downloads\sanhua_ult1206\draft_backup.txt`，再清空输入框；全部出完图后，把原文原样填回输入框（不要发送）。回报里写明草稿有没有被动过。
- 下载文件夹里只碰 `sanhua_ult1206\` 这个文件夹（没有就新建）。不要打开、移动、删除别的文件。
- 不要对外发布任何东西；Artifact 保持私有。
- 每张图一个**新对话**，提示词英文原样发（``` 里的内容）。图出来后下载原图（PNG），按下面写的文件名存进 `sanhua_ult1206\`。
- 如果 ChatGPT 出的图明显不对（比如四格变成一格、出现大段文字），在同一个对话里补一句 `Please regenerate: <哪里不对>` 再出一次，两次都留着。

## 参考图（先下载到 `C:\Users\tlsql\Downloads\sanhua_ult1206\ref\`）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-xo6qus/ref/ult1206/sanhua_ref_style_std.png （游戏标准画风）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-xo6qus/ref/ult1206/sanhua_ref_ult_flight.jpg （奥义火球在压暗的战场上飞，战斗画面）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-xo6qus/ref/ult1206/sanhua_ref_ult_now.jpg （现在的收尾连拍，左到右，要改掉的）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-xo6qus/ref/ult1206/sanhua_ref_ult_boom5.jpg （现在的 5 种属性爆炸贴纸）

---

## 第 1 张：ult_A_storyboard.png（上传 style_std、ult_flight、ult_now）
```
Create ONE storyboard image, 1536x1024, landscape: FOUR tall portrait phone-screen panels side by side, left to right, thin dark gaps between them, each panel numbered 1-4 in a tiny corner circle (no other text). It shows the timeline of ONE finishing explosion of a super move in a street-graffiti mobile game.
The FIRST uploaded image is the visual style of the whole game (bold clean outlines, flat cel colours, halftone dots, sticker / poster feel). The SECOND image is the battle screen during the super move: top half = a street basketball court battlefield (graffiti wall behind) with small chibi enemies, darkened; bottom = team row and a puzzle orb board. A flaming FIREBALL (the super move) bounces around. The THIRD image shows the CURRENT finish (left to right): the fireball stops, the field brightens back, then ONE static explosion sticker scales up to cover the whole screen and just fades out. It looks stiff and cheap. We are redesigning it.
Draw each panel as the same battle screen (same camera, same layout; the explosion happens in the upper battlefield area, the orb board below stays visible but darker):
Panel 1 "GATHER" (0.15 s): the fireball has arrived at the centre of the battlefield, squashed slightly and glowing white-hot, thick black manga speed lines converge INTO it from all screen edges, the whole screen is darker and desaturated, enemies frozen mid-pose.
Panel 2 "IMPACT FRAME" (only 2 frames long): the whole battlefield becomes a high-contrast BLACK-AND-WHITE inverted manga impact frame: solid black background, a white jagged explosion silhouette bursting from the centre, enemies drawn only as white outlines, sharp white radial lines, a few cracked-glass shards. Only the tiny core keeps a hot orange colour.
Panel 3 "BURST": full colour returns: a bright white-yellow core, a thin orange SHOCKWAVE RING already expanding past the panel edges, the explosion split into separate chunky comic flame tongues, rocks and paint debris flying outward in different directions (NOT one solid sticker), enemies blown backwards, a thick halftone motion border suggesting camera shake.
Panel 4 "AFTERMATH": the explosion has broken apart: a few flame chunks falling with gravity, dark comic smoke puffs and halftone dots dissipating, a glowing orange scorch / paint-splat mark left on the court floor where it hit, knocked-out enemies with dizzy stars, colours of the field returning to normal.
No logos, no UI text, no damage numbers, no speech bubbles.
```

## 第 2 张：ult_B_storyboard.png（另开新对话，同样上传 style_std、ult_flight、ult_now）
同第 1 张的开头两段（从 `Create ONE storyboard` 到 `We are redesigning it.`，再加上 `Draw each panel as the same battle screen ...` 那一句），把四格的描述换成：
```
Panel 1 "SWELL" (0.2 s): the fireball arrives at the centre and swells like an over-filled PAINT BALLOON about to burst: wobbly round shape, cracks of light, glossy orange-red paint already leaking out of the cracks, short speed lines pointing inward, screen darker.
Panel 2 "SPLAT": it bursts into THICK GLOSSY PAINT: a huge star-shaped splash of orange-red paint with a ring of flying droplets, a white flash ring behind it, the comic sound word "SPLAT!" in chunky graffiti letters (this is the only text allowed).
Panel 3 "SLAP": separate paint blobs fly outward and SLAP onto the graffiti back wall, the court floor and the enemies, each blob flattening as it hits, enemies knocked back and splattered.
Panel 4 "DRIP": aftermath: paint dripping down the back wall in long runs, big orange-red splats remain on the wall and the court like fresh graffiti, enemies knocked out and covered in paint, colours of the field returning to normal.
No logos, no UI text, no damage numbers.
```

## 第 3 张：ult_C_flipbook.png（另开新对话，上传 style_std、ult_boom5）
```
Create a game EFFECT FLIPBOOK sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background, a 3x2 grid of SIX equal cells (each about 500x500 px), read left to right, top row then bottom row. Nothing touches the cell borders; every frame is centred on the SAME centre point and drawn at the SAME scale so the frames can be played in place like a hand-drawn anime explosion at 12 frames per second.
The FIRST uploaded image is the game's visual style (bold clean black outlines, flat cel colours, halftone dots). The SECOND image shows the current five explosion stickers (fire, water, wind, thunder, star); we only want the FIRE one, redrawn as an animated sequence in the same comic style.
Frame 1: a small bright white-yellow spark with 8 sharp rays, about 25% of the cell.
Frame 2: an expanding fireball core, white centre, orange flame edge, thick radial speed lines, about 55%.
Frame 3: PEAK: the full comic explosion, jagged flame tongues, white-hot centre, halftone shading, about 90% of the cell.
Frame 4: BREAKING UP: the explosion splits into separate flame tongues and the first dark smoke puffs, holes opening in the middle, a few chunks flying out, about 95%.
Frame 5: mostly dark grey-purple comic smoke rings with a few glowing embers and small flame bits, thinner, about 90%.
Frame 6: last wisps of smoke and 5-6 tiny sparks, mostly empty, fading shapes drawn with halftone dots (no soft gradients).
Keep the line style, colours and shapes CONSISTENT between frames, as if drawn by one animator. No text, no numbers, no cell borders, no grid lines, no drop shadow, no glow on the magenta.
```

## 第 4 张：ult_C_storyboard.png（另开新对话，上传 style_std、ult_flight、ult_now）
同第 1 张的开头两段（到 `We are redesigning it.`，再加 `Draw each panel as the same battle screen ...` 那一句），四格换成：
```
Panel 1 "SPARK": the fireball reaches the centre of the battlefield and pops into a small bright spark with sharp rays; screen still dark.
Panel 2 "PEAK": a hand-drawn anime-style comic explosion at its biggest, about 70% of the battlefield width (NOT covering the whole screen), white-hot centre, jagged flame tongues, the enemies near it lit orange.
Panel 3 "BREAK": the explosion breaks into separate flame tongues and dark comic smoke puffs with holes in the middle, embers flying.
Panel 4 "SMOKE": only thin dark smoke rings and a few sparks drifting up, knocked-out enemies, the field brightening back to normal.
The explosion in every panel must look like frames of ONE hand-drawn animation (same style, same centre).
No logos, no UI text, no damage numbers.
```

---

## 交回
4 张图（和重出的备份）都存进 `C:\Users\tlsql\Downloads\sanhua_ult1206\` 以后，把它们作为 files 发成一个**私有 Artifact**（标题「散花 奥义收尾样板 1206」），回报 Artifact 链接、每张图的文件名、草稿有没有被动过。
