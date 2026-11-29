# 文档贡献

本站使用 **MkDocs** 构建（`readthedocs` 主题），源文件位于 `docs/` 目录，推送到 `master` 分支后由 GitHub Actions 自动部署到 GitHub Pages。本手册早期使用 JetBrains Writerside，旧页面或旧笔记中若仍提到 Writerside，以本页为准。

文档滞后于引擎更新比没有文档更糟糕，因为用户会信任文档。如果您更改了默认值、添加了控制台变量或编译了某个功能，则描述该功能的页面也需要在同一过程中进行更改。


## 仓库布局

| 路径 | 内容 |
|---|---|
| `docs/` | MkDocs 源目录（`docs_dir` 使用默认值） |
| `docs/optimization/` | 本手册全部页面，按章节分文件夹 |
| `docs/img/optimization/` | 图片，页面用相对路径引用 |
| `mkdocs.yml` | 站点配置：导航 `nav`、Markdown 扩展、主题 |
| `docs/requirements.txt` | 构建依赖，CI 与本地预览共用 |
| `hooks.py` | 构建钩子，仅用于填充页脚版权年份 |
| `.github/workflows/deploy_page.yml` | 构建和部署流程 |

`mkdocs.yml` 中的 `nav` 只列出 14 个章节入口，其余页面通过正文中的相对链接进入。新页面不需要注册到 `nav` 即可发布，但必须被父级章节页或相关页面链接，否则读者无法找到它。


## 添加页面

1. 在对应章节目录中创建 Markdown 文件，文件名使用 `Title-Case-With-Hyphens.md`，例如 `docs/optimization/Rendering/My-Feature.md`。

2. 按文件所在位置书写相对链接。MkDocs 按**路径**而不是文件名解析链接，因此不同目录下的同名文件不会冲突，但 `../Rendering/Ray-Tracing.md` 这类路径必须写对。

3. 添加交叉链接：在父级章节页的主题表，以及相关页面的「另请参阅」列表中加入入口。

4. 本地 `mkdocs build` 通过后提交并发起拉取请求。合并到 `master` 后自动部署。


## 写作规范

### 结构

大多数页面遵循相同的结构：

1. `# 标题`
2. 顶部用两三句话概括答案（英文源中的 `<tldr>` 对应这段普通段落）
3. 正文部分
4. 一个 `## 另请参阅` 列表

在篇幅较长的页面上，顶部概括必不可少。通过搜索找到该页面的读者需要在一句话内确认自己是否找到了正确的内容。


### Markdown 扩展与提示块

站点启用了 `admonition`、`mdx_math` 和 `pymdownx.superfences` 扩展。提示块使用标准 admonition 语法：

```text
!!! note
    正文缩进 4 个空格。

!!! warning
    警告内容同样缩进 4 个空格。
```

类型名必须是英文（`note`、`warning`、`tip`、`info`、`danger` 等），写成 `!!! 注意` 不会被识别；正文不缩进则提示块不生效。

Writerside 标签不再使用，迁移旧页面时按下表替换：

| 旧写法 | 现在的写法 |
|---|---|
| `<tldr>` | 顶部普通段落 |
| `<note>` | `!!! note` |
| `<warning>` | `!!! warning` |
| `<procedure>` | 小标题加有序列表 |
| `<code-block lang="...">` | 带语言标记的围栏代码块 |


### 链接、图片与代码

- 站内链接指向 `.md` 源文件，使用正确的相对路径；外部链接使用完整 URL。
- 图片放入 `docs/img/optimization/`，用相对路径引用，例如 GettingStarted 下的页面写作 `../../img/optimization/UE4SolutionFiles.jpg`。
- 代码块使用围栏并标注语言，例如 ```` ```cpp ````、```` ```ini ````、```` ```batch ````。
- 数学公式使用 `mdx_math` 语法，行内 `$...$`，独立公式 `$$...$$`。


### 语气

- 先陈述答案，再解释原因。不要反过来。
- 说明某项功能的成本，而不仅仅是它的功能。
- 如果某项功能默认情况下不可用，请在页面顶部说明，而不是在脚注中。[RTXDI](../Rendering/RTXDI.md) 和[路径追踪](../Rendering/Path-Tracing.md)页面是可遵循的模式。
- 用表格列出可列举的事实，用散文进行解释。不要在表格单元格中编写解释。


### 准确性

在引擎源代码中查找依据。控制台变量名、默认值和帮助文本应对照其定义进行检查，而不是死记硬背。

```text
Engine\Source\Runtime\Renderer\Private\        renderer CVars
Engine\Source\Runtime\Engine\Classes\Engine\Scene.h    post-process settings
Engine\Source\Runtime\Core\Public\Misc\CoreDefines.h   VITE_* compile switches
```

!!! warning
    引擎中的控制台变量帮助文本有时会过时。HBAO+ 在其帮助字符串中将自身描述为仅支持 DX11，但实际上它有一个可用的 D3D12 实现。当源代码和帮助文本不一致时，请以源代码为准，并记录差异。


## 本地预览

安装 MkDocs、`pymdown-extensions` 以及 `docs/requirements.txt` 中的依赖，然后在仓库根目录运行：

```batch
pip install mkdocs pymdown-extensions -r docs/requirements.txt
mkdocs serve
```

打开 `http://127.0.0.1:8000` 即可预览，保存文件后自动刷新。提交前建议再运行一次 `mkdocs build`，重点查看缺失页面、缺失图片和 Markdown 语法警告。


## 构建流水线

`.github/workflows/deploy_page.yml` 在每次推送到 `master` 时运行：使用 `OpenHUTB/actions-mkdocs` 按 `mkdocs.yml` 构建，依赖取自 `docs/requirements.txt`，构建产物通过 `peaceiris/actions-gh-pages` 发布到 GitHub Pages，站点地址为 `https://openhutb.github.io/cpp/`。

构建失败时先看 Build 步骤日志，常见原因是链接或图片指向不存在的路径，以及 Markdown 语法错误。


## 记录引擎变更

如果您的引擎变更影响到以下任何内容，请在同一拉取请求中更新文档：

| 更改 | 待更新页面 |
|---|---|
| 新增或已更改的控制台变量 | 相关功能页面 |
| 新增 `VITE_*` 开关 | [编译时开关](../Performance/Compile-Time-Switches.md) |
| 已更改的引擎默认值 | [引擎默认值](../Performance/Engine-Defaults.md) |
| 新增或已更新的插件 | [已捆绑的插件](../Plugins/Bundled-Plugins.md) |
| 新增工具或脚本 | [工具与自动化](../Tools/Tools.md) |
| 默认版本中不再提供的功能 | 该功能的页面，以及[光线追踪](../Rendering/Ray-Tracing.md)（如适用） |


## 另请参阅

- [贡献指南](Contributing.md)
- [编码规范](Coding-Guidelines.md)
- [提交约定](Commit-Conventions.md)
