<p align="center">
  <img src="assets/folio-chibi.png" width="96" alt="Folio 的读书少女">
</p>
<h1 align="center">Folio</h1>
<p align="center"><strong>在 Windows 上读外刊、原著与 PDF</strong></p>
<p align="center">从一页英文开始，随手查词、对照译文，把值得重读的句子留在笔记里。</p>
<p align="center">
  <a href="https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-x64-Lite.exe"><strong>推荐轻量版 · 445 MB</strong></a>　 · 　<a href="https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-x64.exe"><strong>完整版 · 1.77 GB</strong></a>　 · 　
  <a href="#下载与安装">其他版本</a>　 · 　
  <a href="#界面一览">界面一览</a>　 · 　
  <a href="#更新日志">更新日志</a>
</p>

<a href="assets/0.20.0/01-home.png"><img src="assets/0.20.0/01-home.png" alt="Folio 浅色书架，显示上次阅读、学习任务和近 28 天的阅读记录" width="100%"></a>

<p align="center"><sub>Folio 0.20.1　 · 　Windows x64 / ARM64　 · 　0.20.0 截图中的书架分组和阅读时长使用演示数据</sub></p>

## 下载与安装

**日常阅读推荐轻量版。** 两版均内置 Bergamot 和 OPUS-MT，可离线阅读、查词、翻译、朗读和复习。完整版额外提供混元 1.8B，适合离线安装。两版都可按需部署混元 7B，约 5.15 GB。

| Windows 设备 | 版本 | 安装包 | 免安装版 |
| :--- | :--- | :--- | :--- |
| Intel / AMD · x64 | **轻量版** | [EXE · 445 MB](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-x64-Lite.exe) | [下载 ZIP](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Portable-0.20.1-x64-Lite.zip) |
| Intel / AMD · x64 | 完整版 | [EXE · 1.77 GB](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-x64.exe) | [下载 ZIP](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Portable-0.20.1-x64.zip) |
| Windows on Arm · ARM64 | **轻量版** | [EXE · 439 MB](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-arm64-Lite.exe) | [下载 ZIP](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Portable-0.20.1-arm64-Lite.zip) |
| Windows on Arm · ARM64 | 完整版 | [EXE · 1.77 GB](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Setup-0.20.1-arm64.exe) | [下载 ZIP](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/Folio-Portable-0.20.1-arm64.zip) |

不确定架构时，在 Windows 设置中搜索「系统类型」。免安装版请完整解压至新文件夹，再运行 `Folio.exe`。

> **从 0.20.0 轻量版升级**　旧版共用完整版更新入口。请退出托盘中的 Folio，手动运行一次上表的轻量版安装程序。以后会沿用轻量版更新通道。文件名含 FullUpdate 的包仅供已有模型的完整版自动更新使用，请勿用它首次安装。

从 0.20.1 起，安装版会沿用当前版本类型和处理器架构。完整版自动升级时，如已具备可用的混元 1.8B，会先校验并保留模型，再下载不含模型的更新包。

