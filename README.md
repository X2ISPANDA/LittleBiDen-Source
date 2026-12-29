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

`pack.json` 收录了验证过的公开壁纸接口，同时包含 `direct` 直链与 `json` API 两种方式。安全内容（`nsfw: false`）默认可见：

| 分组 | 源 | 方式 | 说明 |
| --- | --- | --- | --- |
| 风景 | Picsum Photos | direct | 随机摄影图 1920×1080 |
| 风景 | 必应每日壁纸 | json（`data.url`） | 必应每日壁纸 1920×1080（第三方 JSON 接口） |
| 风景 | 4K 自然风光 | direct | 随机 4K 自然风景壁纸 3840×2160 |
| 二次元 | 动漫壁纸 · dmoe | direct | 随机二次元动漫壁纸 2048×1152 |
| 二次元 | Nekos.best · 猫娘 / 动漫少女 / 狐娘 / 帅哥 | json（`results.0.url`） | 随机二次元插画 |

另有 20 个 `nsfw: true` 的成人内容源（分组 `NSFW`），**默认隐藏**，需在软件中打开"显示 NSFW 源"（主页提示条或设置）后才会出现。旧的 waifu.im 接口已停止服务，故改用以下可用接口：

| 分组 | 源 | 方式 | 说明 |
| --- | --- | --- | --- |
| NSFW | Yande.re · 福利图 | json（`0.jpeg_url`） | 随机 explicit 插画，全尺寸 JPEG（直连困难时需代理） |
| NSFW | NekosAPI · 福利随机 / 女仆 / 猫娘 / 眼镜娘 / 泳装 / 制服 / 巨乳 / 私处 / 金发 | json（`0.url`） | 随机 explicit 插画（WebP，小壁登 0.1.3+ 会自动转为 JPEG 保存） |
| NSFW | Purrbot · 猫娘（JPEG）及 9 个动图分类（猫娘 / 百合 / 耽美 / 口交 / 射精 / 性爱 / 后庭 / 舔阴 / 自慰） | json（`link`） | 随机 NSFW 插画或动图（GIF 仅首帧生效，直连可用） |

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
