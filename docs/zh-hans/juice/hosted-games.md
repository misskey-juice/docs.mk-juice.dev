# 托管游戏

可以在 Misskey Games 页面游玩放在服务器上的 HTML 游戏(用 [TurboWarp](https://turbowarp.org/) 导出的 Scratch 游戏等)的功能。

## 游玩

- 导航栏的"Misskey Games"(`/games`)中会列出放在服务器上的游戏。选择游戏后,会打开该游戏的页面(`/games/<名称>`)。
- 游戏页面上会显示游戏的说明・作者・操作方法。通过"全屏",可以铺满整个屏幕游玩。
- 在游戏页面上,字母・数字・符号键会用于操作游戏。打开搜索的"S"等 Misskey 快捷键不会生效。点击游戏以外的文字或按钮之后,第一次按键会返回游戏,之后的按键会传到游戏中。
- 未登录也可以游玩。

## 存档

- 已登录时,游戏的存档和设置会保存到账号中。在其他设备上也可以接着玩。
- 未登录时,只在页面打开期间记住(关闭页面后会消失)。
- 在 2 台设备上同时玩同一个游戏时,后保存的一方会保留下来。
- 存档数据过大时不会保存,游戏页面上会显示这一情况。

## 面向服务器管理员: 放入游戏

将游戏文件和 `juice-game.json` 以整个文件夹的形式,放到 Misskey 所在文件夹(`package.json` 所在的文件夹)的 `juice-games/<名称>/` 中。放入后约 1 分钟,就会出现在 Misskey Games 页面上(无需重启)。如果没有 `juice-games` 文件夹,则不会显示任何内容。

- `<名称>` 会用于 URL。只能使用半角小写英文字母和数字・`-`・`_`,最多 64 个字符(开头须为英文字母或数字)。
- `juice-games` 文件夹不受 git 管理。更新时不会消失,但迁移服务器时请自行复制。
- 符号链接的文件夹,以及名称以 `.` 开头的文件・文件夹不会被分发。

`juice-game.json` 的示例:

```json
{
	"title": "游戏名称",
	"description": "游戏说明",
	"entry": "index.html",
	"thumbnail": "thumbnail.png",
	"width": 480,
	"height": 360,
	"authors": [
		{ "name": "作者", "acct": "@user@example.com" }
	],
	"controls": [
		{ "keys": "← / →", "action": "移动" },
		{ "keys": "空格键", "action": "跳跃" }
	],
	"order": 0
}
```

| 项目 | 内容 |
| --- | --- |
| `title` | 游戏名称(必填) |
| `description` | 游戏说明 |
| `entry` | 最先打开的 HTML(省略时为 `index.html`) |
| `thumbnail` | 显示在列表中的图片。如果是像素画,同时写上 `"thumbnailPixelated": true`,就会不模糊地放大显示 |
| `width`・`height` | 游戏画面的宽度和高度(用于宽高比。省略时为 16:9) |
| `authors` | 作者。除 `name`(必填)外,还可以写 `acct`(`@user` 或 `@user@host`)・`url` |
| `controls` | 操作方法。列出 `keys`(要按的键或按钮)和 `action`(可以做的事)的组合 |
| `order` | 排列顺序(小的在前。省略时为 0) |

### 关于安全

- 游戏在带 sandbox 的 iframe 中运行。游戏的代码无法读取 Misskey 的登录信息。
- 不过,游戏本身可以与外部服务器通信。**请只放入已确认过内容的游戏。**

### 存档的机制

- 游戏写入 `localStorage` 的内容会作为存档保存。`sessionStorage`・IndexedDB・Cookie 无法使用。
- 每个游戏最多可以保存键和值合计约 26 万个字符、1000 项。

### 大文件

wav 等大文件在首次分发时,会在同一文件夹中创建用 brotli 压缩的文件(`<文件名>.br`),之后返回该文件。如果运行 Misskey 的用户无法写入游戏的文件夹,则不压缩直接分发。
