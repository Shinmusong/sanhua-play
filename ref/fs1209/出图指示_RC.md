# 散花一投 · 12/9 出图指示：友情技特效 3 个方向的示意图（给制作人挑方向的样板，不进游戏）

## 目的
制作人觉得友情技在战斗里「压根感觉不到」：现在一个队友被撞到放友情技时，只有一个小名字贴纸和几根细白线（0.3 秒），被伤害数字盖住。
他定了：**不加文字提示，靠特效本身**，按怪物弹珠友情技的分量重做（横穿全屏、大、重）。
要出 3 个画风方向（A 喷漆 / B 漫画冲击 / C 霓虹光效），每个方向 2 张：打伤害的 4 种 + 辅助的 4 种。一共 6 张图。

## 先注意（很重要，出过两次事故）
- 只用 Chrome 里的 Claude in Chrome 扩展，**新开一个标签页**操作 chatgpt.com，不动制作人已经打开的标签页。
- 每次打开新聊天后，**先读输入框**：如果里面已经有字（制作人没发出去的草稿），先把原文完整存成 `C:\Users\tlsql\Downloads\sanhua_fs1209\draft_backup.txt`，再清空输入框；全部出完图后，把原文原样填回输入框（不要发送）。回报里写明草稿有没有被动过。
- 下载文件夹里只碰 `sanhua_fs1209\` 这个文件夹（没有就新建）。不要打开、移动、删除别的文件。
- 不要对外发布任何东西；Artifact 保持私有。
- 每张图一个**新对话**，提示词英文原样发（``` 里的内容，把 {STYLE} 换成对应方向的那一段）。图出来后下载原图（PNG），按文件名存进 `sanhua_fs1209\`。
- 如果图明显不对（四格变成一格、出现大段文字、特效很小），在同一个对话里补一句 `Please regenerate: <哪里不对>` 再出一次，两次都留着（文件名后加 _v2）。

## 参考图（先下载到 `C:\Users\tlsql\Downloads\sanhua_fs1209\ref\`）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-2qlnjb/ref/fs1209/sanhua_ref_style_std.png （游戏标准画风）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-2qlnjb/ref/fs1209/sanhua_ref_battle_field.jpg （现在的战斗画面：队友打出去以后停在场上）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-2qlnjb/ref/fs1209/sanhua_ref_friend_now.jpg （现在的友情技：中间那个小 HOMING 贴纸和细白线，要改掉的）
- https://raw.githubusercontent.com/Shinmusong/sanhua-play/claude/project-thread-2qlnjb/ref/fs1209/sanhua_ref_ult_chosen.jpg （只给 A 方向用：制作人选过的奥义漆弹画风）

每张都上传前三张（style_std、battle_field、friend_now）；A 方向的两张再加上 ult_chosen。

---

## 三个方向的 {STYLE} 段落

A（文件名带 A）：
```
EFFECT STYLE = SPRAY PAINT: every effect is made of SPRAY PAINT and thick glossy wet paint, like the FOURTH uploaded image (a super move that bursts into paint): solid sprayed paint bands with overspray mist and drips, paint-bomb splashes with flying blobs, paint splats left on the floor and on enemies. Bold clean outlines, flat cel colours, halftone shading. No soft glow, no neon light.
```
B（文件名带 B）：
```
EFFECT STYLE = MANGA IMPACT: every effect is drawn like a bold Japanese comic: thick black outlines around every effect shape, flat cel colours, white-hot cores, halftone dots, heavy speed lines, jagged spiky impact shapes, very high contrast, a short black-and-white impact-frame feel at the moment of hit. No soft glow, no paint drips.
```
C（文件名带 C）：
```
EFFECT STYLE = NEON LIGHT ENERGY: every effect is bright glowing energy: blinding white-hot cores with saturated coloured glow edges, light streaks, lens-flare flashes and sparkles; the battlefield dims a little while the effect plays so the light really pops. Shapes are clean and readable, outlines of the characters stay in the game's cel style.
```

---

## 第 1 组：打伤害（fs_A_attack.png / fs_B_attack.png / fs_C_attack.png）
```
Create ONE storyboard image, 1536x1024, landscape: FOUR tall portrait phone-screen panels side by side, thin dark gaps between them, each panel numbered 1-4 in a tiny corner circle (no other text). It shows FRIENDSHIP COMBO effects in a street-graffiti mobile pinball + puzzle battle game.
The FIRST uploaded image is the visual style of the whole game (bold clean outlines, flat cel colours, halftone dots, sticker / poster feel). The SECOND image is the battle screen: the upper part is the battlefield (graffiti wall, tiled floor) with chibi enemies near the top and OUR chibi painter characters standing scattered on the field after they were shot like pinballs; the lower part is the team portrait row, the defence bar and a puzzle orb board. The THIRD image shows the CURRENT friendship combo: when a flying pinball bumps into a teammate who is standing on the field, that teammate fires a skill, but right now it is only a tiny name sticker and a few thin white lines lasting 0.3 seconds, buried under damage numbers. Players do not even notice it. We are redesigning it so the friendship combo is BIG, HEAVY and unmistakable, like friendship combos in famous pinball RPGs: effects cross the whole battlefield and are a main source of damage.
{STYLE}
Draw each panel as the same battle screen (same camera, same layout; effects happen in the upper battlefield; the orb board below stays visible but slightly darker). The teammate who fires is always clearly visible and lit up in its own colour.
Panel 1 "BUMP": a red pinball (one of our characters inside a red bubble) bounces off a GREEN teammate standing on the field; at the contact point a sharp impact burst; the green teammate flashes bright with a thick green outline and a ring burst around its feet, a tiny freeze moment, the pinball flying away.
Panel 2 "LASER" (the green teammate fires): two HUGE straight beams in green fire out of the teammate: one horizontal across the FULL width of the battlefield, one vertical up to the top edge; each beam about as thick as half a character; every enemy on the lines is hit and recoils.
Panel 3 "EXPLOSION" (a RED teammate fires): a huge red-orange explosion centred on the teammate, radius about 40% of the battlefield width, enemies inside blown backwards, a shockwave ring and debris flying out.
Panel 4 "HOMING" (a BLUE teammate fires): six thick blue homing projectiles curve out of the teammate in different arcs to different enemies, each with a long trail, bursting on impact.
No logos, no UI text, no words, no damage numbers, no speech bubbles.
```

## 第 2 组：辅助（fs_A_support.png / fs_B_support.png / fs_C_support.png）
同第 1 组从 `Create ONE storyboard` 到 `{STYLE}` 再加 `Draw each panel ...` 那两句（照抄），四格换成：
```
These four panels show SUPPORT friendship combos: they do not hit enemies, they help our own team, and the effect must clearly travel from the teammate who was bumped to the thing it helps.
Panel 1 "HEAL" (a teammate glows PINK): a big pink burst around the teammate, then a thick stream of pink energy / hearts flows down from the teammate into the defence bar at the bottom of the battlefield, which flashes pink and visibly refills.
Panel 2 "CHEER" (GOLD): the teammate throws both arms up in a big gold burst, gold rays shoot out and five gold streams fly into ALL FIVE team portraits in the bottom row, every portrait glowing gold (their super moves charge up).
Panel 3 "SHIELD" (LIGHT BLUE): a huge light-blue barrier wall spreads from the teammate across the FULL width of the battlefield just above the team portrait row, solid and readable, protecting our side.
Panel 4 "TAUNT" (ORANGE): the teammate gets a huge orange aggro aura with jagged spikes; every enemy turns its angry eyes toward the teammate, each enemy marked with an orange down-arrow mark showing their attack is weakened.
No logos, no UI text, no words, no damage numbers, no speech bubbles.
```

---

## 顺序和交回
顺序：fs_A_attack → fs_B_attack → fs_C_attack → fs_A_support → fs_B_support → fs_C_support。
6 张图（和重出的 _v2）都存进 `C:\Users\tlsql\Downloads\sanhua_fs1209\` 以后，把它们作为 files 发成一个**私有 Artifact**（标题「散花 友情技特效样板 1209」），回报 Artifact 链接、每张图的文件名、草稿有没有被动过。
