# DIANCUP 导航组件制作指南

## 做出第一张卡片

登录导航页，打开「组件商店」。安装、从 JSON 创建或在「已安装」点「编辑代码」都会打开同一个代码编辑器。左侧编辑 JSON / JSONC 原文，右侧实时预览卡片或弹窗。可以粘贴代码、打开文件、格式化、检查语法，也可以下载原文。格式化、保存、重开和复制都会保留注释。

把光标放在当前请求的 `path` 字符串里，点「内网地址」或「公网地址」即可插入变量。每个请求独立选择地址，也可以直接写完整的 API 网址。在「卡片设置」填写地址与各源需要的凭据。

「检查语法」只在浏览器内解析 JSONC，显示错误的行和列。右侧使用示例数据预览。需要真实数据时展开「接口测试与返回字段」，选中请求，点「测试接口」。点击返回值可将 JSON Pointer 插入左侧光标处。保存时检查模板的字段引用及连接配置。

## 混合地址示例

下面展示三条独立的请求。请按实际 API 替换路径与字段。行注释和块注释都可以使用。

```jsonc
{
  "version": 1,
  "name": "家庭服务",
  "sources": [
    // 家中媒体服务直接走内网。会话变化快，每 15 秒刷新。
    {"id": "media", "path": "{{url_lan}}/Sessions", "refreshSeconds": 15},
    // 这条请求复用卡片的公网入口，使用该入口的反向代理子路径。
    {"id": "health", "path": "{{url_wan}}/status", "refreshSeconds": 120},
    // 第三方站点使用自己的完整网址，和前两条请求分别配置。
    {"id": "quota", "path": "https://api.example.org/quota", "refreshSeconds": 1800}
  ],
  "fields": [
    {"key":"playing","label":"播放会话","source":"media","path":"","format":"count"},
    {"key":"status","label":"服务状态","source":"health","path":"/status","format":"text"},
    {"key":"remaining","label":"剩余额度","source":"quota","path":"/remaining","format":"number"}
  ],
  "blocks": [{"type":"metrics","fields":["playing","status"]}],
  /* 额度变化慢，只放进弹窗。 */
  "details": [{"type":"metrics","fields":["playing","status","remaining"]}]
}
```

## 取数、字段和图片

- `sources` 可以定义 1–8 个命名数据源。每个源有唯一的 `id`、接口 `path`，可以附查询参数。支持 GET 和 POST。刷新间隔 `refreshSeconds` 为 5–86400 秒，默认 30 秒。导航在可见时刷新，各源分别缓存。
- `auth` 取 `none`、`bearer` 或 `header`。使用 `header` 时填写 `header` 名称，例如 X-Emby-Token。安装者按需填写凭据和独立图片站点。公开索引中只写定义，查询串、HTML、样本和说明都应移除真实密钥。
- 每个字段有唯一 `key`、显示名 `label`、`source`、`path`。标识以英文字母或下划线开头，后续可用字母、数字、下划线，最多 48 字符。字段和数据源分别命名。避开 constructor、prototype 和 __proto__。
- 路径推荐 JSON Pointer，例如 `/disks/0/temperature`，键中的 / 写成 ~1，~ 写成 ~0。空字符串或 $ 表示根值。也支持简单的 `disks[0].temperature`。
- `format` 支持 text、number、percent、bytes、bytesPerSecond、count、image。percent 接受 0–100，字节速度使用字节/秒。单位用 `unit`，小数位 `decimals` 可取 0–6。count 对数组计数，`where` 可筛选具有指定字段的条目。
- 图片字段读取 HTTP(S) 图片网址或相对路径。若接口返回 ID，用 `imagePath` 指定路径，例如 `/Items/{id}/Images/Primary`。图片接口直接返回位图时，将数据源 `kind` 设为 image，图片字段取根值。外部图片域名由安装者在「外部图片来源」单独绑定，匿名取图。
- 每组件最多 64 个字段、24 个内容块。模板和连接配置合计最多 96 KiB，另可保存 96 KiB 的 JSONC 原文，单源 JSON 响应最多 256 KiB，单张图片最多 5 MiB。

### 地址变量与 POST

把 `{{url_lan}}` 或 `{{url_wan}}` 放在请求路径开头，可分别读取本卡的内网或公网地址。变量按钮会在代码光标或选区处插入对应变量。地址为 `https://example.org/media` 时，`{{url_wan}}/api/stats` 请求 `https://example.org/media/api/stats`。地址变量读取的是服务器发请求时使用的服务根地址，支持反向代理子路径。使用变量时，卡片地址需为 HTTP(S)，不能包含查询串或片段。完整 HTTP(S) 网址使用该请求自己的站点。旧模板的相对路径如 `/api/stats` 仍支持使用「卡片设置」中该源的服务地址。

POST 可不带请求体。设置 `bodyType` 为 `json` 或 `form` 可发送 JSON 或 URL 编码表单，`body` 是字符串，例如 `"body":"{\"page\":1}"` 或 `"body":"page=1&limit=10"`。定时请求应选用读取数据的接口。一个组件可以每 10 秒读取播放会话，每 300 秒读取一次媒体库统计。手动「测试接口」立即发起一次请求。

