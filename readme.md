# 陈一凡 · 个人简历与作品集（期末作业 5）

一本可以「盖章启封」的手帐式作品集。全站用纸张、牛皮纸胶带、拍立得、便签与印章构成，收录新媒体交互设计课程的四件作品。

## 一、基本信息

| 项目 | 内容 |
| --- | --- |
| 姓名 | 陈一凡 |
| 学号 | 2025106048 |
| 专业 | 网络与新媒体（智能传播） |
| 课程 | 新媒体交互设计 |
| 作品数 | 4 件 |
| GitHub | [@mikazuki0339](https://github.com/mikazuki0339) |
| 线上地址 | https://mikazuki0339.github.io/assignment5/ |

## 二、核心体验

1. **封面盖章解锁**：进入网站先看到一页全屏扉页，包含姓名、学号、专业、课程与手写标题。点击（或按住 / 键盘 Enter）右侧的「启封」印章，印章向下按压、缩放回弹，虚线框内浮出「已启封 / 陈一凡作品集」的印章痕迹，墨迹向外扩散；停顿约 0.6 秒后，整页纸张向上掀开退场，平滑露出下方作品合集。不想盖章可点「跳过，直接看作品」。
2. **拍立得 + 便签卡片**：四件作品分别是拍立得、便签、拍立得、便签的混合排布，初始轻微倾斜，配纸胶带与回形针。
3. **3D 纸张悬浮**：鼠标在卡片上移动时卡片回正、上浮放大，阴影随指针位置偏移，离开后弹性回弹。
4. **桌面整理**：按住卡片可小范围拖动（±46px / ±36px），松手弹回原位；位移小于 7px 视为点击，正常跳转作品。
5. **抽个签**：点击「抽个签」，随机高亮并抖动一张卡片，底部弹出小便签显示「NO.xx · 作品名」。
6. **纸质书签导航**：桌面右侧竖排书签，手机端顶部横向书签，点击平滑滚动。
7. **铅笔光标与手绘下划线**：全站铅笔 SVG 光标；经过标题、按钮时下划线从左向右「画」出来。
8. **小彩蛋**：点击页面空白处会留下极淡的铅笔圈或咖啡渍，最多同时存在 8 个，超出自动淘汰最旧的一个。

## 三、技术栈

- 原生 HTML5 + CSS3 + JavaScript，**单文件内嵌样式与脚本**，无构建工具
- 纸张质感由多层 CSS 渐变 + 内联 SVG `feTurbulence` 噪点 data URI 实现
- 动效使用 CSS `transition` / `animation`，拖拽使用 Pointer Events，无 requestAnimationFrame 高频循环
- 不引入 Three.js、jQuery、GSAP 等重型库，不引用外部图片与 Web 字体
- 图标与插图（书、叶、茧、人脸、印章、铅笔、GitHub）全部为内联 SVG

## 四、目录结构

```
/
├── index.html              作品集首页：封面盖章解锁 + 四件作品合集
├── index01.html            作品 01《活着》名著交互网页（内嵌阅读页）
├── index02.html            作品 02 拾光集 · 个人知识花园（内嵌阅读页）
├── index03.html            作品 03 信息茧房模拟器（内嵌阅读页）
├── index04.html            作品 04 AI换脸诈骗第一案（内嵌阅读页）
├── images/
│   └── avatar.svg          个人头像占位图（手绘线稿 + 纸胶带 + 印章）
├── other/
│   └── .gitkeep            预留目录，用于放草稿/素材说明等非发布内容
├── readme.md               项目说明（本文件）
├── plan.md                 开发计划与里程碑
├── design.md               视觉设计规范
├── prd.md                  产品需求文档
├── brief.md                课程任务书
├── agent.md                Agent 协作行为准则
├── handoff.md              交接说明
├── skills.md               技能清单
├── info.md                 简历信息与头像引用路径
├── archive/                历史页面归档（不参与课程提交）
└── information-cocoon*.html、probe-frame.html   开发期临时文件，可删除
```

## 五、本地运行

1. 直接双击 `index.html` 即可打开，无需服务器。
2. 建议使用最新版 Chrome / Edge / Safari，保持浏览器缩放 100%。
3. 四件作品通过 `index01–04.html` 的 `iframe` 加载各自的线上页面，浏览作品内容时需要联网；首页本身离线可用。
4. 相机、字体等均为系统字体回退，不依赖网络字体，断网也不会出现字体闪烁。

## 六、线上部署（GitHub Pages）

- 仓库：`mikazuki0339/assignment5`，默认分支 `main`
- 部署方式：`Settings → Pages → Deploy from a branch → main / (root)`
- 访问地址（仓库名已统一为小写）：
  - 首页：https://mikazuki0339.github.io/assignment5/
  - 作品 01：https://mikazuki0339.github.io/assignment5/index01.html
  - 作品 02–04：同理替换为 `index02.html` / `index03.html` / `index04.html`
- 四件作品原始页面：
  - 作业 1：https://mikazuki0339.github.io/assignment1/
  - 作业 2：https://mikazuki0339.github.io/assignment2/
  - 作业 3：https://mikazuki0339.github.io/assignment3/
  - 作业 4：https://mikazuki0339.github.io/assignment4/
- 更新流程：修改本地文件 → 覆盖仓库同名文件（提交信息建议 `feat:` / `fix:` 前缀）→ 等待 Pages 构建 `built` → 用 Ctrl+F5 强刷确认
- 注意：仓库名（`assignment1`～`assignment5`）与文件名统一使用小写，避免路径大小写不一致导致 404。

## 七、维护指引

- 改配色：只需修改 `index.html` 顶部 `:root` 中的变量（`--paper`、`--ink`、`--stamp` 等）。
- 改作品信息：搜索卡片注释 `NO.01`～`NO.04`，文案在 `h3` 与 `p` 中；跳转地址在 `<a class="card" href="...">`。
- 换作品内嵌地址：修改 `index01–04.html` 中 `iframe` 的 `src` 与「新窗口打开」的 `href`。
- 换头像：替换 `images/avatar.svg`（或新增 `images/avatar.jpg` 并同步更新 `info.md` 中的引用路径）。
- 所有页面均为单文件，改完刷新即可，不需要打包或编译。

## 八、更新记录

| 版本 | 内容 |
| --- | --- |
| v1.0 | 首页与四个作品入口、手帐视觉、基础悬停与打字机 |
| v1.1 | 新增封面盖章解锁、3D 卡片悬浮、拖拽整理、抽签、书签导航、铅笔光标、彩蛋；补齐 `images/`、`other/` 与全部文档 |

—— 写于新媒体交互设计课。愿这本小册子越来越厚。
