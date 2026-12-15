# HANDOFF.md · 交接说明

- 项目：陈一凡作品集（作业 5）
- 学号：2025106048｜专业：网络与新媒体（智能传播）｜课程：新媒体交互设计
- 线上：https://mikazuki0339.github.io/assignment5/
- 交接版本：v1.1（封面盖章解锁 + 作品集趣味交互已上线）

---

## 一、当前状态

| 项目 | 状态 |
| --- | --- |
| 首页视觉（手帐纸张体系） | ✅ 完成 |
| 封面盖章解锁（点击/按住/键盘/触摸/跳过） | ✅ 完成并验证 |
| 四作品入口与内嵌页 | ✅ 完成，四个子页面线上 200 |
| 3D 悬停 / 拖拽整理 / 抽签 / 书签 / 铅笔光标 / 彩蛋 | ✅ 完成并验证 |
| 响应式（1440 / 768 / 390） | ✅ 完成，无横向溢出 |
| 文档 9 份 + `images/` + `other/` | ✅ 完成 |
| 线上部署 | ✅ 已覆盖 `index.html`，Pages 构建 `built` |

## 二、如何启动

1. 双击 `index.html`，或把整个目录放到任意静态服务器根目录。
2. 作品 01–04 通过 `iframe` 加载各自线上页面，**需要联网**；首页本体离线可用。
3. 建议浏览器缩放 100%，使用最新版 Chrome / Edge / Safari。

## 三、文件职责

| 文件 | 职责 | 改动注意 |
| --- | --- | --- |
| `index.html` | 首页：封面、作品网格、关于、全部交互 | 单文件，样式与脚本内嵌，改完刷新即可 |
| `index01.html` | 《活着》壳页，`iframe` → assignment1 | 改 `iframe[src]` 与「新窗口打开」`href` |
| `index02.html` | 拾光集壳页，`iframe` → assignment2 | 同上 |
| `index03.html` | 信息茧房壳页，`iframe` → assignment3 | 同上 |
| `index04.html` | AI换脸诈骗壳页，`iframe` → assignment4 | 同上 |
| `images/avatar.svg` | 手绘风头像占位图 | 换真实照片时保持文件名小写 |
| `other/` | 预留（草稿、素材说明） | 不参与展示 |
| 9 份 md | 课程文档 | 别改文件名大小写 |

## 四、关键实现索引（`index.html`）

### 4.1 结构与类名

| 位置 | 选择器 | 说明 |
| --- | --- | --- |
| 封面 | `section#cover.cover` | 全屏固定层，`z-index:100` |
| 封面纸张 | `.cover-inner` | 噪点、横线、页边红线、胶带 |
| 个人信息 | `dl#id-list > .id-row` | 专业 / 学号 / 课程三行 |
| 盖章舞台 | `#sealStage`（`role="button" tabindex="0"`） | 虚线框 + 印章 + 印章痕迹 |
| 印章按钮 | `.seal-stamp` | `tabindex="-1"`，仅视觉 |
| 印章痕迹 | `.seal-mark` | 「已启封」「陈一凡作品集」 |
| 跳过链接 | `#skipLink` | 兜底入口 |
| 作品集层 | `main#portfolio` | 初始 `opacity:0`、`pointer-events:none` |
| 作品纸 | `.sheet` | 横线纸 + 页边线 + 噪点 |
| 作品卡片 | `.card` → `.card-paper` | 01/03 拍立得，02/04 便签 `.is-note` |
| 书签 | `nav.bookmarks` / `.mobile-nav` | 桌面竖排 / 移动 sticky |
| 抽签按钮 | `[data-draw]` | 出现两处（标题下、移动书签栏） |
| 提示 | `#toast` | `role="status" aria-live="polite"` |
| 彩蛋层 | `#doodles` | `.doodle.pencil` / `.doodle.coffee` |

### 4.2 关键函数（`<script>` 内）

| 函数 / 区块 | 作用 |
| --- | --- |
| `unlock(withStamp)` | 移除 `locked`、加 `unlocked`；有印章时依次加 `.stamping`（300ms）→ `.sealed`（1080ms 后 `liftCover`） |
| `liftCover()` | 加 `.lifted`，1050ms 后 `display:none`，1200ms 后聚焦 `#worksTitle` |
| 打字机 IIFE | 每字 78ms、标点 260ms；`prefers-reduced-motion` 直接显示 |
| 3D 悬浮 | 仅 `(hover:hover) and (pointer:fine)`；`pointermove` 写 `--rx/--ry/--sx/--sy` |
| 拖拽 | 7px 阈值、限幅 ±46/±36、松手 `.snapping` 归零、`data-dragged` 拦截点击 |
| `drawOne()` | 随机卡片加 `.picked/.shake`，写 toast 文案，2.8s 收起 |
| 书签高亮 | 点击切换 `.active` |
| 彩蛋 | document click，排除交互元素，最多 8 个，超出移除最旧 |

