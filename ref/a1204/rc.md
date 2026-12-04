# 散花一投 · 12/4 晚出图指示（策略卡卡面 / 武器图标 / 喷涂台喷罐 三套样板 + 策略卡演出零件）

## 目的
制作人 12/4 语音定稿：壁画兽改名「策略卡」、画风改成「可爱的街头墙壁涂鸦画」；武器图标换新；强化加「喷涂台 + 喷罐摇三下」的过程演出。
这次在 ChatGPT 出 **9 张样板**（给制作人挑画风）+ **3 张零件表**（直接用进游戏的演出零件）。交回后由云端切图、装进游戏。

## 先注意（很重要，出过两次事故）
- 只用 Chrome 里的 Claude in Chrome 扩展，**新开一个标签页**操作 chatgpt.com，不动制作人已经打开的标签页。
- 每次打开新聊天后，**先读输入框**：如果里面已经有字（制作人没发出去的草稿），先把原文完整存成 `C:\Users\tlsql\Downloads\sanhua_art1204\draft_backup.txt`，再清空输入框；全部出完图后，把原文原样填回输入框（不要发送）。回报里写明草稿有没有被动过。
- 下载文件夹里只碰 `sanhua_art1204\` 这个文件夹。不要打开、移动、删除别的文件。
- 不要对外发布任何东西；Artifact 保持私有。
- 每张图一个**新对话**，提示词英文原样发（``` 里的内容）。

## 参考图（已经放在 C:\Users\tlsql\Downloads\sanhua_art1204\ref\）
- `sanhua_ref_style_std.png`：游戏的标准画风（首页 + 抽卡两屏）。
- `sanhua_ref_card_now.jpg`：现在的策略卡（旧的「壁画兽」图，要换掉的）。
- `sanhua_ref_weapons_now.jpg`：现在的武器图标（借的旧图，要换掉的）和稀有度框。
- `sanhua_ref_enh_now.jpg`：现在的强化结果窗（强化没有过程，只有这个窗）。
- `sanhua_ref_battle_now.jpg`：战斗画面（上面是篮球场，球场后面有一道涂鸦墙）。

---

## 一、策略卡卡面样板（3 张，同一张卡三种画法）

### 第 1 张：card_A.png（上传 style_std、card_now、battle_now）
```
Create ONE card illustration for a mobile game, 1024x1536, portrait. Street-graffiti world, CUTE mood.
The subject: "Paint-Bomb Chick" — a chubby little rooster chick holding / riding a round cartoon paint bomb with a lit fuse, paint splashing out. It is a TACTICS CARD that, when played, bombs the whole screen.
The FIRST uploaded image is the visual style of the whole game (bold clean outlines, flat cel colours, yellow accent, halftone dots, sticker / poster feel). The SECOND uploaded image shows the OLD card art: it is being replaced because mythical beasts do not fit the street world; do NOT copy its look. The THIRD image shows the battle screen: the new card art must look like a MURAL painted on that kind of graffiti wall.
Rendering A, "spray-paint mural": the chick is painted with spray cans directly on a light grey concrete wall: soft overspray halos around the shapes, a few paint drips running down, chunky black outline done with a fat marker, flat bright fills (warm yellow, tomato red, hot pink, cyan accents), small hand-painted stars and sparkles around it. The concrete wall texture is visible around and slightly through the paint.
Composition: the character is big and centred, fills about 70% of the height, whole body visible, nothing important within 120 px of the top and bottom edges (the card frame and name plate will cover them). No text, no letters, no logo, no card frame, no UI.
```

### 第 2 张：card_B.png（另开新对话，同样上传三张）
同第 1 张，只把 `Rendering A ...` 那一段换成：
```
Rendering B, "sticker-bomb wall": the chick is a clean kawaii character with thick black outline and flat cel shading, like a big vinyl sticker / paste-up poster slapped on a red-brick wall; around it are overlapping smaller paste-up stickers, tape strips and halftone dot patches in the game's yellow / pink / cyan palette (no readable text on them). Slight paper wrinkles and a torn corner on the main paste-up.
```

### 第 3 张：card_C.png（另开新对话，同样上传三张）
同第 1 张，只把 `Rendering A ...` 那一段换成：
```
Rendering C, "neon throw-up": the chick is drawn in a bubbly throw-up graffiti style: very round puffy shapes, a thick white outer outline, then a black outline, glowing neon colours (electric pink, lime, cyan) with simple 2-tone highlights, on a dark night wall (dark navy painted bricks); a few spray-can dots, arrows and crown doodles around it like a tagger's signature (no letters).
```

---

## 二、武器图标样板（3 张，同样 4 件武器三种画法）

