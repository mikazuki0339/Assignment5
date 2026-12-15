# 设计规范 · 手写纸张的简约温馨风（手帐 / 日记本）

- 项目：陈一凡作品集（2025106048 · 网络与新媒体（智能传播）· 新媒体交互设计）
- 适用文件：`index.html`、`index01–04.html`
- 原则：**先像一张纸，再谈交互**。所有装饰都应让人相信「这是一本被翻旧的本子」。

---

## 一、视觉关键词

手帐、日记本、牛皮纸、拍立得、详情便签、纸胶带、回形针、虚线印章框、手绘线条、铅笔字、咖啡渍。
整体气质：安静、温暖、有手作的不完美感；装饰克制，文字优先。

## 二、配色

### 2.1 主色板（`:root` 变量）

| 变量 | 色值 | 名称 | 用途 |
| --- | --- | --- | --- |
| `--paper` | `#F5F2EB` | 纸张米白 | 页面主纸色、印章按钮反白文字 |
| `--paper-warm` | `#F8F4EA` | 暖纸白 | 纸张渐变亮部、顶栏底色 |
| `--paper-deep` | `#EFE7D6` | 纸张暗部 | 纸张渐变暗部、纸面阴影 |
| `--kraft` | `#C9A87C` | 牛皮纸 | 纸胶带、分割线、页边装饰 |
| `--ink` | `#3E362E` | 深褐文字 | 标题与正文主色 |
| `--ink-soft` | `#6B5F52` | 次级褐 | 简介、状态、注释 |
| `--ink-faint` | `#8C7D6B` | 弱化褐 | 编号、页脚、英文标签 |
| `--stamp` | `#B4552D` | 印章红 | 印章、抽签按钮、重点提示、下划线 |
| `--green` | `#4F6B4A` | 墨绿 | 「已上线」标签 |
| `--line` | `rgba(107,95,82,.22)` | 淡褐线 | 虚线分隔、边框 |
| `--shadow` | `rgba(62,54,46,.18)` | 纸张投影 | 卡片与纸张容器投影 |

### 2.2 页面背景与卡片色

| 用途 | 色值 |
| --- | --- |
| 桌面（页面底色） | `radial-gradient(120% 85% at 50% 0%, #F2EAD9 0%, #E8DDC8 52%, #DCCFB6 100%)` |
| 封面纸 | `linear-gradient(158deg, #F8F4EA, #F3EDDF 48%, #EFE7D6)` |
| 作品页纸 | `linear-gradient(158deg, #F8F4EA, #F3EDDF 46%, #EFE7D6)` + 31px 横线 |
| 卡片 01 拍立得 | `#FBF6EA` |
| 卡片 02 便签 | `#F3DCCB` |
| 卡片 03 拍立得 | `#E3E7D8` |
| 卡片 04 便签 | `#E9DFEC` |
| 书签 | `linear-gradient(160deg, #F4E8CE, #EADCC0)` |
| 书签选中 | `#F6E6BD` |
| Toast 便签 | `linear-gradient(160deg, #FBF3DD, #F0E2C4)` |

### 2.3 用色规则

1. 单屏颜色不超过 6 种主色；便签卡片的淡粉、淡绿、淡紫只做低饱和区分，明度必须接近纸面。
2. 禁止大面积纯白 `#FFF`，避免破坏复古纸感；需要提亮时用 `rgba(255,255,255,.35)` 叠在纸色上。
3. 印章红只用于「可操作的强调」：印章、抽签按钮、标签、下划线、错误态，不做大块背景。
4. 深色（如作品 01 的《活着》页面 `#0D0C0B`）只出现在图片/内嵌页里，不能蔓延到作品集外壳。
5. 文字与纸面对比度：正文 ≥ 7:1，次级文字 ≥ 4.5:1。

## 三、字体

