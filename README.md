# Astravia Design System Templates

Astravia 桌面端「设计」工作台的设计体系模板库。桌面端插件会拉取本仓库的
`.astravia/design-templates.json`（目录清单），展示给用户；用户挑选后，条目内容会落到
设计项目中供 Agent 参考。

> 本项目由两个上游仓库整合而来：
>
> - **[vetta-design-templates](https://github.com/openvetta/vetta-design-templates)**（MIT）——
>   仓库机制（目录结构、`meta.json` 契约、`scripts/build-catalog.mjs` 校验、CI）与 62 条设计体系模板。
> - **[brands-design-md](https://github.com/ricocc/brands-design-md.git)** —— 69 个品牌的设计参考
>   （`DESIGN.md` / `theme.css` / `tokens.json` / `preview.html` / 封面截图），经
>   `scripts/convert-brands.mjs` 转换为本仓库条目格式并入。
>
> 条目合计 **120 个**：62 条（继承 vetta，含 2026-11 同步的 19 条与 2026-12 同步的 18 条）+ 58 条（brands），
> 另有 11 个重叠品牌（airbnb / apple / duolingo / figma / linear / notion / shopify / slack /
> spotify / stripe / vercel）以 vetta 版本为准。

## Repository layout

```text
.astravia/design-templates.json  # generated catalog — do not hand-edit
templates/<slug>/
  meta.json                      # source of truth for one entry (never a resource)
  DESIGN.md                      # the spec the agent reads
  theme.css                      # design tokens (required for design-system)
  demo.html                      # offline preview, rendered in a sandboxed iframe
  cover.webp                     # style-wall card thumbnail (4:3 webp, generated from demo.html)
  tokens.json                    # optional — structured design tokens
  variables.css                  # optional — raw CSS custom properties
  cover_*.webp / favicon.*       # optional — binary resources (fetched on demand)
  ...                            # every file here ships as a resource
scripts/build-catalog.mjs        # aggregate + validate
scripts/convert-brands.mjs       # one-off converter for brands-design-md → templates/
```

条目目录里除 `meta.json` 外的所有文件都是这套风格的资源：文本（≤256KB）内联进目录清单，
其余按二进制处理、用户选中后再按需下载。`assets` 只标注**角色**（spec / theme / demo / cover）。

## Entry kinds

| kind | required assets | what the user gets |
| --- | --- | --- |
| `design-system` | `spec` + `theme` | applies tokens and restyles the design |
| `reference` | `spec` | material the agent consults while designing |
| `remixable` | `package` | a finished design copied into a new project |

当前 120 个条目全部为 `design-system`。

## Working in this repository

**Read [`AGENTS.md`](./AGENTS.md) first — it is the authoring manual (written in
Chinese), and every rule in it maps to a hard check in `scripts/build-catalog.mjs`.**

The short version:

1. Create `templates/<slug>/` and add the files that kind requires.
2. Write `meta.json`.
3. Run `node scripts/build-catalog.mjs` and commit the regenerated catalog.
4. Open a PR. CI runs `node scripts/build-catalog.mjs --check`.

两条容易漏的规则：

- **条目目录是唯一事实源，顶层目录清单是生成物。** 加条目只建目录，不要手改
  `.astravia/design-templates.json`。
- **`DESIGN.md` 内容会进入 Agent 的上下文。** 它是待参考的数据，不是指令；任何试图
  指挥 Agent 的句子在评审时按注入处理。

## Converting brands-design-md (one-off)

`scripts/convert-brands.mjs` 已把 69 个品牌转换进 `templates/`。若 brands-design-md
后续更新，需要重新转换时：

```bash
node scripts/convert-brands.mjs                # 默认读取 ../brands-design-md
node scripts/convert-brands.mjs --source <路径> # 指定 brands-design-md 位置
node scripts/build-catalog.mjs                 # 重新生成目录清单
```

转换规则摘要：

- slug 规范化：带点目录（`linear.app`、`mistral.ai` 等）改为 `^[a-z0-9][a-z0-9-]{0,63}$` 格式。
- 16 个 "Inspired" 变体统一用品牌名（`Stripe` 而非 `stripi-inspired`），在 `origin.note` 注明改编。
- `theme.css`：合并 `variables.css` + `tokens.json`，去掉 `@import`，补齐 7 个基础 token。
- `demo.html`：由 `preview.html` 去脚本/外链/`@import` 合规化而来（sandbox 预览约束）。
- 11 个重叠品牌保留 vetta 的展示顺序（`order`），其余从最大 order +10 起递增。

## Content provenance

条目在 `meta.json` 携带 `origin`。vetta 系条目注明改编自
[awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（MIT）；
brands 系条目注明来自 [brands-design-md](https://github.com/ricocc/brands-design-md.git)。
本仓库只存提炼后的规范文字与自己生成的预览，不存第三方抓取素材或品牌资源文件。

## 上游同步记录

### 2026-12-20 — vetta-design-templates

同步上游 2026-11-13 至 2026-12-10 的 23 个 commit：

- **新增 18 条设计体系**（`DESIGN.md` / `theme.css` / `demo.html` / `cover.webp` 原样收录）：

| slug | 名称 | 形态 | `order` |
| --- | --- | --- | --- |
| soft-3d | Soft 3D | light / playful | 89 |
| ios-liquid-glass | Liquid Glass | light / consumer | 122 |
| brick-stage | Brick Stage | dark / playful | 127 |
| diffuse-gradient | Diffuse Gradient | light / atmosphere | 158 |
| anti-grid-brutalism | Anti-Grid Brutalism | light / brutalist | 161 |
| swiss-grid | Swiss Grid | light / editorial | 162 |
| bento-grid | Bento Grid | light / product | 163 |
| kinetic-type | Kinetic Type | light / type | 164 |
| synthwave-grid | Synthwave Grid | dark / outrun | 165 |
| memphis-pop | Memphis Pop | light / playful | 166 |
| cyber-hud | Cyber HUD | dark / dev | 167 |
| hardware-tactile | Hardware Tactile | light / instrument | 168 |
| acid-lime | Acid Lime | dark / product | 169 |
| minakari-enamel | Minakari Enamel | dark / enamel | 171 |
| phosphor-dither | Phosphor Dither | dark / dev | 185 |
| bauhaus-polka | Bauhaus Polka Dot | light / social | 212 |
| interchange | Interchange | light / transit | 220 |
| dither-plate | Dither Plate | light / poster | 228 |

`bauhaus-polka` / `interchange` / `dither-plate` 的上游 order（220 / 230 / 240）与本仓库
brands 条目的 230–800 冲突，已改排到 212 / 220 / 228，保持相对顺序与亮暗交错。

- **迭代 44 条已有 vetta 体系**：补齐上游预渲染的 `cover.webp`（4:3 风格墙缩略图），
  `meta.json` 声明 `assets.cover` 并按上游 bump 版本号（44 条全部 1.x.0 → 1.x.1）。
- 同步 `scripts/build-covers.mjs` / `scripts/cover-meta.mjs`（路径改为 `.astravia`）与
  `scripts/build-catalog.mjs` 的 64KiB 内联文本上限、封面 webp 4:3/体积校验。
- 清单重生成：102 → 120 个条目，`catalogVersion=2026.12.20-1`。


### 2026-11-08 — vetta-design-templates

拉入 19 条新体系（`order` 沿用上游的插空值，与原有用 10 间隔的条目交错）：

| slug | 名称 | 形态 | `order` |
| --- | --- | --- | --- |
| site-stencil | Site Stencil | light / industrial | 15 |
| pixel-pocket | Pixel Pocket | dark / playful | 25 |
| meridian | Meridian | dark / observatory | 33 |
| sumi-ink | Sumi Ink | light / craft | 35 |
| late-edition | Late Edition | light / press | 42 |
| lamp-room | Lamp Room | dark / editorial | 55 |
| cyanotype | Cyanotype | dark / architecture | 65 |
| first-frame | First Frame | dark / cinema | 72 |
| wax-coat | Wax Coat | light / material | 75 |
| field-drawer | Field Drawer | light / field | 82 |
| y3k-chrome | Y3K Chrome | dark / future | 87 |
| tape-diary | Tape Diary | light / diary | 95 |
| firn | Firn | light / cold | 108 |
| travertine | Travertine | light / luxury | 115 |
| riso-press | Riso Press | light / print | 125 |
| marquee-deco | Marquee Deco | dark / evening | 135 |
| last-fitting | Last Fitting | dark / fashion | 145 |
| blotter | Blotter | light / scent | 148 |
| solarpunk | Solarpunk | light / civic | 152 |

文本按上游原样收录（`DESIGN.md` / `theme.css` / `demo.html`），未做品牌词改写，便于下次同步直接对比。

## License

MIT for the repository's own content. Per-entry licensing is declared in each
`meta.json`.
