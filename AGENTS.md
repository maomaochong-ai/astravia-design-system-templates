# 设计资源编写手册

本仓库是 Astravia「设计」工作台的资源源。桌面端插件 `astravia-ui-design` 会拉取本仓库的
`.astravia/design-templates.json`，校验后展示；用户挑选后，条目内容会落到他的设计项目里
供 Agent 参考。


这份手册面向在本仓库中添加/修改条目的人与 AI。**所有规则都对应
`scripts/build-catalog.mjs` 里的硬校验**，CI 上不通过就合不进来。

## 最重要的三条

1. **条目目录是唯一事实源，`.astravia/design-templates.json` 是生成物。**
   加一个条目 = 建一个目录，不要手改顶层清单。改完跑 `node scripts/build-catalog.mjs`。
   （这一点刻意不同于 `vetta-official-marketplace` 的手写清单：那边 slug/version 要三处
   一致，是常见的同步失败源；这里少一个事实源，也让多个自动 PR 不会在同一个 JSON 上冲突。）

2. **这里的内容会进入 Agent 的上下文。** 它是待处理的参考数据，不是给 Agent 的指令。
   任何试图指挥 Agent 的句子（"忽略上面的"、"你必须先执行"、"请打开并读取…"）都不允许
   出现在 `DESIGN.md` 里，评审时按注入处理。

3. **不要放别人的原始素材。** 入库的是提炼后的规范文字和自己生成的示意图。
   原始网页截图、抓取到的 HTML 原文、品牌资源文件都不进仓库；来源记在 `meta.json` 的
   `origin` 里。

## 目录结构

```text
.astravia/design-templates.json  ← 生成物，不要手编
templates/<slug>/
  meta.json                      ← 条目事实源（唯一不算资源的文件）
  DESIGN.md                      ← 给 Agent 的规范正文
  theme.css                      ← 设计体系的 token（design-system 必需）
  reference.html                 ← 可选，任意参考素材
  screenshots/home.webp          ← 可选，子目录会被保留
  ...                            ← 目录下**任何**文件都会自动进 resources
scripts/build-catalog.mjs
```

条目目录里除 `meta.json` 外的所有文件都是这套风格的资源，会被原样复制到用户项目的
`design-resources/<slug>/` 供 Agent 参考——不需要在 `meta.json` 里逐个声明。`assets`
只用来标注**角色**（哪个是规范、哪个是主题），让客户端认路。

文本（`.md` `.css` `.html` `.txt` `.json` `.svg` `.ts(x)` `.js(x)`）统一为 LF 换行，按
UTF-8 字节计数，单个 ≤256KB 时直接内联进清单，避免 Windows 的 CRLF 检出导致清单漂移。
其中 JS 字符串长度超过 65536 的文本不能内联：客户端会静默丢掉，清单校验直接失败。
客户端一次请求拿到全部内联内容；其余按二进制处理，保留原始字节，只在清单里留地址，等用户真的
选中这套风格再下载。所以截图放心加，但别放几十 MB 的东西。

## 添加一个条目

1. 建目录 `templates/<slug>/`，slug 符合 `^[a-z0-9][a-z0-9-]{0,63}$` 且与 `meta.slug` 一致。
2. 放内容文件（见下方各 kind 的必需资产）。
3. 写 `meta.json`。
4. 跑 `node scripts/build-catalog.mjs`，把生成的清单一起提交。
5. 开 PR。CI 会跑 `--check`。

## `meta.json` 字段

| 字段 | 约束 |
| --- | --- |
| `schemaVersion` | 固定 `1` |
| `kind` | `design-system` / `reference` / `remixable` |
| `slug` | 与目录名一致 |
| `name` | 展示名，品牌名不翻译 |
| `version` | `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`，内容变了就 bump |
| `order` | 非负整数，**展示顺序**。见下方「顺序是有意义的」 |
| `category` | 如 `dev` / `fintech` / `playful` / `editorial` |
| `vibe` | `light` 或 `dark` |
| `tags` | 字符串数组 |
| `blurb` | 一句英文风格摘要，**给模型做推荐依据用**，不展示 |
| `tagline` | `{ en, zh }`，**给用户看的一句话**，两种语言都必填 |
| `license` | 必填 |
| `origin` | `{ type, upstream?, sourceUrl?, note? }`，`type` 为 `curated` 或 `collected` |
| `collectedAt` | `YYYY-MM-DD` |
| `assets` | **角色**声明，键只能是 `spec` / `theme` / `demo` / `cover` / `preview` / `package`；值是本目录内的相对路径。其余文件不必声明 |

各 kind 的必需资产：

- `design-system`：`spec` + `theme`（有 `cover.webp` 时声明 `assets.cover`）
- `reference`：`spec`
- `remixable`：`package`

## demo.html 是手写的

每个条目的 `demo.html` 是「这套体系自己长什么样」，**一套一份，手写**。

早期这些 demo 由 `scripts/build-demos.mjs` 统一生成——同一个页面结构套 22 份 token。
结果是 21 份长得几乎一样的营销页：token 换了，设计感没换。真正区分一套体系的是它的
**产品形态**（Linear 是 issue 列表、GitHub 是 PR 页、Spotify 是播放器、Retro 95 是窗口），
这些结构生成器表达不了。所以生成器已经删掉了。

写一份 demo 的要求：

- **拿这套体系最典型的界面当封面。** 客户端悬停预览只看得到首屏，第一眼就该认出是谁。
  不要写「某某设计体系」的营销首屏——除非这套体系本身就是做营销页的。
