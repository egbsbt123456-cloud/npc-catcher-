# NPC生成器 v2.1.1

用于从 SillyTavern 剧情中生成、扫描、管理和更新 NPC 世界书条目的扩展。

## v2.1.1 修复

- 修复手机端点击悬浮球后，功能面板被推到屏幕顶部或显示在可视区域外的问题。
- 手机端功能窗口改为底部抽屉布局。
- 使用 `visualViewport` 实时适配浏览器地址栏、底部导航栏、横竖屏和软键盘造成的可视高度变化。
- 强制提升窗口层级，避免被 SillyTavern 原生面板盖住。
- 窗口正文独立滚动，顶部标题和底部操作按钮保持可见。
- 保留 v2.1.0 可拖动、自动贴边并记忆位置的 NPC 悬浮球。

## 安装

在 SillyTavern 的扩展安装界面粘贴仓库地址：

```text
https://github.com/egbsbt123456-cloud/npc-catcher-
```

也可以把本目录中的文件放入第三方扩展目录。

## 文件

```text
manifest.json
index.js
style.css
README.md
```

## 注意

- 不要同时启用 Git 仓库版和酒馆助手 JSON 加载版，否则会重复加载。
- 自定义 API Key 由每位用户自行填写，不应写入 GitHub 仓库。
