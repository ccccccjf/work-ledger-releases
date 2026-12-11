# 个人工作台 · 发布通道（GitHub）

> 本仓库只存放安装包与更新源，不含源码。**只保留最新一个版本**，旧版本不再提供下载。

## 最新版本

| 项 | 值 |
|---|---|
| 版本 | **v0.4.41** |
| build | 202612111426 |
| 发布日期 | 2026-12-11 |
| 安装包 | [`Workbench-0.4.41.dmg`](https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/Workbench-0.4.41.dmg)（约 2 MB） |
| 更新源 | `https://raw.githubusercontent.com/ccccccjf/work-ledger-releases/main/appcast.xml` |

### 本次更新内容

- 安装包内的示例文案、分类兜底关键词也改成通用占位（如「产品 A」「某客户」「某集团某分公司」），
  代码和示例里不再出现具体产品名、客户名；分类判断逻辑不变，仍以目录和模型结果为准
- 与此配套的检查脚本也覆盖源码：打包前扫一遍 assets 下的 js/html，命中业务名称同样中止发布

---

## 安装

1. 下载上面的 `Workbench-0.4.41.dmg`
2. 打开 dmg，把「个人工作台」拖进「应用程序」
3. 首次打开若提示「无法验证开发者」：右键点应用 → 打开（应用未做 Apple 公证）

## 更新

已装旧版本的不用重新下载：

- 应用内：设置 → 版本与更新 → 检查更新
- 或点左下角的更新按钮

应用会依次尝试 Gitee 与 GitHub 两个源，哪个先通就用哪个下载并校验安装。
