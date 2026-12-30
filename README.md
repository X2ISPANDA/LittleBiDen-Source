# 小壁登官方源（LittleBiDen-Source）

[小壁登（LittleBiDen）](https://github.com/X2ISPANDA/LittleBiDen) 的官方壁纸源仓库。软件本体与壁纸源分离：这里只存放**数据**（源包 `pack.json`、Schema 与规范文档），不包含可执行代码。

## 订阅

- 在软件中打开 **设置 → 壁纸源订阅 → 一键订阅官方源**（主页空列表时也有入口）。
- 或手动添加订阅，填写仓库地址：

  `https://github.com/X2ISPANDA/LittleBiDen-Source`

- 或填写 raw 地址：

  `https://raw.githubusercontent.com/X2ISPANDA/LittleBiDen-Source/HEAD/pack.json`

订阅后可随时刷新、查看包含的源或删除；删除后不会自动恢复。

## 当前官方源（`pack.json`）

`pack.json` 收录了验证过的公开壁纸接口，同时包含 `direct` 直链与 `json` API 两种方式。普通内容（`nsfw: false`，共 23 个源）默认可见；其中标注“需开启代理”的源直连可能超时，开启系统代理后软件会自动使用：

| 分组 | 源 | 方式 | 说明 |
| --- | --- | --- | --- |
| 风景 | Picsum Photos | direct | 随机摄影图 1920×1080 |
| 风景 | 必应每日壁纸 | json（`data.url`） | 必应每日壁纸 1920×1080（第三方 JSON 接口） |
| 风景 | 必应每日 · BitURL | json（`url`） | 必应每日壁纸 1920×1080（直连可用） |
| 风景 | 必应每日 · QQSuu | direct | 必应每日壁纸 1920×1080（直连可用） |
| 风景 | 4K 自然风光 | direct | 随机 4K 自然风景壁纸 3840×2160 |
| 风景 | 樱道 · 风景壁纸 | direct | 随机风景插画壁纸（WebP，直连可用） |
| 风景 | Openverse · 自然风景 | json（`results.0.url`） | 开放许可（CC）自然风景摄影图（需开启代理） |
| 二次元 | 动漫壁纸 · dmoe | direct | 随机二次元动漫壁纸 2048×1152 |
| 二次元 | 樱道 · 二次元电脑壁纸 | direct | 随机二次元插画/动漫电脑壁纸（WebP，直连可用） |
| 二次元 | Loliapi · 二次元壁纸 | direct | 随机二次元电脑壁纸（WebP，高分辨率，直连可用） |
| 二次元 | 东方 Project · 同人壁纸 | direct | 随机东方 Project 同人插画壁纸（WebP，直连可用） |
| 二次元 | Nekos.best · 猫娘 / 动漫少女 / 狐娘 / 帅哥 | json（`results.0.url`） | 随机二次元插画 |
| 二次元 | Purrbot · 猫娘插画 / 猫娘动图 | json（`link`） | 随机 SFW 猫娘插画（JPEG）或动图（GIF 动图壁纸，直连可用） |
| 二次元 | Wallhaven · 动漫壁纸 | json（`data.0.path`） | SFW 动漫壁纸（purity=100，随机；需开启代理） |
| 二次元 | Danbooru · 动漫插画 | json（`file_url`） | 随机 general（全年龄）动漫插画（JPEG，排除 loli/shota 标签；需开启代理） |
| 二次元 | Konachan · 动漫壁纸 | json（`0.jpeg_url`） | 随机 safe 动漫壁纸（全尺寸 JPEG；需开启代理） |
| 综合 | Wallhaven · 综合壁纸 / 日常壁纸 | json（`data.0.path`） | SFW 综合/日常壁纸（purity=100，随机；需开启代理） |
| 兽向 | e621 · 兽向插画 | json（`0.files.original.url`） | 随机 safe 兽向插画（JPEG，已排除未成年相关标签；需开启代理） |

另有 33 个 `nsfw: true` 的成人/擦边内容源（分组 `NSFW`），**默认隐藏**，需在软件中打开"显示 NSFW 源"（主页提示条或设置）后才会出现。旧的 waifu.im 接口已停止服务，故改用以下可用接口：

| 分组 | 源 | 方式 | 说明 |
| --- | --- | --- | --- |
| NSFW | Yande.re · 福利图 | json（`0.jpeg_url`） | 随机 explicit 插画，全尺寸 JPEG（直连困难时需代理） |
| NSFW | e621 · 兽向插画 / 兽向动图 | json（`0.files.original.url`） | 随机 explicit 兽向插画（JPEG）或动图（GIF）；查询已排除未成年相关标签（直连困难时需代理） |
| NSFW | Danbooru · 动漫插画 | json（`file_url`） | 随机 explicit 动漫插画（JPEG，仅正常帖子并排除 loli/shota 标签；直连困难时需代理） |
| NSFW | AIBooru · AI 绘插画 | json（`file_url`） | 随机 explicit AI 绘插画（JPG/PNG/WebP 自动转 JPEG；排除 loli/shota 标签；直连困难时需代理） |
| NSFW | Wallhaven · 动漫擦边壁纸 | json（`data.0.path`） | 随机 sketchy（擦边，非露骨）动漫壁纸（高分辨率 JPEG/PNG；直连困难时需代理） |
| NSFW | NekosAPI · 福利随机 / 女仆 / 猫娘 / 眼镜娘 / 泳装 / 制服 / 巨乳 / 私处 / 金发 / 百合 / 兔女郎 / 连衣裙 | json（`0.url`） | 随机 explicit 插画（WebP，软件会自动转为 JPEG 保存，直连可用） |
| NSFW | Purrbot · 猫娘（JPEG）及 14 个动图分类（猫娘 / 百合 / 耽美 / 口交 / 射精 / 性爱 / 后庭 / 舔阴 / 自慰 / 打屁股 / 男性自慰 / 三人行女女女 / 三人行女女男 / 三人行男女男） | json（`link`） | 随机 NSFW 插画或动图（GIF 动图壁纸，直连可用） |

> 所有源均指向第三方站点，图片内容与可用性由对应站点决定；如遇失效或不当内容，欢迎提交 Issue 或 Pull Request。

## 仓库内容

- `pack.json`：官方默认订阅源包（`schema_version: 1`）。
- `schema/source-pack.schema.json`：源包 JSON Schema（2020-12），用于编辑器提示与校验。
- `docs/source-pack-format.md`：源包规范（字段、校验规则、订阅与自制流程）。
- `CONTRIBUTING.md`：如何贡献与更新官方源。
- `LICENSE`：本仓库中的源包与文档采用 **CC0-1.0**。

## 自制源包

任何人都可以编写自己的 `pack.json`，托管到 GitHub 仓库、GitHub Pages、Gist 或任意 HTTPS 静态空间，再在软件里添加订阅。字段说明与最小模板见 [`docs/source-pack-format.md`](docs/source-pack-format.md)；软件主仓库还提供了一份可直接导入或订阅的示例源包 [`examples/pack.json`](https://github.com/X2ISPANDA/LittleBiDen/blob/main/examples/pack.json)。

## 许可

- 本仓库中的源包内容与文档：**CC0-1.0**（见 [`LICENSE`](LICENSE)）。
- 小壁登软件本体：[Apache-2.0](https://github.com/X2ISPANDA/LittleBiDen/blob/main/LICENSE)。
