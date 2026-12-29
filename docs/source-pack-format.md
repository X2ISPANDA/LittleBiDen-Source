# 源包规范（Source Pack v1）

> 适用软件：小壁登（LittleBiDen）v0.1.0（`schema_version: 1`）
> 配套 JSON Schema：[`schema/source-pack.schema.json`](../schema/source-pack.schema.json)（JSON Schema 2020-12）
> 软件主仓库：[`X2ISPANDA/LittleBiDen`](https://github.com/X2ISPANDA/LittleBiDen)（总览与设计见其 `docs/功能文档与新项目结构大纲.md` 第 7.6 节）

小壁登把"有哪些壁纸源"做成一份可订阅的数据文件——**源包**（`pack.json`）。软件本体不再内置写死的源列表，任何人都可以编写源包、托管到 GitHub 仓库 / GitHub Pages / Gist 或任意 HTTPS 静态空间，再在软件里订阅；官方默认订阅同样是一份源包。

源包只被当作**不可信数据**解析：软件不会执行源包里的任何代码，只按字段读取文本与 URL、发起 HTTP(S) 请求；整包与每个字段都有大小、条目数与长度上限；坏条目被跳过并列入校验结果，不影响其余合法条目；整包无法解析时整体拒绝并给出原因。

---

## 1. 快速开始

### 1.1 最小模板（可直接复制）

把下面内容保存为 `pack.json`（UTF-8，无 BOM），即是一份合法源包：

```json
{
  "schema_version": 1,
  "id": "my-sources",
  "name": "我的壁纸源",
  "version": "2026.12.29",
  "sources": [
    {
      "id": "picsum",
      "name": "Picsum Photos",
      "url": "https://picsum.photos/1920/1080",
      "method": "direct",
      "group": "风景"
    }
  ]
}
```

- `schema_version` 固定为 `1`；`id`、`name`、`version`、`sources` 为必填。
- 每次修改内容（增删源、改 URL 等）时请同时修改 `version`（例如改成当天日期 `YYYY.MM.DD` 或递增语义化版本），订阅者刷新后才会看到"有更新"提示。
- 仓库里的 [`examples/pack.json`](https://github.com/X2ISPANDA/LittleBiDen/blob/main/examples/pack.json) 是一份写好的示例源包（含 `direct` 与 `json` 两种源），可直接在软件"主页 → 导入源包…"里选中导入，或在设置页用其 raw 地址订阅。

### 1.2 完整示例

覆盖 `direct`、`json` 两种解析方式，以及 `group`、`tags`、`nsfw`、`description` 等可选字段：

```json
{
  "schema_version": 1,
  "id": "official-landscape",
  "name": "自然风光",
  "version": "2026.12.1",
  "description": "自然风景类壁纸源合集",
  "homepage": "https://github.com/X2ISPANDA/LittleBiDen-Source",
  "license": "CC0-1.0",
  "updated_at": "2026-12-29",
  "sources": [
    {
      "id": "picsum",
      "name": "Picsum Photos",
      "url": "https://picsum.photos/1920/1080",
      "method": "direct",
      "group": "风景",
      "tags": ["风景", "摄影"],
      "nsfw": false,
      "description": "随机摄影图片"
    },
    {
      "id": "wallhaven-nature",
      "name": "Wallhaven · Nature",
      "url": "https://wallhaven.cc/api/v1/search?q=nature&categories=110&purity=100&sorting=random",
      "method": "json",
      "json_path": "data.0.path",
      "group": "风景",
      "tags": ["风景"],
      "nsfw": false
    },
    {
      "id": "nekos-best-neko",
      "name": "Nekos.best · neko",
      "url": "https://nekos.best/api/v2/neko",
      "method": "json",
      "json_path": "results.0.url",
      "group": "二次元",
      "tags": ["二次元"],
      "nsfw": false
    }
  ]
}
```

**NSFW 源示例**（`nsfw: true` 的源默认隐藏，需在"设置 → 壁纸源订阅"或主页源区的提示条中打开"显示 NSFW 源"后才出现在主页列表，并在列表行上带 `NSFW` 标识；本地自定义源可在添加/编辑对话框或右键菜单中标记为 NSFW）：

```json
{
  "id": "example-nsfw",
  "name": "示例图源（NSFW）",
  "url": "https://example.com/api/random",
  "method": "json",
  "json_path": "data.0.url",
  "group": "二次元",
  "tags": ["二次元"],
  "nsfw": true,
  "description": "标记为 NSFW 的源：默认隐藏"
}
```

> 示例中的第三方地址仅用于说明格式，可用性由对应站点决定。

### 1.3 在软件里订阅

1. 打开"设置 → 壁纸源订阅"（空列表的主页也提供"一键订阅官方源"入口）。
2. 在"订阅地址"粘贴 **源包 raw 地址** 或 **GitHub 仓库地址**，点击"添加订阅"。
3. 软件归一化地址、拉取并校验；成功后提示"已添加订阅：<包名>（<N> 个源）"，主页随即出现该源包提供的源。
4. 之后可在订阅卡片上"刷新"（重新拉取并比对版本）、"查看源"（只读浏览包内全部条目）、"查看校验结果（N）"（若有被跳过的条目）、"删除"（仅移除本地缓存，不影响源包本身）。

---

## 2. 订阅地址约定

### 2.1 支持的地址形式

| 输入 | 归一化后的拉取地址 | 说明 |
| --- | --- | --- |
| `https://raw.githubusercontent.com/<owner>/<repo>/<ref>/pack.json` | 原样（主机名小写、去掉 `#fragment`） | 路径至少 3 段，否则"订阅地址格式无效" |
| `https://github.com/<owner>/<repo>`（可带 `.git` 后缀或结尾 `/`） | `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/pack.json` | 仓库地址约定：取默认分支最新提交的 `pack.json` |
| `https://github.com/<owner>/<repo>/blob/<ref>/<path>` | `https://raw.githubusercontent.com/<owner>/<repo>/<ref>/<path>` | GitHub 文件页地址，直接转换为对应 raw 地址 |
| `https://github.com/<owner>/<repo>/...`（其他页面，如 `/tree/...`） | — | 拒绝："无法转换为 raw 地址，请改用 raw 地址" |
| GitHub Pages / Gist / 任意 HTTPS 静态地址 | 原样（路径不能为空） | 例如 `https://<user>.github.io/<repo>/pack.json`、`https://gist.githubusercontent.com/.../raw/pack.json` |
| `http://localhost:8000/pack.json`、`http://127.0.0.1:...`、`http://192.168.x.x/...` | 原样 | 仅用于本地开发 / 局域网调试（见 2.2） |
| 其他 `http://` 地址或非 http(s) 协议 | — | 拒绝："订阅地址必须使用 HTTPS" |
| 空、无法解析或没有主机名 | — | 拒绝："订阅地址不能为空" / "订阅地址格式无效" |

> 仓库地址归一化使用的是 `HEAD` 而非写死的 `main`：仓库默认分支无论叫 `main` 还是 `master`，都指向默认分支的最新提交，不需要修改订阅地址。

### 2.2 协议与本地调试

- 正式订阅地址只接受 `https://`。
- `http://` 仅当主机名为 `localhost`、`localhost.localdomain`、回环地址（`127.0.0.0/8`、`::1`）或私有网段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、私有 IPv6 的 `fc00::/7` 等）时允许，用于本地静态服务器或局域网调试；其余 `http://` 一律提示"订阅地址必须使用 HTTPS"。
- 推荐托管在 GitHub 时始终填写 `https://` 地址。

### 2.3 拉取、缓存与刷新

- 订阅成功后，源包内容与校验结果缓存到本地；**离线或网络失败时继续使用上次成功缓存的源**。
- 刷新时若服务端返回过 `ETag`，软件带 `If-None-Match` 条件请求；服务端回 `304 Not Modified` 时跳过下载，直接保留缓存与各源的启用状态。
- 刷新后无论是否 304，都会保留本地各源的启用/停用状态（按源 `id` 对应）。
- 版本是否有更新以包内 `version` 字段是否变化为准：
  - 版本变化：订阅卡片显示"有更新"，提示"订阅发现新版本：<包名>（旧版本 → 新版本）"。
  - 版本未变但条目有增删：源列表照常更新，提示"新增 X 条，移除 Y 条"，不标记"有更新"。
  - 条目有增删但版本未变时不会提示新版本，因此**改内容请同时改 `version`**。
- 刷新失败时保留旧缓存，订阅卡片显示"刷新失败：<原因>"。
- 订阅是只读的：订阅源不能在主页编辑或删除，也不能导出（可先在主页"复制为我的源"再修改）。
- 删除订阅只移除本地缓存，不影响源包本身，且不会自动恢复。

---

## 3. 包结构

源包是一个 JSON 对象，顶层字段如下。**未列出的字段会被忽略**（不报错，便于以后向后兼容扩展）；字段类型必须与表中一致，否则整包按"字段格式不正确"拒绝（条目内字段类型错误则只跳过该条目）。

### 3.1 包级字段

| 字段 | 类型 | 必填 | 限制 | 说明 |
| --- | --- | --- | --- | --- |
| `schema_version` | 整数 | 是 | 必须为 `1` | 规范版本；不是整数 → `pack_bad_field`，不是 `1` → `pack_version_unsupported`（请升级软件） |
| `id` | 字符串 | 是 | 2–64 字符，仅小写字母、数字、`-`、`_`（`^[a-z0-9_-]{2,64}$`） | 包的唯一标识；订阅以此去重 |
| `name` | 字符串 | 是 | 1–80 字符 | 显示名 |
| `version` | 字符串 | 是 | 1–40 字符 | 版本字符串，建议日期式（`2026.12.29`）或语义化版本（`1.1.0`） |
| `description` | 字符串 | 否 | ≤ 500 字符 | 包描述 |
| `homepage` | 字符串 | 否 | ≤ 300 字节，且必须是带主机名的 `http://` 或 `https://` 地址 | 包主页（仓库地址、发布页等） |
| `license` | 字符串 | 否 | ≤ 40 字符 | 许可证标识，例如 `CC0-1.0`；留空时导出默认写 `CC0-1.0` |
| `updated_at` | 字符串 | 否 | ≤ 40 字符 | 更新日期，建议 `YYYY-MM-DD`（导出时自动写当天日期） |
| `sources` | 数组 | 是 | 1–500 个条目 | 壁纸源列表，见 3.2 |

### 3.2 源条目字段（`sources[]`）

| 字段 | 类型 | 必填 | 限制 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | 字符串 | 是 | 1–64 字符，仅小写字母、数字、`-`、`_`（`^[a-z0-9_-]{1,64}$`）；**包内唯一** | 与包 `id` 共同构成源标识；刷新时用它保留本地启用状态；重复时保留第一条，后续重复条目被跳过 |
| `name` | 字符串 | 是 | 1–80 字符 | 显示名 |
| `url` | 字符串 | 是 | ≤ 2048 字节，且必须是带主机名的 `http://` 或 `https://` 地址 | 源地址：`direct` 时指向图片（或含图片的页面），`json` 时指向返回 JSON 的 API |
| `method` | 字符串 | 是 | `direct` 或 `json`（不区分大小写，自动去空白并转小写） | 解析方式，见 3.4 |
| `json_path` | 字符串 | `method` 为 `json` 时必填 | ≤ 300 字符 | 点分路径；`method` 为 `direct` 时忽略（即使写了也不会生效） |
| `group` | 字符串 | 否 | ≤ 40 字符 | 分组名；缺省或空串时为 `Default` |
| `tags` | 字符串数组 | 否 | 最多 10 个，每个 ≤ 40 字符 | 标签，便于检索；空字符串项会被忽略 |
| `nsfw` | 布尔 | 否 | 默认 `false` | 为 `true` 时默认在列表隐藏，需开启"显示 NSFW 源"后才显示；本地自定义源可在添加/编辑时勾选"标记为 NSFW" |
| `description` | 字符串 | 否 | ≤ 200 字符 | 源说明 |

> 不写 `enabled` 字段：源的启用/停用是本地状态，不属于源包。导出时也不会写出 `enabled`。

### 3.3 字符串与计数规则

- 所有字符串先去除首尾空白（trim）再校验与保存。
- 名称、版本、描述、分组、标签、`json_path` 的长度按 **Unicode 字符（码点）** 计；`url` 与 `homepage` 的长度上限按 **字节** 计（UTF-8）。
- `id` 只能包含小写 ASCII 字母 `a-z`、数字 `0-9`、连字符 `-` 和下划线 `_`。
- JSON 文件本身必须是 UTF-8 编码的合法 JSON（不支持注释、尾随逗号；字符串内的 `\n` 等转义按标准 JSON 规则）。

### 3.4 两种解析方式

**`direct`** —— `url` 直接返回一张图片：

- 软件 GET `url`（跟随重定向），校验响应是已知图片格式（PNG / JPEG / GIF / WebP / BMP 等）后下载；响应不是图片时提示"响应不是图片"。
- 如果 `url` 返回的是 HTML 页面，软件会尝试提取页面中第一张可用的 `<img>` 的 `src` 并解析为绝对地址；提取不到则提示"页面上没有可用图片"。

**`json`** —— `url` 返回 JSON，图片地址在 JSON 中的某个字段里：

- 软件 GET `url`，按 `json_path` 取一个字符串值，它必须是 `http://` 或 `https://` 地址，随后再下载该图片（下载地址必须直接返回图片，"响应不是图片"表示返回的是网页或其它内容）。
- `json_path` 是以 `.` 分隔的点分路径：字符串段表示对象键，纯数字段表示数组下标（从 `0` 开始）。
  - 例：`message` → `{"message": "https://..."}` 的 `message` 字段；
  - 例：`data.0.path` → `{"data": [{"path": "https://..."}]}`；
  - 例：`results.0.url` → `{"results": [{"url": "https://..."}]}`。
- 常见错误（会以提示形式显示在"测试"结果或"获取壁纸失败"中）：
  - "JSON 路径为空"、"JSON 路径未找到：<路径>"；
  - "JSON 路径"<路径>"的类型不匹配（遇到 <类型>）"（取到的不是字符串）；
  - "JSON 路径取到的不是 http/https 地址：<路径>"；
  - "JSON 解析失败"（接口返回内容不是 JSON）。

> 提示：`json_path` 不支持通配符、过滤器或负数下标（如 `data[*].url`、`data.-1.url`、`$..url` 均不是合法路径语法）；接口返回数组时请用具体下标，例如 `data.0.url`。

---

## 4. 校验与容错

校验分两个层级：

| 层级 | 触发条件 | 结果 |
| --- | --- | --- |
| **整包拒绝** | 整包超过 1 MiB、不是合法 JSON 对象、缺少 `schema_version` 或必填字段、`schema_version` 不是 `1`、包级字段格式错误、`sources` 不是非空数组或超过 500 条、所有条目都无效 | 订阅/加载失败，整体不导入；校验结果中仍尽量列出被跳过条目的原因 |
| **单条跳过** | 某一条源缺少必填字段、`id` 非法、URL 非法或过长、`method` 未知、`json` 方式缺少 `json_path`、字段超长、`tags` 过多、条目不是对象或字段类型错误、`id` 与前面条目重复（保留第一条） | 跳过该条并记入**校验警告**，其余合法条目照常导入 |

- 通配上限：整包 **1 MiB（1,048,576 字节）**、最多 **500** 条源。

### 4.1 整包错误（订阅失败原因）

| 错误码 | 软件显示（简体中文） | 原因与修正 |
| --- | --- | --- |
| `pack_too_large` | 源包过大（上限 1048576 字节） | 精简描述/条目，或拆分为多个源包 |
| `pack_invalid_json` | 源包不是有效的 JSON | 检查引号、逗号、注释、尾随逗号；顶层必须是对象 `{...}` |
| `pack_missing_field` | 源包缺少必填字段"<字段>" | 补上 `schema_version`、`id`、`name`、`version` 或 `sources` |
| `pack_bad_field` | 源包字段"<字段>"格式不正确 | 字段类型或取值不合规（如 `id` 含大写字母或过短、`name`/`version` 为空或超长、`homepage` 不是 http(s) 地址、`sources` 不是数组、可选字段类型不是字符串） |
| `pack_version_unsupported` | 不支持的源包版本：<值> | 当前软件只支持 `schema_version: 1`；若源包使用了更高版本，请升级小壁登 |
| `pack_no_sources` | 源包中没有任何源 | `sources` 是空数组 `[]`，至少提供 1 条 |
| `pack_too_many_sources` | 源包中的源过多（上限 500 条） | 拆分源包或删减条目 |
| `pack_no_valid_sources` | 源包中没有合法的源 | 所有条目都被跳过；点开"查看校验结果"逐条修正 |

### 4.2 单条跳过（校验警告，不影响其它条目）

条目序号从 1 起（就是 `sources` 数组中的第几项）；`{id}` 为该条的 `id`（没有 `id` 时为空）。

| 错误码 | 软件显示（简体中文） | 说明 |
| --- | --- | --- |
| `src_missing_id` | 第 N 条源缺少 id | 补上 `id` |
| `src_bad_id` | 第 N 条源（id）的 id 无效 | 仅小写字母、数字、`-`、`_`，1–64 字符 |
| `src_missing_name` | 第 N 条源（id）缺少名称 | 补上 `name`（不能为空白） |
| `src_name_too_long` | 第 N 条源（id）的名称过长 | ≤ 80 字符 |
| `src_missing_url` | 第 N 条源（id）缺少 URL | 补上 `url` |
| `src_bad_url` | 第 N 条源（id）的 URL 无效（必须是 http/https 地址） | 需为带主机名的 `http://` 或 `https://` 地址 |
| `src_url_too_long` | 第 N 条源（id）的 URL 过长 | ≤ 2048 字节 |
| `src_bad_method` | 第 N 条源（id）的解析方式无效 | 只能是 `direct` 或 `json` |
| `src_missing_json_path` | 第 N 条源（id）使用 json 方式但缺少 JSON 路径 | `method` 为 `json` 时必须写 `json_path` |
| `src_json_path_too_long` | 第 N 条源（id）的 JSON 路径过长 | ≤ 300 字符 |
| `src_group_too_long` | 第 N 条源（id）的分组名称过长 | ≤ 40 字符 |
| `src_desc_too_long` | 第 N 条源（id）的描述过长 | ≤ 200 字符 |
| `src_duplicate_id` | 第 N 条源（id）的 id 与前面的源重复 | 保留第一次出现的条目 |
| `src_too_many_tags` | 第 N 条源（id）的标签过多（最多 10 个） | 精简 `tags` |
| `src_tag_too_long` | 第 N 条源（id）有标签过长（最多 40 个字符） | 精简对应标签 |
| `src_invalid_entry` | 第 N 条源（id）无效，已跳过（字段：<字段>） | 该条目不是 JSON 对象，或某字段类型错误（如 `url` 写成数字、`nsfw` 写成字符串、`tags` 不是字符串数组） |

示例：一份源包的第 2 条源没有 `url`，其余 2 条合法——订阅成功，主页出现 2 条源；订阅卡片上出现"查看校验结果（1）"，点开显示"共 2 个有效源"与"第 2 条源（bad）缺少 URL"；同时 Toast 提示"1 条校验警告，可点"查看校验结果"了解详情"。

### 4.3 查看校验结果

- 订阅卡片（设置 → 壁纸源订阅）中，若最近一次拉取存在被跳过的条目，会显示"查看校验结果（N）"链接；对话框标题为"校验结果：<包名>"，先显示"共 N 个有效源"，再逐条列出警告。
- 新增订阅或刷新后若有警告，会以 Toast 提示警告数量。

---

## 5. 用户自制源包：编写、托管、订阅

### 5.1 方式一：手写

1. 复制 1.1 的最小模板或 1.2 的完整示例。
2. 修改 `id`、`name`、`version` 与 `sources`；需要 `json` 解析的条目补上 `json_path`。
3. 保存为 `pack.json`（UTF-8）。
4. 按第 5.3 节托管并订阅；若有校验错误，按软件提示（见第 4 节）修正后刷新。

### 5.2 方式二：导出

在软件主页把"我的源"（本地自定义源）`导出为源包`，得到一份已经过校验的 `pack.json`（详见第 6 节），再按需编辑（例如加 `tags`、`description`，调整 `nsfw` 标记，或把 `version` 改大）。

### 5.3 托管到 GitHub 并订阅

1. 新建一个公开仓库（或使用已有仓库），把 `pack.json` 放在**仓库根目录**（默认分支上）。
2. 在软件"设置 → 壁纸源订阅 → 订阅地址"粘贴以下任一形式：
   - 仓库地址：`https://github.com/<owner>/<repo>`（软件自动转换为 `https://raw.githubusercontent.com/<owner>/<repo>/HEAD/pack.json`）；
   - 或直接粘贴 raw 地址：`https://raw.githubusercontent.com/<owner>/<repo>/HEAD/pack.json`（也可用具体分支名代替 `HEAD`，或使用文件页地址 `https://github.com/<owner>/<repo>/blob/<branch>/pack.json`）。
3. 点击"添加订阅"。若地址无法取到（仓库不存在、文件不在根目录、分支不对），会提示失败原因；此时请改用 raw 地址核对。
4. GitHub Pages、Gist（raw 链接）或任意 HTTPS 静态空间同样可用：直接填写可访问到该 JSON 的 HTTPS 地址即可。
5. 更新源包后推送提交；订阅者在软件里点"刷新"即可获取（提示新版本 → 自动更新缓存，保留各源启用状态）。
   - 提示：`raw.githubusercontent.com` 有短时缓存（通常几分钟），刚推送完立即刷新可能仍拿到旧内容，稍等再刷新即可。

### 5.4 本地调试

在 `pack.json` 所在目录启动任意静态文件服务器（例如 `http://localhost:8000/pack.json`），即可在不推送 GitHub 的情况下验证格式：`http://localhost`、`127.0.0.1` 与局域网私有地址被允许用于调试。

---

## 6. 导出为源包（软件内置）

入口：主页源面板 `导出为源包`（仅导出"我的源"，即本地自定义源）。

### 6.1 对话框

- **选择要导出的本地源**：列出全部本地自定义源供复选。若主页主列表当前勾选了本地源，默认只勾选这些；否则默认全选。提供 `全选` / `全不选`。
- **包信息**：
  - 包 ID：必填，默认 `my-sources`（2–64 个小写字母、数字、`-`、`_`）；
  - 名称：必填，默认"我的壁纸源"（随界面语言本地化）；
  - 版本：必填，默认当天日期 `YYYY.MM.DD`（如 `2026.12.29`）；
  - 描述（≤ 500 字符）、主页（选填，必须 `http://` 或 `https://`，≤ 300 字节）、许可证（默认 `CC0-1.0`，≤ 40 字符）。
- **实时校验**：下方以红字逐条列出当前问题；只要存在问题或未勾选任何源，`导出…` 按钮保持禁用。导出对话框会给出的问题包括：

| 错误码 | 软件显示（简体中文） |
| --- | --- |
| `pack_id_required` | 包 ID 不能为空 |
| `pack_id_invalid` | 包 ID 无效（2–64 个小写字母、数字、- 或 _） |
| `pack_name_required` | 包名称不能为空 |
| `pack_name_too_long` | 包名称过长（最多 80 个字符） |
| `pack_version_required` | 版本不能为空 |
| `pack_version_too_long` | 版本过长（最多 40 个字符） |
| `pack_desc_too_long` | 包描述过长（最多 500 个字符） |
| `pack_homepage_invalid` | 主页必须是 http/https 地址 | 主页不是 http(s) 地址，或超过 300 字节 |
| `pack_license_too_long` | 许可证过长（最多 40 个字符） |
| `export_no_sources` | 没有勾选任何可导出的本地源 |
| `src_*` | 被勾选的本地源自身不合法时（例如 URL 无效、缺少名称），同 4.2 的提示 |

- **导出…**：弹出系统"另存为"对话框（标题"导出为源包"，默认文件名 `pack.json`，默认扩展名 `json`，过滤器"JSON 文件（*.json）"）。在另存为对话框中取消不视为错误，对话框保持打开可继续修改；写入失败以 Toast 提示"操作失败"并附原因（如"写入源包文件失败：<原因>"）。

### 6.2 导出文件格式与规则

- 编码 UTF-8（无 BOM）、2 空格缩进、末尾换行。
- 自动写入 `"schema_version": 1` 与 `"updated_at"`（导出当天日期 `YYYY-MM-DD`）；许可证留空时自动写 `"license": "CC0-1.0"`。
- 源条目只写规范字段：`id`、`name`、`url`、`method`、`json_path`（仅 `json` 方式）、`group`（空则写 `Default`），以及 `nsfw`（本地源标记为 NSFW 时写 `true`，否则省略）；本地自定义源没有 `tags`、`description`，省略（按规范默认值处理：无标签、无描述）。
- **不写入 `enabled`** 状态。
- 只导出本地自定义源；订阅源只读，不参与导出（需要时先在主页"复制为我的源"）。
- 导出前用与导入相同的规则校验（包信息 + 每条本地源）；写出的文件一定可以通过本软件订阅校验并被再次订阅（导出 → 订阅闭环）。
- 导出成功后关闭对话框并 Toast 提示："已导出源包 — 已保存到 <路径>。把 pack.json 放到你的 GitHub 仓库根目录，然后在"添加订阅"中粘贴仓库地址即可分享。"

---

## 7. 官方源仓库与许可

- 官方源仓库：[`https://github.com/X2ISPANDA/LittleBiDen-Source`](https://github.com/X2ISPANDA/LittleBiDen-Source)（默认分支 `main`；仓库已放入官方 `pack.json`、Schema、规范文档、README 与 CC0-1.0 `LICENSE`）。
- 官方默认订阅地址（raw，使用 `HEAD` 指向默认分支最新提交）：
  `https://raw.githubusercontent.com/X2ISPANDA/LittleBiDen-Source/HEAD/pack.json`
- 软件在"设置 → 壁纸源订阅"提供"一键订阅官方源"（主页空列表时也有入口）；已订阅官方源后不再显示该按钮。官方源订阅与普通订阅行为一致：可刷新、可删除，删除后不会自动恢复（除非重新添加）。若因网络或仓库异常取不到 `pack.json`，订阅会得到可读的失败原因，不影响软件其它功能。
- 官方源仓库建议结构：

```text
LittleBiDen-Source/                 ← 官方源仓库（默认分支 main）
├── pack.json                       ← 官方默认订阅（raw：.../HEAD/pack.json）
├── packs/                          ← 可选：分主题源包（anime.json / landscape.json / ...）
├── schema/source-pack.schema.json  ← JSON Schema（编辑器提示 + CI 校验）
├── README.md                       ← 如何订阅、如何自制源包、字段说明、贡献方式
├── LICENSE                         ← CC0-1.0（源包内容许可证）
└── CONTRIBUTING.md
```

- **许可证**：小壁登软件本体采用 **Apache-2.0**（主仓库根 `LICENSE`）；官方源仓库中的源包内容采用 **CC0-1.0**（纯数据，便于任何人引用、复制与再分发）。本规范文档与 `source-pack.schema.json` 随软件仓库一同提供。自制源包可在 `license` 字段声明你选择的许可证（建议 `CC0-1.0` 或其他开放许可）。

---

## 8. JSON Schema 与编辑器提示

- 配套 Schema 位于 [`schema/source-pack.schema.json`](../schema/source-pack.schema.json)（JSON Schema 2020-12），可与 `pack.json` 一起复制到你的仓库（例如放到 `schema/source-pack.schema.json`）。
- 在 `pack.json` 顶部加一行 `"$schema"` 指向 Schema 的相对或绝对地址，即可在支持的编辑器（如 VS Code）里获得字段补全与错误波浪线；软件会忽略这个未知字段，不会报错：

```json
{
  "$schema": "./schema/source-pack.schema.json",
  "schema_version": 1,
  "id": "my-sources",
  "name": "我的壁纸源",
  "version": "2026.12.29",
  "sources": [
    {
      "id": "picsum",
      "name": "Picsum Photos",
      "url": "https://picsum.photos/1920/1080",
      "method": "direct"
    }
  ]
}
```

- Schema 与软件校验器的关系：Schema 负责字段类型、长度、正则、必填以及"`method` 为 `json` 时必须提供 `json_path`"等结构约束，适合编辑器提示与提交前 CI 校验；软件校验器是最终权威，还会执行 Schema 难以表达的规则——字符串首尾空白 trim、`method` 不区分大小写并转小写、条目级容错（跳过非法条目并逐条列出）、重复 `id` 保留第一条、`group` 空值回落 `Default`、`direct` 时忽略 `json_path`、整包 1 MiB 上限等。以软件"查看校验结果"为准。

---

## 9. 许可与安全说明

- 源包**只是数据**：不含也不执行任何代码；软件只按字段发起 HTTP(S) 请求并解析 JSON / 图片。请勿在源包中放置私密凭据（源包托管在公开位置时任何人可见）。
- 软件对源包执行整包大小（1 MiB）、条目数（500）与字段长度上限，并逐条校验；但无法保证第三方站点的内容合法性、可用性或长期稳定。
- `nsfw: true` 的源默认隐藏，只有用户显式打开"显示 NSFW 源"（设置 → 壁纸源订阅，或主页源区的提示条按钮）后才显示，并在列表行上带 `NSFW` 标识。
- 如发现恶意或失效的官方源条目，请在官方源仓库提交 Issue / Pull Request；自制源包的问题请修正后重新推送并刷新订阅。
