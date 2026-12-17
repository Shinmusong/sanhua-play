# 散花一投 · 12/9 出图指示（第 2 轮）：友情技特效零件表，B 漫画冲击风

## 目的
制作人从上一轮样板里选了 **B 漫画冲击**（fs_B_attack.png、fs_B_support.png）。现在要出真正进游戏的特效零件：每个零件单独一块，摆在纯洋红底上，游戏里再切开、组合、做动画。
一共 4 张表。

## 先注意（和上一轮一样，出过两次事故）
- 只用 Chrome 里的 Claude in Chrome 扩展，**新开一个标签页**操作 chatgpt.com，不动制作人已经打开的标签页。
- 每次打开新聊天后，**先读输入框**：有字（制作人的草稿）就先原样存成 `C:\Users\tlsql\Downloads\sanhua_fs1209\draft_backup2.txt`，再清空；全部出完后原样填回，不发送。回报写明草稿有没有被动过。
- 下载文件夹里只碰 `sanhua_fs1209\`。不对外发布，Artifact 保持私有。
- 每张表一个**新对话**，提示词英文原样发（``` 里的内容）。下载原图 PNG，按文件名存进 `sanhua_fs1209\parts\`。
- 每张都检查：底色是不是纯洋红、零件有没有互相碰到或碰到边、数量对不对、有没有多出文字。不对就在同一对话补 `Please regenerate: <哪里不对>`，两版都留（_v2）。

## 参考图（都已经在 `sanhua_fs1209\` 里）
- `ref\sanhua_ref_style_std.png`（游戏画风）
- `fs_B_attack.png`、`fs_B_support.png`（制作人选定的方向）

每张表都上传这 3 张。

---

## 表 1：fs_parts_1.png（打伤害①，白色，游戏里按属性染色）
```
Create a game VFX SPRITE SHEET, 1536x1024, landscape, flat PURE MAGENTA (#FF00FF) background everywhere between the pieces.
The FIRST uploaded image is the visual style of the game. The SECOND image is the chosen effect direction "MANGA IMPACT": thick black outlines around every effect shape, flat fills, halftone dots, jagged spiky shapes, speed lines.
IMPORTANT COLOUR RULE: draw every piece in PURE WHITE fills with THICK BLACK outlines and LIGHT GREY halftone shading only (no other colours at all). The game will tint them to red / blue / green / yellow / purple at runtime.
Every piece is separate, with at least 40 px of magenta around it; nothing touches another piece or the image border. No text, no numbers, no grid lines, no drop shadow, no glow on the magenta.
Pieces, left to right, top to bottom:
Row 1:
1. HIT STAR: a big spiky comic impact star (12 sharp uneven spikes, white centre, black outline, a few short speed lines around it), about 230x230 px.
2-5. EXPLOSION FLIPBOOK, four frames of ONE comic explosion, each about 260x260 px, all centred the same way so they play in place: frame 2 = small bright spark with sharp rays (small, 40% of the cell); frame 3 = full jagged explosion at its biggest with a white-hot centre and halftone shading (fills the cell); frame 4 = explosion breaking apart into separate jagged flame tongues with holes in the middle and flying chunks; frame 5 = only comic smoke puffs (white with grey halftone) and a few chunks.
Row 2:
6. SHOCKWAVE RING: a wide hollow ring made of jagged spiky shock lines, thick black outline, empty magenta in the middle, seen slightly from above (ellipse 2:1), about 560x280 px.
7. A second shockwave ring, thinner and more broken (dashed spiky segments), same ellipse size, about 560x280 px.
8. GROUND CRACK: a comic ground impact crack mark seen from above, white with black outline and grey halftone, about 300x150 px.
```

## 表 2：fs_parts_2.png（打伤害②，白色，游戏里按属性染色）
```
Create a game VFX SPRITE SHEET, 1536x1024, landscape, flat PURE MAGENTA (#FF00FF) background everywhere between the pieces.
The FIRST uploaded image is the visual style of the game. The SECOND image is the chosen effect direction "MANGA IMPACT": thick black outlines, flat fills, halftone dots, jagged spiky shapes, speed lines.
IMPORTANT COLOUR RULE: draw every piece in PURE WHITE fills with THICK BLACK outlines and LIGHT GREY halftone shading only (no other colours). The game tints them at runtime.
Every piece is separate, with at least 40 px of magenta around it; nothing touches another piece or the image border. No text, no numbers, no grid lines, no drop shadow.
Pieces:
Row 1 (full width):
1. LASER BEAM SEGMENT: one long straight HORIZONTAL beam, about 1300x110 px: a white-hot core band, a thick black outline on the top and bottom edges only, horizontal speed lines and a few jagged electric notches along the edges. Both LEFT and RIGHT ends are cut perfectly STRAIGHT and VERTICAL (no rounded or pointed ends), and the pattern is even along the whole length so the middle can be repeated seamlessly.
Row 2:
2. LASER MUZZLE BURST: a spiky comic flash burst (like a gunshot star) with a white centre, about 260x260 px.
3. HOMING BULLET: a comic energy bullet flying to the RIGHT: round white head with a black outline and a short jagged spiky tail behind it pointing left, about 220x110 px.
4. TRAIL PUFFS: three small comic smoke puffs in a row, small / medium / large (about 40, 60, 80 px), white with grey halftone and black outline.
5. SPREAD SHARD: a sharp four-pointed star shard (like a throwing star made of light), about 110x110 px.
Row 3:
6. METEOR: a comic rock wrapped in jagged flames, falling diagonally DOWN-LEFT (flames trail up-right), thick black outline, white with grey halftone, about 260x260 px.
7. METEOR IMPACT: a wide comic crater burst seen slightly from above: jagged spikes shooting up and out, chunks of rock flying, about 400x260 px.
8. SMALL HIT SPARK: a small spiky spark burst with 6 sharp rays, about 120x120 px.
```

## 表 3：fs_parts_3.png（辅助：回复 / 应援 / 奥义加速，用真颜色，不染色）
```
Create a game VFX SPRITE SHEET, 1536x1024, landscape, flat PURE MAGENTA (#FF00FF) background everywhere between the pieces.
The FIRST uploaded image is the visual style of the game. The SECOND and THIRD images are the chosen effect direction "MANGA IMPACT": thick black outlines, flat cel colours, halftone dots, jagged spiky shapes, speed lines.
Draw the pieces IN THEIR REAL COLOURS as listed. Avoid any magenta-like pink-purple in the FILL of pieces (use warm hot pink #FF5FA8 for pink and violet #8A5CFF for purple so they stay different from the magenta background). Every piece is separate, with at least 40 px of magenta around it; nothing touches another piece or the image border. No text, no numbers, no grid lines, no drop shadow.
Row 1 = HEAL (hot pink #FF5FA8, white highlights, black outline):
1. PINK BURST: a spiky comic burst ring around an EMPTY centre (where a character stands), about 300x300 px.
2. HEART: one chunky comic heart with a black outline and a white shine, about 90x90 px.
3. BAR FLASH: a long horizontal spiky flash strip (for a health bar lighting up), jagged top and bottom edges, about 700x90 px.
Row 2 = CHEER (gold #FFC83D, white highlights, black outline):
4. GOLD STARBURST: a big spiky starburst with long sharp rays, solid centre, about 320x320 px.
5. STAR: a chunky five-pointed comic star, about 90x90 px.
6. PORTRAIT FLASH: a square frame made of jagged gold spikes around an EMPTY square centre (for a character portrait lighting up), about 170x170 px.
Row 3 = SUPER CHARGE (violet #8A5CFF, white highlights, black outline):
7. VIOLET BURST: a spiky comic burst ring around an EMPTY centre, about 300x300 px.
8. UP CHEVRONS: a double chevron arrow pointing UP, chunky, about 100x110 px.
```

## 表 4：fs_parts_4.png（辅助：护盾 / 嘲讽，用真颜色，不染色）
```
Create a game VFX SPRITE SHEET, 1536x1024, landscape, flat PURE MAGENTA (#FF00FF) background everywhere between the pieces.
The FIRST uploaded image is the visual style of the game. The SECOND and THIRD images are the chosen effect direction "MANGA IMPACT": thick black outlines, flat cel colours, halftone dots, jagged spiky shapes, speed lines.
Draw the pieces IN THEIR REAL COLOURS as listed. Every piece is separate, with at least 40 px of magenta around it; nothing touches another piece or the image border. No text, no numbers, no grid lines, no drop shadow.
Row 1 (full width) = SHIELD (light blue #6FD3FF, white highlights, black outline):
1. BARRIER WALL SEGMENT: one long straight HORIZONTAL energy wall seen from the front, about 1300x160 px: a translucent-looking light-blue hexagon pattern band, a bright jagged crackling top edge, a solid bottom edge with a black outline. Both LEFT and RIGHT ends are cut perfectly STRAIGHT and VERTICAL and the pattern is even so the middle can be repeated seamlessly.
Row 2:
2. SHIELD BURST: a light-blue spiky comic burst ring around an EMPTY centre, about 300x300 px.
3. SHIELD ICON: a chunky light-blue shield emblem with a white shine and black outline, about 120x140 px.
Row 3 = TAUNT (orange #FF8A2A, white highlights, black outline):
4. AGGRO AURA: a big jagged flame-like aura ring around an EMPTY centre with sharp spikes pointing outward, about 320x320 px.
5. DOWN ARROW: a chunky orange arrow pointing DOWN, black outline, about 90x110 px.
6. ANGER MARK: the classic comic anger vein mark (four curved bits in a cross), orange-red, about 80x80 px.
```

---

## 交回
4 张表（和 _v2）存进 `C:\Users\tlsql\Downloads\sanhua_fs1209\parts\`，作为 files 发成一个**私有 Artifact**，标题「散花 友情技零件表 1209」。回报 Artifact 链接、文件名、草稿有没有被动过、哪几张重出过以及原因。