### 4.3 关键 CSS 动画

| 名称 | 用途 |
| --- | --- |
| `@keyframes coverIn` | 封面纸张入场 |
| `@keyframes stampDown` | 印章压向虚线框并消失 |
| `@keyframes cardShake` | 抽签时卡片摆动 |
| `@keyframes doodleIn` | 彩蛋淡入 |
| `@keyframes caret` | 打字机光标闪烁 |
| `.cover.lifted` | 封面 `translateY(-104%) rotate(-1.1deg)` 掀开 |
| `.card.dragging` | 覆盖 `:hover/:active`，保证拖拽时 `translate` 生效 |

## 五、常见修改流程

### 改一句作品简介

1. 在 `index.html` 搜索 `NO.02`；
2. 修改对应 `.card` 内的 `h3` 或 `p`；
3. 刷新验证卡片高度是否被撑开（两列时注意对齐）。

### 换作品内嵌地址

1. 打开对应 `index0X.html`；
2. 同步修改 `iframe[src]` 与 `<a class="open" href="...">`；
3. 确认新地址允许被 iframe 嵌入（无 `X-Frame-Options: DENY`）。

### 改配色

只改 `index.html` 顶部 `:root`：`--paper`、`--ink`、`--stamp`、`--kraft` 等；不要散改规则。

### 换头像

替换 `images/avatar.svg`，或新增 `images/avatar.jpg` 并同步 `info.md` 中的引用路径与 `src`。

## 六、部署

本机没有 git 与 `.git` 目录，历史部署通过 GitHub CLI + Contents API 覆盖文件完成：

```powershell
# 1) 取远端当前 sha
gh api repos/mikazuki0339/assignment5/contents/index.html --jq .sha

# 2) 用 base64 内容 PUT（脚本见下）
$src = 'C:\Users\cyf12\Documents\Trae-CN\default\index.html'
$sha = (gh api repos/mikazuki0339/assignment5/contents/index.html --jq .sha)
$b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($src))
$body = @{ message = 'feat: update portfolio'; content = $b64; sha = $sha; branch = 'main' } | ConvertTo-Json -Compress
[IO.File]::WriteAllText("$env:TEMP\gh-put.json", $body, (New-Object System.Text.UTF8Encoding($false)))
gh api -X PUT repos/mikazuki0339/assignment5/contents/index.html --input "$env:TEMP\gh-put.json" --jq '.commit.sha'

# 3) 等待并检查构建
gh api repos/mikazuki0339/assignment5/pages/builds/latest --jq .status   # 期望 built
```

- 提交后约 20–60s 生效；验证首页 200、关键标记、四个子页面 200。
- 若 `gh` 未安装：`C:\Users\cyf12\.local\gh\Program Files\GitHub CLI\gh.exe`。
- 注意：PowerShell 5 的脚本文件不要含中文注释（易被按 ANSI 解析出错），必要时写成英文。

## 七、已知问题

1. **作品内容依赖外网**：`index01–04.html` 为 iframe 壳页，离线时内嵌区域空白（顶栏仍可用，可点「新窗口打开」）。
2. **作业 1 视频验证未闭环**：压缩后的 `huozhe.mp4`（约 808KB）在无头浏览器中出现 `readyState 0`，文件 Hash 与线上一致，怀疑是无头媒体管线限制；建议用真实浏览器复验一次。
3. **移动端无法拖拽卡片**：为保证页面可滚动，触摸设备只保留按压反馈，这是设计取舍。
4. **书签 active 仅跟随点击**：滚动时不会自动高亮，属已知简化。

## 八、后续建议

1. 用真实作品截图替换四张卡片的渐变图形（压缩到 200KB 内）。
2. 用 IntersectionObserver 让书签随滚动自动高亮。
3. 若老师需要单机演示，可把 `index01–04.html` 改为本地直接嵌入，去掉外网依赖。
4. 补一份 30 秒演示脚本（点印章 → 抽签 → 点进作品 → 返回），方便课堂讲解。

## 九、交接检查

- [ ] `index.html` 打开即封面，点击印章可进入。
- [ ] 四件作品均可打开。
- [ ] `images/avatar.svg` 存在且可预览。
- [ ] 9 份文档存在且内容完整。
- [ ] 线上地址可访问，Ctrl+F5 后与本地一致。
