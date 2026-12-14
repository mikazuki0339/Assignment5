# 陈一凡 · 个人简历与作品集

一个用「手帐 / 日记本」语言写成的个人作品集网站。它不追求炫技，而是把四份课程作业像照片和便签一样，一页一页贴进一本属于我的小册子里。

- 站长：陈一凡（2025106048）
- 专业：网络与新媒体（智能传播）
- 课程：新媒体交互设计
- GitHub：[@mikazuki0339](https://github.com/mikazuki0339)

## 技术栈

- 原生 HTML5 + CSS3 + JavaScript，无构建工具
- 纯 CSS 实现纸张、胶带、拍立得、手绘边框与全部动效
- 不依赖 Three.js 等重型 3D 库，不引用外部图片与字体文件
- 响应式布局，适配桌面与手机

## 如何运行

1. 直接双击 `index.html`，浏览器即可打开。
2. 推荐使用最新版 Chrome / Edge / Safari。
3. 四件作品均以「作品集顶栏 + 内嵌页面」的形式呈现，内容来自各自的线上页面，浏览时需要联网。

## 目录结构

```
/
├── index.html         作品集首页（个人档案 + 四件作品）
├── index01.html       作品 01《活着》内嵌阅读页
├── index02.html       作品 02 拾光集内嵌阅读页
├── index03.html       作品 03 信息茧房内嵌阅读页
├── index04.html       作品 04 AI换脸诈骗内嵌阅读页
├── readme.md          项目说明
├── plan.md            项目计划
├── design.md          设计规范
├── agent.md           Agent 行为准则
├── handoff.md         交接说明
├── prd.md             产品需求文档
├── brief.md           任务书
├── skills.md          技能清单
├── info.md            个人信息
└── archive/           历史页面归档（不参与发布）
```

## GitHub Pages 部署

1. 新建仓库，建议命名为 `mikazuki0339.github.io`（用户主页）或任意项目仓库名。
2. 将本目录下除 `archive/` 外的文件推送到仓库默认分支（`main`）。
3. 打开仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待 1–3 分钟，访问：
   - 用户主页：`https://mikazuki0339.github.io/`
   - 项目仓库：`https://mikazuki0339.github.io/<仓库名>/`
5. 若作品 01 需要指向其它地址，修改 `index01.html` 中的跳转链接即可。

## 维护说明

- 所有页面均为单文件，修改内容不需要打包。
- 视觉变量集中在 `index.html` 顶部的 `:root` 中，改色只需改一处。
- 作品内容更新后，只需替换 `index01–04.html` 中 `iframe` 的 `src` 地址即可。

—— 写于新媒体交互设计课，愿这本小册子越来越厚。
