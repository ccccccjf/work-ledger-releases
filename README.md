# 个人工作台 · 发布通道（GitHub）

> 本仓库只存放安装包与更新源，不含源码。**只保留最新一个版本**，旧版本不再提供下载。

## 最新版本

| 项 | 值 |
|---|---|
| 版本 | **v0.4.31** |
| build | 202612021321 |
| 发布日期 | 2026-12-02 |
| 安装包 | [`Workbench-0.4.31.dmg`](https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/Workbench-0.4.31.dmg)（约 2 MB） |
| 更新源 | `https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/appcast.xml` |

### 本次更新内容

- 对比窗口改成真正跟着主窗口走：宽 92vw、高 90vh（宽最大 1560），主窗口放大它就跟着变大，
  缩小也跟着缩；依旧不随文件摘要长短变化
- 左列宽度、预览高度也按窗口比例给（预览取 40vh），大窗口下预览看得更清楚

---

## 安装

1. 下载上面的 `Workbench-0.4.31.dmg`
2. 打开 dmg，把「个人工作台」拖进「应用程序」
3. 首次打开若提示「无法验证开发者」：右键点应用 → 打开（应用未做 Apple 公证）

## 更新

已装旧版本的不用重新下载：

- 应用内：设置 → 版本与更新 → 检查更新
- 或点左下角的更新按钮

应用会依次尝试 Gitee 与 GitHub 两个源，哪个先通就用哪个下载并校验安装。