### 第 4 张：wep_A.png（上传 style_std、weapons_now）
```
Create a game ITEM ICON sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background.
Game: a street-graffiti mobile game; the FIRST uploaded image is the overall style. The SECOND image shows the current weapon icons sitting inside square rarity frames (the frame is drawn by the game, NOT part of the icon). We are redrawing all weapon icons in one consistent style.
Draw 4 separate icons in one row, each about 330x330 px, generous magenta gaps, nothing touching the canvas edges, each object fully inside its area, all seen from the same 3/4 front angle, tilted about 20 degrees:
1. "Guren's Blast Can" (SSR exclusive, red): an oversized red spray can turned into a bomb, flame decal, a fuse on the nozzle, chrome highlights, small crown sticker. The most impressive of the four.
2. "Red Face Mask" (common N, red): a simple red cloth face mask with a small graffiti tag doodle. Plain and humble.
3. "Flame Electric Guitar" (SR, red): a red electric guitar with flame paint job.
4. "Neon Crown" (ARTIFACT, colourless legendary): a crown made of bent neon tubes, glowing white-gold, floating sparks.
Style A: bold clean black outline, flat cel shading with one shadow tone and one hard highlight, small halftone dots in the shadows, a thin white sticker rim around each object.
No frames, no backgrounds, no text, no letters, no drop shadow on the background, no glow on the magenta (only the crown's own neon tubes may glow, kept inside the object).
```

### 第 5 张：wep_B.png（另开新对话，同样上传两张）
同第 4 张，只把 `Style A: ...` 那一段换成：
```
Style B: painted like spray-paint art: soft overspray edges inside the object, a few small paint drips, a chunky marker outline, bright saturated colours, a little speckle texture; no white rim.
```

### 第 6 张：wep_C.png（另开新对话，同样上传两张）
同第 4 张，只把 `Style A: ...` 那一段换成：
```
Style C: chunky toy-like 3D-ish cel style: rounded exaggerated proportions (big and cute, like collectible vinyl toys), thick black outline, 3 flat tone steps, glossy hard highlights, very clean; no white rim.
```

---

## 三、强化演出的喷涂台 + 喷罐样板（3 张）

用法：强化时武器飞到画面中央的「喷涂台」上，背景压暗；旁边一个「喷罐」摇三下（程序把喷罐图片左右摇），然后喷出漆、出结果。

### 第 7 张：enh_A.png（上传 style_std、enh_now）
```
Create a game UI sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background. Street-graffiti mobile game, the FIRST uploaded image is the overall style; the SECOND image is the current weapon-upgrade result window (there is no upgrade animation yet). We need parts for a new upgrade animation: the weapon icon floats above a SPRAY STATION in the centre of the screen, and a big SPRAY CAN shakes three times next to it and sprays the weapon.
Parts, each separate, generous magenta gaps, nothing touching the canvas edges, all straight, front view:
1. The SPRAY STATION, about 760 px wide and 420 px tall: a small street paint workbench / turntable: a round low pedestal top (seen slightly from above, an ellipse, EMPTY in the middle so an icon can float above it), paint-stained, with masking tape, a few small paint cans and brushes around its base, caution stripes on its front edge.
2. The SPRAY CAN, upright, about 260 px wide and 560 px tall: a big chunky spray can with a nozzle cap, label with a simple star / crown graphic (no letters), a few paint drips down its side.
3. The same SPRAY CAN, separate NOZZLE CAP only (the white/coloured cap piece), about 150 px wide.
4. A SPRAY MIST burst, about 520 px wide: the cone of paint mist coming out of a nozzle, pointing to the right, made of dense paint dots that thin out (dots, not a soft gradient), pure WHITE colour (the game will tint it).
Style A: clean comic sticker style: bold black outline, flat cel colours (yellow #FFD23F, ink black, cream, hot pink accents), halftone dots in shadows.
No text, no letters, no weapon, no character, no drop shadow, no glow, no soft gradients.
```

### 第 8 张：enh_B.png（另开新对话，同样上传两张）
同第 7 张，只把 `Style A: ...` 换成：
```
Style B: gritty street-workshop style: the station is a battered oil drum / wooden pallet table with layers of old spray paint, scratched metal can with worn label, rough texture, still with a clear black outline and cel shading, muted base colours with bright paint splashes on top.
```

### 第 9 张：enh_C.png（另开新对话，同样上传两张）
同第 7 张，只把 `Style A: ...` 换成：
```
Style C: neon night-club style: the station is a glowing DJ-turntable-like pedestal with neon tube rim (pink and cyan), the can is chrome with neon stripes and a glossy label, dark navy base colours, strong colourful rim light (kept inside the objects; magenta background stays flat).
```

---

## 四、策略卡演出零件（3 张，直接进游戏，不用挑）