| 用途 | 字体栈 |
| --- | --- |
| 中文标题 / 正文 | `"LXGW WenKai", "Kaiti SC", "KaiTi", "STKaiti", "Songti SC", serif` |
| 英文、数字、编号 | `"Courier New", Courier, ui-monospace, monospace` |
| 印章文字 | 同中文栈，`letter-spacing: .14em ~ .26em` |

| 层级 | 字号 | 行高 | 字距 |
| --- | --- | --- | --- |
| 封面主标题 | `clamp(34px, 5.8vw, 58px)` | 1.32 | 0.1em |
| 作品区标题 | `clamp(28px, 3.8vw, 38px)` | 1.3 | 0.12em |
| 卡片标题 | `clamp(19px, 2.1vw, 23px)` | 1.5 | 0.05em |
| 正文 | 16px | 1.9 | 0.02em |
| 卡片简介 | `clamp(12.5px, 1.3vw, 14px)` | 1.8 | 0.02em |
| 英文眉标 / 编号 | 9–11px | 1.6 | 0.18–0.34em |

规则：中文不靠粗体建立层级，靠字号、留白与颜色深浅；英文一律等宽大写，制造打字机标签感；不加载网络字体，沿用系统楷体回退。

## 四、纸张质感

1. **底色**：多层 `linear-gradient` 叠加，暖白中心、四角略深，模拟受光不均。
2. **噪点**：内联 SVG `feTurbulence`（`baseFrequency .86`）作 `background-image`，`opacity: .13–.3`，`mix-blend-mode: multiply`，禁止引用外部图片。
3. **横线纸**：`repeating-linear-gradient(to bottom, transparent 0 31px, rgba(107,95,82,.045) 31px 32px)`，透明度必须 ≤ 5%。
4. **页边红线**：纸张左侧 `1px` 淡红竖线（`rgba(180,85,45,.16–.18)`），距边 20–40px。
5. **投影**：`0 30px 70px rgba(62,54,46,.26)` + `0 4px 12px rgba(62,54,46,.12)` + 顶部 1px 白色内高光，像铺在木桌上的本子。
6. **圆角**：纸张 2px（几乎直角）；便签 0–2px；手绘按钮使用不规则 `border-radius`。
7. **不做**：纸张纹理图片、渐变高光塑料感、圆角大卡片、投影模糊发光。

## 五、组件规范

### 5.1 纸胶带 `.tape`

- 尺寸：宽 76–176px，高 21–30px；封面顶部 176px，卡片 88px，关于卡 76px。
- 颜色：`rgba(201,168,124,.5–.58)`，叠加 2px 竖向白色细纹（`repeating-linear-gradient`）。
- 边缘：左右各 1px 虚线（`rgba(120,100,70,.28)`），模拟撕口。
- 角度：`-4° ~ 3°`；阴影 `0 3px 8px rgba(62,54,46,.12)`。
- 位置：跨越元素上边缘，一半在纸外。

### 5.2 拍立得 `.photo`（卡片 01 / 03）

- 图像区比例 `4:3`，`overflow: hidden`，1px 半透明褐边。
- 底图：双色对角渐变（如 `#6E4A30 → #C99762 → #E2BC8B`），上覆噪点 `opacity .22`。
- 母题：内联 SVG 线稿，`stroke: rgba(255,248,235,.82)`、`stroke-width: 1.4`、尺寸占 58%。
- 下方留白 ≥ 14px，再排编号、标题、简介。

### 5.3 便签 `.is-note`（卡片 02 / 04）

- 横线纹理 `repeating-linear-gradient` 步距 18px，底部一条 1px 虚线。
- 右上角水印数字：`font-family: mono`、`58px`、`rgba(62,54,46,.1)`，由 `data-big="02"` 注入。
- 左下一条红色手绘下划线：宽 46%、高 2px、`border-radius: 40% 60% 50% 50%`、`rotate(-1.2deg)`。

### 5.4 回形针 `.clip`

