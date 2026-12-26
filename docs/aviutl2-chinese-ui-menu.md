---
title: AviUtl2 全中文界面与滤镜菜单整理
description: 分享我把 AviUtl2 界面与滤镜菜单全部中文化的做法：以社区译稿为底持续增补 zh.aul2，维护 130 个 zh.*.aul2 差分文件，用本地 LM Studio 查漏并过 QA 闸门；再用脚本把 867 个滤镜 label 重排成 扩展\作者\分类 树并自动生成中文菜单。
outline: deep
---

# AviUtl2 全中文界面与滤镜菜单整理

前段时间 AviUtl2 本体更新到了 2.1.24。趁着最近这次更新，我把两件拖了很久的事一起收了尾：一是让界面和插件菜单彻底全中文，二是把滤镜菜单按作者/来源重新排成一棵 `扩展\...` 树。

这篇文章不是官方教程，只是我自己的做法记录：为什么这么折腾、工具长什么样、更新后按什么顺序补，以及哪里翻过车。我的原则一直没变——安装目录 `C:\Program Files\AviUtl2` 只读，所有折腾都在数据目录 `C:\ProgramData\aviutl2` 里进行；改任何东西之前先备份，能预览就先预览。本体用法和脚本语法这里不展开，可以看 [AviUtl2 扩展编辑器完整指南](./aviutl2-guide) 和 [Lua 脚本指南](./script-guide)。

## 界面全中文：一行配置背后的三层文件

### 1. 先把语言切过去

界面语言这件事本身只有一行配置。在 `aviutl2.ini` 里：

```text
[Translate]
Language=zh
```

重启 AviUtl2 后，本体和插件会去 `Language\` 里找对应的语言文件。问题从来不是这行配置，而是 `zh` 这个名字下面到底要放多少东西。

### 2. 主文件 `zh.aul2` 与 130 个差分文件

我把中文语言文件分成两层：

- **主文件 `Language\zh.aul2`**：负责本体界面（菜单、对话框、提示、21 个 `[Tips.*]` 工具提示节等），33 个节、1,640 条。这个文件不是我从零翻的，底子是社区译稿（文件头的 `Information` 保留着原作者“正电子海（Nsyw）”的署名），我做的事情是在它上面持续查漏、补译、校对。
- **差分文件 `Language\zh.*.aul2`**：负责单个脚本/插件的效果名和参数名，130 个文件、合计 11,955 条。比如 `zh.tim.anm2.aul2`（188 节、2,110 条）、`zh.satsuki.anm2.aul2`（156 节、1,368 条）、`zh.Basic_S.aul2`（94 节、961 条）。脚本名带多重扩展名时，我保留完整 stem（`zh.tim.anm2.aul2` 而不是 `zh.tim.aul2`），避免同名脚本互相覆盖。

为什么不直接改脚本/插件分发的 `Default.*.aul2` 或 `English.*.aul2`？因为那些是作者的原始文件，更新时会被覆盖；而且第三方包里还可能自带 `简体中文.AutoBlendLight.aul2`、`简体中文.Pixelizer.aul2` 这类文件。它们不算在我的 `zh.` 前缀体系里，也不进我的流水线，留在原地不动，我不去动别人的命名。

另外两个特殊文件：

- `zh.menu.aul2` 是自动生成的滤镜菜单译文，第二部分会讲，它不算在 130 个差分文件里；
- `zh_test.aul2` 是测试副本，平时不加载，只在“先试再合并”那一步出现。

### 3. 本体更新后的查漏补译：以 2.1.24 为例

本体更新后最烦的一点是：`English.aul2` 跟着更新了，新文案多了，但 `zh.aul2` 不会自动长出来。所以每次更新完，我第一步就是跑查漏：

```bash
python tools\l10n_core.py scan --exe-candidates
```

`tools\l10n_core.py` 的 `scan` 是只读的，它找三类缺口：

- **[A]** `English.aul2` 里有、`zh.aul2` 里没有的条目；
- **[B]** `Default.*.aul2` 的提示文本里有、`zh` 里没有的条目；
- **[C]** 从 `aviutl2.exe` 的 UTF-16LE 字符串里挖出来的日文候选文案。

找到缺口后再翻译：

```bash
python tools\l10n_core.py translate --dry-list   # 先看清单，不写盘
python tools\l10n_core.py translate --write      # 确认后再写
```

本体查漏走的是本地 LM Studio（默认 `http://127.0.0.1`，端口 `1234`，接口 `/v1`；默认模型 `qwen3.5-4b@q4_k_s`，`reasoning_effort="none"`），不联网、不产生外部依赖。工具默认只预览，`--write` 才真正落盘，而且写之前会自动备份到 `Backup\l10n\`。