[全部发布文件](https://github.com/huwei040614/folio-releases/releases/tag/v0.20.1)　 · 　[SHA-256 校验清单](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/SHA256SUMS.txt)　 · 　[历史版本](https://github.com/huwei040614/folio-releases/releases)

### 在轻量版中启用混元

首次启动不会自动下载大模型。需要混元时，打开 **设置 → 翻译模型**。

1. 在「本地部署」选择混元 1.8B，点击「一键部署并使用」。首次下载约 1.35 GB。已有可用模型时，直接选择「使用本地」。
2. 部署完成后，点击「本机试跑」检查译文和速度。此后可以离线使用。
3. 只想提前下载时，打开「模型管理」。这里可以查看空间、选择下载源、暂停续传或导入指定版本的 GGUF 文件，当前翻译选择保持不变。

<details>
<summary><strong>从完整版切换，或手动安装已有的 1.8B 模型</strong></summary>

**覆盖安装前**，先在「设置 → 通用设置 → 本地存储」点击「打开文件夹」，找到 Folio 的数据目录。完整版随附的模型位于程序安装目录下的 `resources\translation-assets\`，覆盖安装会替换这个目录。

1. 从上述安装目录复制 `Hy-MT3-1.8B-Q4_K_M.gguf`，或在能联网的设备上[下载指定版本的模型](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF/resolve/02969629feae5b30a9c084179517a5de188f8862/Hy-MT3-1.8B-Q4_K_M.gguf)。
2. 在数据目录下创建以下文件夹，按原文件名放入模型。已有相同模型时无需再次复制。

~~~text
models/
└── Hy-MT3-1.8B/
    └── Hy-MT3-1.8B-Q4_K_M.gguf
~~~

3. 从系统托盘退出 Folio。如需切换版本，此时再安装轻量版。重新打开软件，在「设置 → 翻译模型」中选择「混元 1.8B」。

手动复制时可用 PowerShell 的 `Get-FileHash` 核对模型文件的 SHA-256。

~~~text
bae6e591103654ff43ef0de7d1492f6e6df1f955505f6bb2cc52e86fc399a942
~~~

</details>

<details>
<summary><strong>升级、离线词库与兼容性说明</strong></summary>

- **升级**　可在「设置 → 通用设置 → 软件更新」检查更新。手动升级前建议导出整库备份，从系统托盘退出 Folio，再运行安装包。
- **离线词库**　基础词典随应用提供。可在「查词 → 词库下载」扩展词库，或下载 [WordNet](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/wn.foliolex) 和 [Wiktionary](https://github.com/huwei040614/folio-releases/releases/download/v0.20.1/wiki.foliolex) 后在词库面板导入，无需解压。
- **ARM64**　混元本地推理组件依赖 Windows 的 x64 兼容支持，显卡加速取决于设备与驱动。
- **文件校验**　安装程序未进行 Windows 代码签名，系统可能提示未知发布者。请使用对应版本的 SHA-256 校验文件核对下载内容。应用更新清单已单独签名。

</details>

## 界面一览

### 从书架挑一本书

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/02-shelf.png"><img src="assets/0.20.0/02-shelf.png" alt="拖放整理" width="100%"></a>
      <br><strong>拖放整理</strong><br>拖到封面中央松手即可成格，拖到边缘或间隙可以换位。
    </td>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/03-gallery.png"><img src="assets/0.20.0/03-gallery.png" alt="悬浮书架格" width="100%"></a>
      <br><strong>悬浮书架格</strong><br>滚轮切换封面，点击中间的一本开始阅读。拖到周围空白处即可移出。
    </td>
  </tr>
</table>

### 原文与译文，逐段对照

<a href="assets/0.20.0/08-walden.png"><img src="assets/0.20.0/08-walden.png" alt="《瓦尔登湖》双语阅读界面，英文原文下方按段落显示中文译文" width="100%"></a>

遇到长句时，可以留在原文位置对照译文，或进入逐句精读。查过的词和写下的笔记都能回到原文复习。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/04-night.png"><img src="assets/0.20.0/04-night.png" alt="夜间书架" width="100%"></a>
      <br><strong>夜间书架</strong><br>点击侧栏的日夜开关，书架和侧栏随之切换配色。
    </td>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/05-preferences.png"><img src="assets/0.20.0/05-preferences.png" alt="阅读偏好" width="100%"></a>
      <br><strong>阅读偏好</strong><br>选择滚动或翻页，自定义纸张、字号、行距和阅读痕迹。
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/06-translation.png"><img src="assets/0.20.0/06-translation.png" alt="翻译模型" width="100%"></a>
      <br><strong>翻译模型</strong><br>选择内置翻译、混元本地部署或自配 AI 服务，还能用例句对比翻译效果。
    </td>
    <td width="50%" valign="top">
      <a href="assets/0.20.0/07-backup.png"><img src="assets/0.20.0/07-backup.png" alt="书库备份" width="100%"></a>
      <br><strong>书库备份</strong><br>整库迁移时保留原文件与阅读记录，也可以单独导出学习资料。
    </td>
  </tr>
</table>

## 更新日志

### [0.20.1](https://github.com/huwei040614/folio-releases/releases/tag/v0.20.1)　模型管理与分版更新

- 在「设置 → 翻译模型 → 模型管理」查看本机模型、模型占用和可用空间。支持切换下载源、暂停续传、查看下载速度与剩余时间。
- 在管理页下载不会改变当前翻译选择。想直接启用混元，请在「本地部署」中选择模型，点击「一键部署并使用」。
- 支持导入指定版本的混元 1.8B 和 7B Q4_K_M 文件、校验 SHA-256、打开模型目录。独立部署的非当前模型可经确认移到回收站。

- 轻量版和完整版分开检查更新，分别校验 Windows 架构、版本类型、签名与安装包完整性。
- 从本版起，已安装的完整版自动更新时会先校验并保留已有的 1.8B 模型，再下载不含权重的更新包。独立部署的模型保存在数据目录。
- 修复快速切换阅读工具时的正文重影，优化从书架与书架格打开书籍的过渡。

### [0.20.0](https://github.com/huwei040614/folio-releases/releases/tag/v0.20.0)　阅读回看与闪卡

- **重读时找回译文**　PDF 原版和重排共用查询结果。原版译文贴近对应段落，历史记录可以筛选和保留。精读侧栏支持调宽与收起。
- **从原句制卡**　在阅读中选词或选句即可选择卡包。生词本支持批量制卡，句子卡翻面生成的译文可以继续编辑。
- **找回刚才读到的地方**　拖动进度条可以预览，松手跳转，按 Esc 取消。大幅跳转后，点击空心圆回到原位置。
- **阅读日历与书库**　近 28 天阅读记录可切换山水和书脊视图。点击侧栏的读书少女，让她乘船看山。桌面版可在「通用设置」查看和更改数据位置。

### [0.19.1](https://github.com/huwei040614/folio-releases/releases/tag/v0.19.1)　自由书架与阅读概览

- **整理书架**　拖动时，沿途书籍会让位。看到「松开成格」或「松开加入」即可放下，无需等待。书架格可以改名、整体移动或右键解散。
- **继续阅读**　最近读过的书或所在书架格会临时排到最前。换书后，之前那本回到手动安排的位置。格内有 5 本及以上时支持首尾循环浏览。
- **阅读记录**　首页展示今天的阅读时长和近 28 天的阅读情况。切到后台或连续 5 分钟没有操作时暂停计时。
- **界面与动效**　新增读书少女和日夜切换，优化网格与列表切换，修复从翻译模型返回设置时的闪白。PDF 原版翻页和缩放选项直接可见。
- **整库备份**　新增手动顺序、最近阅读置顶状态与每日阅读时长。同一天的时长合并时保留较大值，避免重复计算。

### 此前版本

| 版本 | 更新主题 | 主要变化 |
| :--- | :--- | :--- |
| [0.19.0](https://github.com/huwei040614/folio-releases/releases/tag/v0.19.0) | **本地翻译与 GPU 加速** | 随包提供混元 Hy-MT3 1.8B，可选 7B。支持 Vulkan 加速、CPU 推理、本机试跑和例句对比。 |
| [0.18.5](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.5) | **逐段阅读与复习入口** | 逐段浏览可按书切换，PDF 重排支持按屏翻页。生词本与 Anki 可分别复习，书架和阅读页共用阅读偏好。 |
| [0.18.4](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.4) | **试卷写作与翻译** | 分开保存写作和翻译草稿，保留 172 份离线非听力真题。复习时可放大查看和翻面。 |
| [0.18.3](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.3) | **专注阅读与练习续写** | 改进专注阅读和书签，听写、回译支持保留草稿。返回试卷可以从之前的位置继续答题。 |
| [0.18.2](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.2) | **Windows 双架构** | 增加 Windows ARM64 版本，按架构提供安装和免安装包。升级时校验签名更新清单。 |
| [0.18.1](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.1) | **新手引导** | 加入从书架开始的 28 步交互引导，按章节练习阅读、查词、提问与逐句精读。 |
| [0.18.0](https://github.com/huwei040614/folio-releases/releases/tag/v0.18.0) | **上下文查词与离线词库** | 查词时保留原文语境，同一生词可以追加多条例句。支持扩展 WordNet、Wiktionary 离线词库和导入 MDX 词典。 |

---

<p align="center"><a href="https://github.com/huwei040614/folio-releases/releases/latest">获取最新版本</a>　 · 　<a href="#readme">回到顶部 ↑</a></p>