### 第 10 张：card_fx_1.png（上传 style_std、battle_now）
```
Create a game EFFECT sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background. Street-graffiti mobile game (FIRST image = style; SECOND image = battle screen). These parts are used when the player plays a TACTICS CARD: a graffiti on the back wall comes alive and attacks.
All parts are separate, generous magenta gaps, nothing touching the canvas edges, front view, NO text, no drop shadow, no glow on the background, no soft gradients (use halftone dots / paint specks to fade).
Row 1 (4 items): (a) a round cartoon PAINT BOMB, about 220 px, black ball with pink paint drips and a lit fuse; (b) a big PAINT EXPLOSION splash, about 420 px, a star-shaped burst of thick paint with flying droplets, pure WHITE (game tints it); (c) a cluster of 5 single PAINT DROPS of different sizes (teardrop shapes, glossy), pure WHITE; (d) a PAINT DRIP CURTAIN strip, about 420 px wide 160 px tall, paint running down, pure WHITE.
Row 2 (3 items): (e) a thick SPRAY-PAINT SCRIBBLE stroke, a messy zig-zag scribble like crossing something out, about 300x180 px, pure WHITE; (f) a big hand-painted "X" mark made of two spray strokes with drips, about 220 px, pure WHITE; (g) a SPRAY-PAINTED WALL segment used as a shield: a low wide wall of stacked painted bricks, about 620 px wide 220 px tall, covered with colourful graffiti patterns (cyan, yellow, pink), thick black outline.
Row 3 (3 items): (h) a PAINT ROLLER (the tool), about 300 px tall, yellow handle, roller wet with paint; (i) a long ROLLER STRIPE, the flat band of paint the roller leaves, about 900 px wide 140 px tall, with a ragged roller-texture edge, pure WHITE; (j) a swirl of glowing PAINT ORBS / sparkles rising upward, about 300 px tall, pure WHITE.
```

### 第 11 张：card_fx_2.png（上传 style_std、card_now）
```
Create a game UI sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background. Street-graffiti mobile game (FIRST image = style). The SECOND image shows the current tactics cards (the art inside is being redrawn; the frame shape stays: a portrait card with a white cut-corner rim).
Parts, separate, generous gaps, nothing touching the edges, front view, straight:
1. The CARD BACK, portrait, about 420 px wide and 600 px tall, same outer shape as the cards in the second image (white rim, cut corners): inside, a symmetrical graffiti pattern on deep ink black: a big yellow spray-can-and-star emblem in the centre, halftone dots, paint splatters, no letters.
2. An EMPTY CARD FRAME, portrait, same size and shape: only the white cut-corner rim with a thin black outline and a thin yellow inner line, the inside completely magenta (it is a frame that goes over the art).
3. A small BATTLE CARD SLOT frame, portrait, about 170 px wide and 230 px tall: a mini version of the same frame with a thicker black outline, a small yellow corner tag in the top-right corner (empty, no text), the inside completely magenta.
4. A GOLD "EX" BADGE: the two letters E and X in bold italic graffiti block letters, gold metal fill with hard highlights, black outline, white sticker rim, about 260 px wide. (These two letters are the ONLY text on the whole sheet.)
5. A wide CARD-REVEAL BURST behind a card: a ring of thick paint splashes and sparkles around an empty centre, about 640 px, pure WHITE (the game tints it).
No other text or letters anywhere, no drop shadow, no glow on the background, no soft gradients.
```

### 第 12 张：wall_tag.png（上传 style_std、battle_now）
```
Create a game EFFECT sprite sheet, 1536x1024, landscape, flat pure magenta (#FF00FF) background. Street-graffiti mobile game. Used when a graffiti is sprayed onto the wall behind the battlefield.
Parts, separate, generous gaps, nothing touching the edges, front view:
1. Six SPRAY-PAINT BLOBS of different shapes (round soft-edged spray spots made of dense dots, a few with a drip), each about 200-260 px, pure WHITE.
2. Four SPRAY STROKES (short thick sweeps of spray paint, slightly curved, dotted overspray edges), each about 380 px long, pure WHITE.
3. One SPRAY CAN held at an angle spraying (no hand), about 220 px tall, colourful, black outline.
4. One OUTLINE RING made of a dashed hand-sprayed line forming an irregular oval, about 600 px wide, pure WHITE (marks where the graffiti will appear).
No text, no letters, no drop shadow, no glow on the background, no soft gradients (dots / specks only).
```

---

## 自查（不合格就在同一对话里让它重出，每张最多 3 次；3 次还不行就交最好的一张并写明哪里不对）
- 背景纯品红（卡面样板 card_A/B/C 除外，那三张是整张画），零件之间、和画面边缘都有空隙、不相连，没有投影。
- 除了第 11 张的「EX」两个字母以外，任何地方都没有字。
- card_A/B/C：同一只「颜料炸弹小鸡」，三种画法差别明显；角色在正中、上下边缘 120 px 内没有重要内容。
- wep_A/B/C：同样 4 件武器、同一角度，三种画法差别明显；专属武器最华丽、N 最朴素。
- enh_A/B/C：喷涂台中间是空的（武器浮在上面），喷罐竖直。

## 交回
- 原图存到 `C:\Users\tlsql\Downloads\sanhua_art1204\`，文件名按上面的，GPT 原尺寸，不要压缩、不要裁。
- **先出第 10、11、12 张**（演出零件，云端等着用），再出第 1～9 张样板。
- 每出完 3 张就把已出的图作为 files 发成**一个私有 Artifact**（同一个 Artifact 更新也行），回报 Artifact 链接、每张图的 ChatGPT 对话链接、哪几张重出过、草稿有没有被动过。
