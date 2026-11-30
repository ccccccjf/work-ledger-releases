# 个人工作台 · 发布通道（GitHub）

> 本仓库只存放安装包与更新源，不含源码。**只保留最新一个版本**，旧版本不再提供下载。

## 最新版本

| 项 | 值 |
|---|---|
| 版本 | **v0.4.7** |
| build | 202611301754 |
| 发布日期 | 2026-11-30 |
| 安装包 | [`Workbench-0.4.7.dmg`](https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/Workbench-0.4.7.dmg)（约 2 MB） |
| 更新源 | `https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/appcast.xml` |

### 本次更新内容

- 新增自动快照：改数据后每 5 分钟在本地留一份完整副本（两份轮转），
  设置 → 数据管理里能看到快照时间和条目数，一键恢复
- 快照只存在本机，不联网、不上传

---

## 安装

1. 下载上面的 `Workbench-0.4.7.dmg`
2. 打开 dmg，把「个人工作台」拖进「应用程序」
3. 首次打开若提示「无法验证开发者」：右键点应用 → 打开（应用未做 Apple 公证）

## 更新

已装旧版本的不用重新下载：

- 应用内：设置 → 版本与更新 → 检查更新
- 或点左下角的更新按钮

应用会依次尝试 Gitee 与 GitHub 两个源，哪个先通就用哪个下载并校验安装。