官方「馒头 PT」模板请求 `POST {{url_wan}}/api/member/profile`。在卡片公网地址填写站点提供的 API 服务地址，例如 `https://api.m-team.cc`，在凭据输入框填写自己的 API Access Token。认证头为 `x-api-key`，默认间隔 1800 秒。接口成功后分别读取 `/data/memberCount/uploaded`、`/data/memberCount/downloaded`、`/data/memberCount/bonus`，弹窗还显示账号名。凭据可在站点「控制台 → 实验室 → 存取令牌」创建。[M-Team 官方 API 说明](https://wiki.m-team.cc/api)

## 排版

- `blocks` 排列卡片上的内容，可选 `details` 数组使用同样的区块格式排列弹窗。卡片右上角的展开按钮打开详情；不填详情时沿用卡片排版。两处共用字段和请求，合计最多 24 个区块。
- metrics 的 `fields` 依序引用多个字段。progress 和 image 的 `fields` 只引用一个字段。图片可设 `fit` 为 cover 或 contain。
- list 使用 `source` 和 `path` 定位数组。条目使用相对路径 `title`、`subtitle`、`poster`、`progress`。标题必填。`imagePath` 把海报 ID 变为网址。`total` 与 progress 同时配置时，使用当前位置除以总量计算百分比。`where` 过滤条目，`limit` 默认 5，最多 20。
- html 的 `html` 字段支持 div、p、span、strong、small、em、b、br、img。可用 class 为 row、stack、metric-large、muted、poster。文本使用双花括号字段名，图片用 data-field，可加 alt。只支持声明式排版。每段 HTML 最大 8 KiB，嵌套最多 16 层。
- 示例：`<div class="stack"><small>下载速度</small><strong class="metric-large">{{speed}}</strong></div>`。列表的 `rowHtml` 可使用 title、subtitle、poster、progress 这四个当前条目的值；例如 `<img data-field="poster" class="poster" alt="海报">`。

## 建立 GitHub 商店

使用公开 GitHub 仓库。将索引放在所选分支的 `store/widgets/index.json`，UTF-8 编码。下面的示例使用同目录下的 `icons/temperature.png`。

```json
{
  "schemaVersion": 1,
  "name": "家庭服务组件",
  "components": [{
    "id": "room-temperature",
    "category": "智能家居",
    "icon": "icons/temperature.png",
    "accent": "#2478cf",
    "version": "1.0.0",
    "description": "显示传感器返回的摄氏温度。",
    "template": {
      "version": 1, "name": "室温",
      "sources": [{"id":"sensor","path":"/status"}],
      "fields": [{"key":"temp","label":"室温","source":"sensor","path":"/temperature","format":"number","unit":" °C"}],
      "blocks": [{"type":"metrics","fields":["temp"]}]
    }
  }]
}
```

### 商店卡片

以下可选字段与组件 `id` 同级，放在 `template` 或 `code` 外。旧索引缺省时仍能浏览和安装。

- `icon` 是方形图标，推荐透明背景的 128 × 128 PNG。首次安装会带到导航卡片，后续可自行更换。更新或复制保留卡片原有图标。
- `category` 是用于筛选的分类，最多 24 个字符，例如「影音娱乐」。留空时归入「其他」。
- `accent` 是预览底色，例如 `#2478cf`。使用六位十六进制色值。
- `cover` 是可选的横版封面，例如 `covers/temperature.webp`。建议使用 16∶9 截图，关键信息放在中央，移除个人信息。缺失或加载失败时，商店按模板生成缩略图。点击详情可用示例数据预览卡片和弹窗，不会请求组件接口。

图片可以使用同仓库相对路径（从 `store/widgets/` 起算，使用英文、数字、短横线、下划线和点，支持 PNG、JPEG、WebP、GIF、SVG、AVIF 和 ICO），也可以使用公开 HTTPS 图片链接。路径不要以斜杠或点开头，不要使用上级目录。第三方图片由浏览器直接读取，地址中不要放凭据或临时令牌。新增展示字段前请先更新 DIANCUP，早期版本会拒绝含未知字段的索引。

### 模板和版本

如需随安装分发带注释的原文，可将组件条目的 `template` 换成 `code` 字符串。例如使用 `entry.code = fs.readFileSync("widget.jsonc", "utf8")`，再用 `JSON.stringify(index, null, 2)` 生成标准 JSON 索引。组件安装、复制和本地编辑会保留该字符串中的注释。

组件 ID 在同一仓库和分支内唯一，使用小写字母、数字、连字符，首字符是字母。组件版本使用三段非负整数，如 1.2.0。每次改变模板内容应保留 ID 并递增版本。索引内直接包含模板，一次同步获取整份快照。每个商店最多 128 项，索引上限 2 MiB。

在「组件商店 → 商店源」里填 owner/repository 或 GitHub 仓库地址，再填分支或标签，默认为 main。添加时会校验整份索引。同步失败仍可使用上次成功的快照。

## 安装后的管理

已安装页按本地卡片管理。同一个组件可以安装多次，分别配置不同的服务地址。点击「编辑代码」只修改这张卡片。「复制」生成独立的本地副本，复制时重新填写凭据。「检查更新」读取 GitHub 版本，「更新」打开新版配置供预览和保存。兼容的数据源可以沿用本卡凭据。有本地修改时，可将新版另存，或明确选择以新版替换当前模板。

卸载会删除所选的一张导航卡片。移除第三方商店源后，已安装卡片仍可使用，重新添加同一仓库与分支即可继续检查更新。
