---
title: Component props
---

# Component props

The component is registered as both `<FileList>` and `<VPFileList>`.

In Markdown, props can be written in kebab-case, such as `page-size` or `deep-search`; prefix non-string values with `:`, as in `:page-size="50"`.

## Sources and display

:::: field-group

::: field base
@type string
@default ''
@format URL
OpenList address (such as `https://pan.example.com`). Empty: built-in demo data.
:::

::: field path
@type string
@default '/'
Initial folder path to list.
:::

::: field sources
@type FileListSource[]
@typeLink #filelistsource
@default []
Mount several folders or files as roots; `path` is then ignored. See [FileListSource](#filelistsource) below and [Several roots](../features/sources).
:::

::: field expanded
@type boolean
@default false
Open the root folders initially.
:::

::: field title
@type string
@default ''
Toolbar title. Falls back to OpenList's `site_title`.
:::

::::

## Access and passwords

:::: field-group

::: field token
@type string
@default ''
Optional read-only token; guest access when omitted. **Public to readers**, see [Security](../guide/security).
:::

::: field password
@type string
@default ''
Folder password; readers can also type it at runtime. **Public to readers**, see [Security](../guide/security).
:::

::: field rememberPassword
@type boolean
@default true
Offer “remember in this tab” when a password is typed; `false` never writes to sessionStorage.
:::

::::

## Paging and search

:::: field-group

::: field pageSize
@type number
@default 15
@unit rows
@constraint >= 0
Rows shown per folder before “show more / show all / show less”; `0` shows everything.
:::

::: field deepSearch
@type string
@default 'manual'
@enum 'manual' | 'auto'
`manual`: click to start deep search; `auto`: typing a keyword starts deep search at once (for small mounts).
:::

::: field deepSearchLimit
@type number
@default 500
@unit folders
@constraint >= 1
Folders deep search reads per run before offering “continue”.
:::

::::

## Batch download (ZIP)

:::: field-group

::: field zipWarnSize
@type number
@default 500 (200 on touch devices)
@unit MB
@constraint >= 0
Browsers that zip in memory (Firefox, Safari) ask first above this size; `0` never asks. Chrome and Edge stream to disk and skip this check.
:::

::: field zipMaxSize
@type number
@default 2048 (1024 on touch devices)
@unit MB
@constraint >= 0
Above this size, browsers that zip in memory refuse to zip; `0` means no limit. Chrome and Edge stream to disk and skip this check.
:::

::::

## Locale and labels

:::: field-group

::: field locale
@type FileListLocale
@typeLink /en/reference/i18n
@default 'zh-CN'
@enum 'zh-CN' | 'en-US'
Built-in label preset.
:::

::: field labels
@type Partial<FileListLabels>
@typeLink /en/reference/i18n
Per-key label overrides on top of `locale`. See [Locale and labels](../reference/i18n).
:::

::::

## FileListSource

Entry shape for items in the [`sources`](#field-sources) array.

:::: field-group

::: field path
@type string
@required
OpenList path, either a folder or a single file.
:::

::: field title
@type string
Root label. Defaults to the last path segment.
:::

::: field password
@type string
Per-source folder password. Falls back to the component's `password` or runtime input.
:::

::: field expanded
@type boolean
Initial expanded state for a directory source. Overrides the global `expanded` prop.
:::

::::