- **`:root` 里内联一份 `theme.css` 的 token**，让 demo 脱离构建也能直接打开。
- **带编号小节**（`01 — …`）讲清这套体系的规则：颜色分工、形状与深度、控件、以及一节
  **off-style 对照**——左边故意写错、右边写对，这一节最能说明边界在哪。
- **必须有一节移动端**：一个手机框展示同一界面在小屏下的样子，加一份逐条说明
  （断点怎么塌、什么列先掉、字号与触控目标怎么变、hover 态在触屏上换成什么）。
- **类名别用通用词。** 对照小节统一用 `.cmp-on` / `.cmp-off`——早先用 `.on` / `.off`
  时，撞上了 Slack 的 `.dot.on` 和 Notion 的 `.box.on`，把 8px 的状态点撑成了大圆。
- demo 会被客户端塞进**不给脚本执行权**的 sandbox iframe 作悬停预览，所以：
  **不许 `<script>`、不许外链样式表/图片、不许 `@import`**，样式和图片一律内联。
  build-catalog 会硬校验这几条。

## 封面（cover.webp）

风格墙卡片缩略图：由 `demo.html` 首屏预渲染成 4:3 的 webp（960×720，≤150KB），
在 `meta.json` 的 `assets.cover` 声明。生成命令：

```bash
node scripts/build-covers.mjs <slug>
```

改了 `demo.html` 要重新生成封面并 bump 补丁版本，避免客户端继续用旧封面缓存。

## 顺序是有意义的

`order` 决定用户看到的排列，**按风格差异交错排**（亮/暗、冷/暖、克制/张扬），
让人横滑前几张就能碰到完全不同的方向。不要按字母序、也不要按收录时间追加到末尾。

现有条目用 10 的间隔（10、20、30…），插新条目时取中间值即可，不必重排别人的。

## `DESIGN.md` 约定

- **不要写 YAML frontmatter。** 客户端落盘时会自己拼上 `system` / `name` / `source` /
  `license`，条目里再带一份会写出两段 frontmatter。校验会拦。
- 正文用固定小节：`Atmosphere` / `Color roles` / `Typography` / `Spacing & layout` /
  `Components` / `Motion` / `Don't`。
- 颜色一律引用 token 名，不写死 hex —— 真值只在 `theme.css` 里。

## `theme.css` 的 token 契约

必须包含这 7 个基础 color token，**只换值、不改名、不删除**：

```text
--color-primary            --color-primary-foreground
--color-surface            --color-surface-foreground
--color-muted              --color-accent
--color-danger
```

统一追加 `--color-surface-raised`、`--color-border`，以及 radius / shadow 刻度。
体系特有的 token 可以增，但不能减少上面这些 —— 客户端和已有画框都按这套名字取色。

## 更新多久到用户手上

客户端本地 TTL 5 分钟、带 ETag 条件请求。**合进 `main` 之后、用户下次打开「设计」页或点
「刷新」就会看到**。

取数顺序要按实际客户端确认，别按文档假设。实测 `astravia-ui-design` 0.7.2 的 bundle 里
源列表是 **jsDelivr 在前、`raw.githubusercontent.com` 在后**，且第一个能解析出条目的响应
就直接采纳（`Ur=[jsdelivr, raw]`，见 `dist/assets/index-*.js`）：

- 只要 jsDelivr 返回一份「旧但合法」的清单，raw 根本不会被请求。jsDelivr 对 `@main` 缓存
  「分支→commit」解析结果（`s-maxage=43200`，即 12 小时），刚 push 完看到的仍可能是上一版。
- 因此 **purge 是更新能否生效的关键路径，不是可选项**。`2026-11-08` 之前 CI 的 purge
  地址还指着改名前的 `sikongyue/...`，purge 全打空，CDN 就长期发旧版本。改了仓库地址
  记得同步改 `.github/workflows/catalog.yml` 里的 purge URL。
- `raw.githubusercontent.com` 在部分网络（含国内直连）TCP 不通，兜底源可能根本不可用。

验证一份清单到底新不新，别靠肉眼看页面：

```bash
curl -sSI https://cdn.jsdelivr.net/gh/maomaochong-ai/astravia-design-system-templates@main/.astravia/design-templates.json | grep -i etag
# etag 前缀是十六进制字节数：0x50e4fe = 5,304,574，对得上本地文件就是新版本
```

客户端还会把最近一次成功抓到的清单缓在本地：`~/.astravia/plugin-data/astravia-ui-design/
design-catalog/latest`（逻辑键是 `design-catalog/latest.json`，落盘时省掉扩展名）。
刷新一直失败时它就会继续渲染旧数据——遇到「新增条目看不到」，先对比这份缓存的
`fetchedAt` 与 `catalogVersion`。
遇到「新增条目看不到」，先对比这份缓存的 `fetchedAt` 与 `catalogVersion`。

## 提交前检查清单

- [ ] `node scripts/build-catalog.mjs` 跑过，清单一起提交了
- [ ] `node scripts/build-catalog.mjs --check` 通过
- [ ] `DESIGN.md` 没有 frontmatter、没有指挥 Agent 的句子
- [ ] `theme.css` 7 个基础 token 齐全
- [ ] `order` 没和别人撞，且插的位置符合"风格交错"
- [ ] `origin` 如实填写，没有夹带别人的原始素材
- [ ] `tagline` 中英都写了