最近一次 2.1.24 更新后的补译流程就是照这个走的：

1. 本体更新后，`English.aul2` 跟着一起更新；我跑 `scan` 找缺口，再用本地模型补译。
2. 先产出测试副本 `zh_test.aul2`（76,531 B，33 节、1,640 条），它的 `Information` 特意标了“（测试副本：+67 条新译）”，和正式文件区分开。
3. 确认这批新译没问题后合并回 `zh.aul2`（76,497 B），合并前在 `Backup\l10n\` 留了 `zh.aul2.bak-*` 备份。现在 `zh.aul2` 和 `zh_test.aul2` 的 diff 只剩 `Information` 那一行不同，节数和条数一致。

### 4. 译后闸门：`tools\l10n_qa.py`

翻译模型再小，也会有漏译、偷懒、把英文名原样抄回来的情况，所以每条译文都要过 `tools\l10n_qa.py` 的 `judge()` 闸门。它会把有问题的条目判成这几种：

`EMPTY`、`KANA`、`SAME_JPKANJI`、`SAME_TRAD`、`SAME_LATIN`、`ENGLISH`。

我的口径稍微严格一点：**英文名也要汉化**，所以 `SAME_LATIN` 被定为硬缺陷（`hard`），这也是之前专门裁决过的规则。反过来，中日同形汉字和通用缩写不算缺陷——比如 `CelShadow` 里 `光源=光源`、`照射半径=照射半径` 是合理的，而 `セル影=赛璐璐阴影`、`円=圆形`、`四角形=四边形` 就照常翻。

写盘规范也在这一步兜底：保留原文件的 BOM 与行尾（通常是 UTF-8 无 BOM + CRLF），先备份、再写临时文件、最后 `os.replace` 原子替换；所有工具默认 dry-run，不传 `--write` 不会动文件。需要按“文件 + 行号”精确打补丁时用 `tools\l10n_patch_zh.py`，它是 fail-closed 的：行号对不上就拒绝写。

### 5. 脚本级汉化、`l10n.bat` 与跳过白名单

脚本自己的效果名/参数名走另一条工具链：根目录的 `aviutl2_l10n.py`（v2.3，约 1,600 行）负责解析脚本注解、生成 `.aul2`、调用 AI 翻译；`aviutl2_l10n_cli.py`（约 688 行）是交互式命令行；`l10n.bat` 是快捷启动：

```text
python aviutl2_l10n_cli.py -s Script -o Language
```

它会把 `Script\` 扫成 `Language\zh.*.aul2`。区段命名规则是固定的：

- 脚本里有 `@EffectName` 声明 → 区段名 `[声明名@脚本名]`；
- 没有 `@` 声明 → 区段名 `[裸脚本名]`；
- `--information` 只作为描述文本，不参与区段名。

这个入口会调用外部 AI 服务，密钥是单独存放的，不写进 `aviutl2.ini`，也不进仓库。`.bat` 文件我还一直守着“只写 ASCII 内容”的习惯，避免 Windows 批处理按本地代码页解析时出乱子。

还有个很容易忽略的配置：`l10n_skip_dirs.txt`。它是目录白名单，目前只启用了 `MCP`，注释里列了备选（`MCP\alemon_tex`、`Respectrum93_old_script`、`map_data`、`anm`），但没有启用。也就是说 parse、generate、translate 三个阶段都会跳过 `Script\MCP\`，不去给那 205 个 Alemon 移植脚本批量生成或改写中文文件。需要临时覆盖时可以用 `--skip-dir` 或 `--no-skip-dirs`。顺便提一句，文件注释里写的“209 个 `Alemon_*.anm2`”是当时的数字，现在实际是 205 个——注释会过期，统计要以目录为准。

## 滤镜菜单：把 1,122 个效果排成 `扩展\` 作者树

### 1. 我为什么要动 `aviutl2.ini` 的 `label=`

装了一堆脚本之后，过滤镜菜单就变成灾难：本体基础分类里混着几十上百个第三方脚本，`动画效果`、`アニメーション効果` 下面根本翻不到想要的东西，同一作者的效果还散落在不同分类里。

后来我发现，`aviutl2.ini` 里每个 `[Effect.*]` 节都记着 4 个键：`label`、`hide`、`order`、`PresetExclude`。全文件 1,613 个节里有 **1,122 个 `Effect.*`**、1,539 行 `label=`（其中 369 条为空，1,170 条非空）。也就是说，**菜单显示成什么样，其实是我自己 ini 里的 `label=` 说了算**——我完全可以在不改任何脚本文件的前提下，把第三方效果按作者/来源统一收进 `扩展\` 树下。

于是就有了现在的结构：

```text
扩展
├─ tim\...                    （228 条）
├─ satsuki\...                （227 条）
├─ Alemon\...                 （203 条）
├─ Respectrum93_old_script\...（81 条）
├─ Basic_S\...                （41 条）
├─ gasdyueer\...              （25 条，自写脚本）
└─ ...
```

实测一共 **867 条** `label=` 以 `扩展\` 开头，二级分组按作者/来源分：

| `扩展\` 下二级目录 | 条数 |
|---|---:|
| `tim` | 228 |
| `satsuki` | 227 |
| `Alemon` | 203 |
| `Respectrum93_old_script` | 81 |
| `Basic_S` | 41 |
| `gasdyueer`（自写） | 25 |
| `Stylize` | 12 |
| `Text` | 10 |
| `Path_S` | 10 |
| `NoiseKit` | 9 |
| `Region_S` | 8 |
| `どこでもバッファ` | 4 |
| `anm` | 3 |
| `ultra_swiper` / `Transition` / `TA` / `MCP` / `Beive60` / `AutoBlendLight` | 各 1 |

剩下没动的是原有的基础分类体系（工具里保留 12 个基础分类，比如 `カスタムオブジェクト`、`アニメーション効果`、`加工`、`変形`、`装飾` 等），以及 369 条空 label。还有 306 行 `hide=1` 是把不常用的效果直接隐藏掉。

### 2. 脚本里的 `--label` 是另一回事

这里要分清两处 label：

- **脚本源码里的 `--label:`** 是脚本作者写死的默认标签；
- **`aviutl2.ini` 里的 `[Effect.*] label=`** 是我本机菜单实际显示的分类。

我对脚本源码的约定是：自己新写的脚本（包括 AI 帮我起草的）一律 `--label:gasdyueer`，需要细分就嵌套，比如 `Script\vfxport\` 的 6 个脚本、22 个效果全部是 `--label:gasdyueer\VHS`。第三方脚本原有的 `--label:` 我一个字节都不改；`Script\MCP\` 里那 200 多个 Alemon 移植保持 `--label:Alemon\*`；只有 `MoveIn.anm2` 这类我自己接手改过的，才用 `--label:gasdyueer` 标出来。

改完 `Script\` 下的脚本必须重启 AviUtl2 才生效——它没有 rescan 命令。新脚本第一次启动还会弹“添加脚本·插件”的授权确认。

### 3. 两个只干一件事的工具

**`tools\effect_label_reclassify.py`（434 行）**：只改写 `aviutl2.ini` 里 `[Effect.*]` 块内的 `label=` 行，别的节、别的键一概不碰。它的保护措施很啰嗦，但很值：

- 默认 dry-run，只打印方案；
- 常量 `EXT = "扩展"`，保留 12 个基础分类；
- `--write` 前自动备份（备份命名如 `aviutl2.ini.bak-*`），并校验原文件 sha256；
- 写盘保持 UTF-8 无 BOM + CRLF；
- 写后断言：区段总数不变、非 label 行一个字符都没变、受保护路径的 mtime 没被碰过。

执行痕迹在 `Backup\` 里也能看出来：较早的备份里 `扩展\` 还是 0 条，后面的备份已经是 867 条；之后又把自写脚本补成现在的 25 条 `扩展\gasdyueer`。

**`tools\menu_label_translations.py`（356 行）**：解决“中文菜单”的最后一公里。它不会凭空翻译，而是从现有的 `zh` 语言文件 `[Effect]` 译文里派生，生成 `Language\zh.menu.aul2`，把 `扩展\...` 这些新 label 换成中文。比如：

```text
扩展\Basic_S=扩展\基础合集
扩展\Basic_S\ぼかし=扩展\基础合集\模糊
扩展\tim\色調整\@カメレオン効果=扩展\tim\颜色调整\@变色龙效果
扩展\どこでもバッファ=扩展\任意缓冲
```

现在这个文件是 1 个 `[Effect]` 节、106 条，7,284 B，文件头写着“自动生成，改它请改生成器”。同样默认 dry-run；旧文件内容和生成结果不同时会先备份到 `Backup\l10n\` 再写。

### 4. 我的执行顺序

如果照着做，我会按这个顺序：

1. 先把 `aviutl2.ini` 备份好（工具也会自动备，但我不嫌多一份）。
2. 跑 `python tools\effect_label_reclassify.py` 看预览，确认哪些效果会被分到哪个作者下。
3. 没问题再 `python tools\effect_label_reclassify.py --write`，看一遍写后断言是否通过，然后重启 AviUtl2 检查滤镜菜单。
4. 跑 `python tools\menu_label_translations.py` 预览，再 `--write` 生成 `Language\zh.menu.aul2`，重启检查中文菜单名是否对上。
5. 以后新增自写脚本时用 `--label:gasdyueer\...`；如果新 label 还没中文，就补进现有 zh 语言文件后再跑一次第 4 步。

### 5. 踩过的坑和注意事项

- **别用普通编辑器批量替换 `aviutl2.ini`。** 它和语言文件都是 UTF-8 无 BOM + CRLF，编辑器一顺手加个 BOM 或改成 LF，就可能出现玄学问题。用脚本并断言格式最稳。
- **`label=` 只改 `[Effect.*]` 里的。** 文件里还有 `Window.*`、`Font.*`、`Movement.*` 等节，直接全局查找替换会误伤。
- **第三方文件只读。** `Default.*.aul2`、`English.*.aul2`、`简体中文.*.aul2` 和脚本自带的 `--label` 都不改；汉化成果放在 `zh.*.aul2`，菜单整理放在 `aviutl2.ini` 的 `label=`。
- **旧版不删，只禁用。** `Script\Respectrum93_old_script\` 里保留了 37 个 `.disabled` 的旧格式文件，和转换后的 `.anm2/.obj2` 并存；`aviutl2.ini` 里还有 26 条 `削除済み` 收着不再用的效果。转换前我还留了整份 102 个文件的备份在 `Backup\Respectrum93_old_script_backup_*\`。能回收站解决的事，不值得用删除解决。
- **白名单跳过是有意的。** `Script\MCP\` 的 Alemon 移植不批量汉化、不改标签，重生成容易把别人的东西搅乱；`l10n_skip_dirs.txt` 里只启用 `MCP`，其他目录即使写在注释里也不会生效。
- **英文漏译算缺陷，同形汉字不算。** `l10n_qa.py` 卡的是假名残留、空译文、原样英文这类情况；`光源=光源` 这种一致的同形词不必硬翻成怪词。
- **批量写授权要先想清楚。** 新脚本的 `module.ini` `trust=1` 等于替自己做了安全决定，我宁可一个个确认弹窗，也不预先批量写。
- **旧文档里的计数会过期。** 比如根目录 `AGENTS.md` 还记着 2.1.12、145 条 trust，`l10n_skip_dirs.txt` 注释写着 209 个 Alemon 脚本；实际已经是 2.1.24、365 条 trust、205 个。动手前看目录实态，不看旧笔记。

## 文件清单

| 位置 | 作用 |
|---|---|
| `Language\zh.aul2` | 本体中文主文件（底稿：正电子海 Nsyw；持续增补，当前 33 节 1,640 条） |
| `Language\zh.*.aul2` | 脚本/插件级差分文件（130 个，合计 11,955 条） |
| `Language\zh.menu.aul2` | `扩展\` 菜单自动译文（106 条，工具生成） |
| `Language\zh_test.aul2` | 查漏补译的测试副本 |
| `aviutl2.ini` | `[Translate] Language=zh`；1,122 个 `Effect.*` 的 `label=` 菜单树 |
| `l10n_skip_dirs.txt` | 汉化跳过白名单（当前启用 `MCP`） |
| `l10n.bat` | 脚本汉化 CLI 快捷入口（ASCII） |
| `tools\l10n_core.py` | 本体 `zh.aul2` 查漏 + 本地 LM Studio 翻译（测试副本 → 合并） |
| `tools\l10n_qa.py` | 译后 QA 闸门（含“英文名也要汉化”口径） |
| `tools\l10n_patch_zh.py` | 按（文件, 行号）fail-closed 打补丁 |
| `tools\effect_label_reclassify.py` | 只改 `[Effect.*] label=` 的菜单重排工具（dry-run + 备份 + 断言） |
| `tools\menu_label_translations.py` | 派生 `zh.menu.aul2` 的菜单译文生成器 |
| `Backup\l10n\` | 语言文件写前备份（`zh.aul2.bak-*`） |
| `Backup\aviutl2.ini.bak-*` | ini 大改前备份（比对前后备份可看到 0 → 867 条的变化） |

折腾这一套的初衷其实很朴素：我不懂日语，但想安心用中文找滤镜、调参数、读报错。汉化靠“社区底稿 + 本地模型查漏 + QA 闸门 + 先测试副本再合并”，菜单靠“脚本只动 ini、默认预览、写前备份、写后断言”。这套东西不完美，至少每次本体更新完，我知道该按什么顺序把它修回来。
