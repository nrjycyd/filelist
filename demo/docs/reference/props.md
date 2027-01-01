---
title: 组件属性
---

# 组件属性

同时注册了 `<FileList>` 和 `<VPFileList>` 两个组件名。

在 Markdown 中可以用短横线写法（如 `page-size`、`deep-search`）；绑定非字符串值时加 `:`（如 `:page-size="50"`）。

## 数据源与显示

:::: field-group

::: field base
@type string
@default ''
@format URL
OpenList 站点地址（如 `https://pan.example.com`）；为空时进入演示模式。
:::

::: field path
@type string
@default '/'
初始目录路径。
:::

::: field sources
@type FileListSource[]
@typeLink #filelistsource
@default []
多根挂载；设置后忽略 `path`。每项结构见下方 [FileListSource](#filelistsource)，用法见[多根挂载](../features/sources)。
:::

::: field expanded
@type boolean
@default false
目录根是否默认展开。
:::

::: field title
@type string
@default ''
工具栏标题；为空时回退到 OpenList 的 `site_title`。
:::

::::

## 权限与密码

:::: field-group

::: field token
@type string
@default ''
可选只读 token；不传则以游客身份请求。**对访客公开**，见[安全与权限](../guide/security)。
:::

::: field password
@type string
@default ''
目录密码，也可以在运行时输入。**对访客公开**，见[安全与权限](../guide/security)。
:::

::: field rememberPassword
@type boolean
@default true
输入密码时是否提供“在此标签页中记住”开关；`false` 时不写入 sessionStorage。
:::

::::

## 列表与搜索

:::: field-group

::: field pageSize
@type number
@default 15
@unit 条
@constraint >= 0
每个文件夹先显示的条数，之后显示“再显示 / 全部显示 / 收起”；`0` 表示全部显示。
:::

::: field deepSearch
@type string
@default 'manual'
@enum 'manual' | 'auto'
`manual`：手动点击触发深度搜索；`auto`：输入关键词即自动深度搜索（适合挂载目录不大的站点）。
:::

::: field deepSearchLimit
@type number
@default 500
@unit 个文件夹
@constraint >= 1
深度搜索每次最多读取的文件夹数，达到上限后可点击“继续”。
:::

::::

## 批量下载 ZIP

:::: field-group

::: field zipWarnSize
@type number
@default 500（触屏 200）
@unit MB
@constraint >= 0
需在内存中打包的浏览器（Firefox、Safari）超过该大小先确认；`0` 不提示。Chrome 和 Edge 流式写入磁盘，不受此限制。
:::

::: field zipMaxSize
@type number
@default 2048（触屏 1024）
@unit MB
@constraint >= 0
需在内存中打包的浏览器超过该大小不打包；`0` 不限制。Chrome 和 Edge 流式写入磁盘，不受此限制。
:::

::::

## 国际化与文案

:::: field-group

::: field locale
@type FileListLocale
@typeLink /reference/i18n
@default 'zh-CN'
@enum 'zh-CN' | 'en-US'
内置文案预设。
:::

::: field labels
@type Partial<FileListLabels>
@typeLink /reference/i18n
在 `locale` 预设基础上按 key 覆盖单条文案，详见[国际化与文案](../reference/i18n)。
:::

::::

## FileListSource

用于 [`sources`](#field-sources) 数组的单条挂载项配置。

:::: field-group

::: field path
@type string
@required
OpenList 路径，可为目录或单个文件。
:::

::: field title
@type string
根节点显示名称；未设置时默认使用路径末段。
:::

::: field password
@type string
该挂载源专属目录密码；未设置时使用组件的 `password` 或运行时输入的密码。
:::

::: field expanded
@type boolean
目录挂载源的初始展开状态；设置后覆盖全局 `expanded`。
:::

::::