- 14 × 34px，`border: 2px solid rgba(140,125,107,.7)`，`border-radius: 8px`，`rotate(12deg)`。
- 内部再一条 1.5px 小 U 形，模拟钢丝；投影 `2px 2px 5px rgba(62,54,46,.12)`。
- 位置：卡片右上角，压在纸张外沿。

### 5.5 虚线印章框与印章

- 虚线框：高 136px（手机 124px），`border: 2px dashed rgba(180,85,45,.5)`，不规则圆角 `22px 30px 18px 28px / 26px 18px 30px 22px`，内底 `rgba(255,255,255,.16)`。
- 印章按钮：88×88px（手机 76px），双层方框（2.5px 外框 + 5px 内缩 1px 内框），默认 `rotate(-8deg)`，底部双层投影模拟厚度。
- 印章痕迹：主字「已启封」`clamp(26px,4vw,32px)`、`letter-spacing .18em`、外框 2px；副字「陈一凡作品集」10px、字距 .26em；整体 `rotate(-4deg)`，颜色 `--stamp`，透明度 95%。
- 落印后虚线转实线淡红，底纹变 `rgba(180,85,45,.045)`，营造「墨渗进纸里」。

### 5.6 手绘边框按钮 `.draw-btn`

- 内边距 `9px 18px`，1.5px 印章红虚线外框，不规则圆角 `255px 18px 225px 15px / 15px 225px 18px 255px`。
- 默认 `rotate(-1deg)`；悬停底色转印章红、文字转纸白、`scale(1.03)` 回正。

### 5.7 书签导航

- 桌面：右侧固定、竖排 `writing-mode: vertical-rl`，`padding: 14px 9px`，右圆角 0，左侧 9px 圆角，阴影向左。
- 选中：底 `#F6E6BD`、字印章红。
- 移动：顶部 sticky 横排小标签，11px 字号，浅黄底 + 1px 褐边。

### 5.8 Toast 便签

- 底部居中，`translate(-50%, 14px) rotate(-1.5deg)` → `translate(-50%, 0) rotate(-1.5deg)`。
- 上方 70×18px 小胶带；内含 8.5px 英文标签「今日推荐」与 14px 作品名。

### 5.9 铅笔光标与下划线

- 光标：28×28 SVG 铅笔（笔杆 `#D8A94E`、笔尖 `#F1D9B5`、橡皮 `#B4552D`），热点 `8 20`（笔尖）。
- 下划线：`background-size: 0% 1.5px → 100% 1.5px`，`transition .4s ease`，颜色继承 `currentColor`。

### 5.10 彩蛋 `.doodle`

- 铅笔圈：58×58px、1.5px `rgba(62,54,46,.17)`、不规则椭圆、`opacity .75`。
- 咖啡渍：66×58px、`radial-gradient` 环状褐 `rgba(122,82,48,.13)`、`blur(.3px)`。
- 随机旋转 `-30°~30°`、缩放 `.75~1.1`；入场 `.5s` 从 `scale(.5)` 淡入。

## 六、动效规范

| 动效 | 参数 | 说明 |
| --- | --- | --- |
| 页面入场 | `opacity + translateY(16px)`，`.9s` | 封面纸张自下而上落桌 |
| 打字机 | 每字 78ms，标点 260ms，光标 1s 闪烁 | 仅欢迎语；`prefers-reduced-motion` 直接显示 |
| 印章悬停 | `.35s cubic-bezier(.2,1.4,.4,1)` | 抬起 7px、放大 1.05 |
| 盖章下压 | `.52s cubic-bezier(.3,.9,.4,1)` | 位移 (-102px, 52px)、旋转 -6°、缩放 .8 后消失 |
| 落印 | `.55s` | `scale 1.25→1`、`blur 5px→0`、`opacity 0→1` |
| 墨迹扩散 | `.8s ease` | 径向渐变 `scale .35→1.25` |
| 封面掀开 | `1s cubic-bezier(.66,0,.34,1)` | `translateY(-104%) rotate(-1.1deg)`，`opacity .2` |
| 卡片悬浮 | `.5s cubic-bezier(.2,1.4,.4,1)` | 回正 + 上浮 8px + `scale 1.03` |
| 卡片拖拽 | 无过渡（实时跟随） | `translate(--dx,--dy)` + `scale 1.02` |
| 卡片回弹 | `.55s cubic-bezier(.2,1.4,.4,1)` | 归零并恢复原始倾角 |
| 抽签抖动 | `.65s ease` | `-3.6° → 2.8° → -1.8°` 衰减摆动 |
| Toast | `.35s opacity + .45s transform` | 自下而上弹入 |
| 交互过渡 | `.25s ~ .35s ease` | 颜色、边框、下划线 |

