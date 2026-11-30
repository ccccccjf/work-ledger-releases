# 个人工作台 · 发布通道（GitHub）

> 本仓库只存放安装包与更新源，不含源码。**只保留最新一个版本**，旧版本不再提供下载。

## 最新版本

| 项 | 值 |
|---|---|
| 版本 | **v0.3.1** |
| build | 202611301617 |
| 发布日期 | 2026-11-30 |
| 安装包 | [`Workbench-0.3.1.dmg`](https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/Workbench-0.3.1.dmg)（约 2 MB） |
| 更新源 | `https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/appcast.xml` |

### 本次更新内容

- 修复「改了界面看不到效果」的根因：WKWebView 缓存了旧的 CSS/JS，之前 0.3.0 的侧栏菜单改动
  其实已经进包，但被缓存挡住；现在资源地址带版本号，并显式禁用缓存
- 邮件列表底部「加载更早的邮件」改为居中的文字按钮，去掉外边框

---

## 安装

1. 下载上面的 `Workbench-0.3.1.dmg`
2. 打开 dmg，把「个人工作台」拖进「应用程序」
3. 首次打开若提示「无法验证开发者」：右键点应用 → 打开（应用未做 Apple 公证）

## 更新

已装旧版本的不用重新下载：

- 应用内：设置 → 版本与更新 → 检查更新
- 或点左下角的更新按钮

应用会依次尝试 Gitee 与 GitHub 两个源，哪个先通就用哪个下载并校验安装。