**统一约束**：只动 `transform` 与 `opacity`；不使用 `setInterval` 做高频动画；`prefers-reduced-motion` 时全部降级为 `0.01ms`。

## 七、布局与间距

- 内容最大宽度：作品纸张 `1120px`，封面 `760px`。
- 纸张内边距：桌面 `54px 60px 50px 86px`（左侧留给页边红线），手机 `22px 18px 26px 26px`。
- 作品网格：桌面两列 `repeat(2, minmax(0,1fr))`，列间距 `clamp(28px,4vw,46px)`；手机单列、间距 30px。
- 卡片内边距 `14px 14px 20px`；卡片之间保留 ≥ 28px 空白，避免投影互相干扰。
- 区块间距：作品区上下 `clamp(34px,6vw,58px)`；关于区上间距 `clamp(34px,6vw,56px)`。

## 八、响应式

| 断点 | 关键变化 |
| --- | --- |
| `max-width: 900px` | 右侧书签隐藏 → 顶部 sticky 书签；关于区纵向；签名左对齐 |
| `max-width: 760px` | 作品单列；卡片倾角 × .55；关闭 3D 倾斜，仅保留 `translateY(-4px) scale(1.015)` |
| `max-width: 560px` | 封面内边距/字号收紧；印章 76px、虚线框 124px；纸张宽度 `calc(100% - 12px)`；toast 贴底 16px |
| `hover: none` | 抵消移动端粘滞 hover；卡片改为 `.pressed{ scale(.975) }` 按压反馈 |

## 九、可访问性

- 装饰元素统一 `aria-hidden="true"`；封面印章区 `role="button" tabindex="0"`，支持 Enter / Space。
- 卡片使用 `<a>` 语义化链接，`draggable="false"` 防止原生拖影。
- 可见焦点：`outline: 2px dashed rgba(180,85,45,.6); outline-offset: 4px`。
- Toast 使用 `role="status" aria-live="polite"`。
- 解锁完成后焦点移至 `#worksTitle`（`tabindex="-1"`），键盘用户可继续 Tab 浏览。
- 不依赖颜色单独传达信息：状态同时用文字（已上线、NO.01）表达。

## 十、命名与代码规范

- CSS 变量统一 `--kebab-case`；类名 `BEM 近似`：`.card`、`.card-paper`、`.card-foot`、`.is-note`、`.card--live`。
- JS 使用 IIFE 包裹、`'use strict'`、`var` 兼容写法，函数按「解锁 / 打字机 / 3D / 拖拽 / 抽签 / 书签 / 彩蛋」分区注释。
- 自定义属性只做状态传递（`--rx/--ry/--sx/--sy/--dx/--dy/--r/--rot/--s`），不参与布局尺寸计算。

## 十一、禁止事项

1. 禁止暗黑科技风、霓虹渐变、玻璃拟态、大面积纯黑背景。
2. 禁止引入 Three.js / GSAP / 动画库。
3. 禁止使用外部字体与图片 CDN（作品 iframe 除外）。
4. 禁止把封面做成必须拖拽才能通过的交互。
5. 禁止用 `box-shadow` 做发光外发光，阴影只能是「纸压在桌面」的自然投影。
