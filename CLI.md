# Bingo CLI 使用文档

## 1. 简介

Bingo CLI 是「Bingo 可玩广告构建工具」附带的命令行接口。它可以在 Cocos Creator 完成 web-mobile 构建之后，自动产出各广告平台（Facebook、TikTok、Google 等）的可玩广告交付文件，无需打开桌面应用、无需手动操作界面，天然适合接入 CI/CD 与 Cocos 构建钩子，实现"一键构建即交付"。

> **VIP 专属功能**：CLI 仅 VIP 版本可用。体验版调用任何 CLI 子命令（包括 `help`、`version`）都会提示 `Bingo CLI is only available in the VIP version. Please upgrade.` 并以非 0 退出码（1）退出。

## 2. 调用方式

总形式：

```bash
<Bingo可执行文件> --cli <子命令> [参数]
```

### macOS（.app 安装）

```bash
"/Applications/Bingo 可玩广告构建工具.app/Contents/MacOS/Bingo 可玩广告构建工具" --cli build --web-mobile ./build/web-mobile --output ./playable-ads --product MyGame --channels Facebook,TikTok
```

以实际安装位置为准，可先执行 `ls /Applications | grep -i bingo` 确认应用所在目录。

路径较长，建议在 `~/.zshrc` 中设置 alias：

```bash
alias bingo='"/Applications/Bingo 可玩广告构建工具.app/Contents/MacOS/Bingo 可玩广告构建工具"'
```

之后即可：

```bash
bingo --cli help
```

### Windows（安装器默认路径）

```bat
"%LOCALAPPDATA%\Bingo可玩广告构建工具\Bingo 可玩广告构建工具.exe" --cli build --web-mobile .\build\web-mobile --output .\playable-ads --product MyGame --channels Facebook,TikTok
```

Windows 版采用 Squirrel 安装布局：安装根目录下有一个同名 stub exe，各版本的实际程序位于 `app-<版本>` 子目录中，且更新版本后目录名会变化。上面给出的根目录 stub 路径可直接使用；如果失效，请在 `%LOCALAPPDATA%\Bingo可玩广告构建工具` 下以实际目录为准。

同样建议设置别名（PowerShell 的 `$PROFILE` 中）：

```powershell
function bingo { & "$env:LOCALAPPDATA\Bingo可玩广告构建工具\Bingo 可玩广告构建工具.exe" --cli @args }
```

### 退出码约定

| 退出码 | 含义 |
| --- | --- |
| `0` | 成功 |
| `1` | 任何失败（非 VIP、参数校验失败、构建失败、未知子命令等） |

## 3. 子命令

| 子命令 | 作用 |
| --- | --- |
| `build` | 构建可玩广告渠道包 |
| `channels` | 列出全部支持的渠道 |
| `version` | 显示 Bingo 版本号 |
| `help` | 显示帮助信息（不带子命令时同样输出帮助） |

示例：

```bash
# 查看版本
bingo --cli version

# 列出全部支持的渠道
bingo --cli channels

# 查看帮助
bingo --cli help
```

`build` 成功时输出各阶段进度（如 `[Bingo] Building HTML 60%`，界面输出为英文，面向国际化用户），随后逐行列出全部产物的绝对路径，并以 `Build completed.` 结尾。未知子命令会提示 `Unknown subcommand "xxx"` 并打印帮助，退出码为 1。

`channels` 输出的合法渠道（与 `--channels` 参数、配置文件 `channels` 字段取值一致）：

```text
AppLovin, Facebook, Unity, UnityPlayworks, Mintegral, Google, ironSource, InMobi,
Kuaishou, TikTok, OceanEngine, Pangle, Vungle, Moloco, Chartboost, MRAID, PureHTML,
Tencent, Liftoff, BIGO, MyTarget, Snapchat, Kwai
```

## 4. build 参数表

| 参数 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `--web-mobile <path>` | 必填* | — | web-mobile 构建目录路径 |
| `--output <path>` | 必填* | — | 输出目录路径（不存在会自动创建） |
| `--product <name>` | 必填* | — | 产品名称 |
| `--channels <list>` | 必填* | — | 渠道列表，逗号分隔，如 `Facebook,TikTok` |
| `--filename <name>` | 可选 | 产品名 | 输出文件名，支持 `{渠道}`（或 `{channel}`）占位符 |
| `--apple-url <url>` | 可选 | 空 | App Store 下载链接 |
| `--google-url <url>` | 可选 | 空 | Google Play 下载链接 |
| `--compression <type>` | 可选 | `lossless` | 压缩方式：`none` / `lossless` / `lossy` |
| `--quality <number>` | 可选 | `80` | 有损压缩质量，必须为 1-100 的整数，仅在 `lossy` 下有意义 |
| `--config <path>` | 可选 | — | 指定 `bingo.config.json` 路径 |

\* 标注"必填"的参数也可通过 `bingo.config.json` 提供（见下一节），二者至少提供其一，否则校验失败。

解析规则（与实现一致）：

- 所有参数均为 `--xxx <值>` 形式，值不能以 `--` 开头，否则报 `参数 xxx 缺少参数值`；
- 未知参数直接报错，错误信息会列出全部合法参数；
- 同一参数重复出现时，后值覆盖前值；
- `--quality` 必须为 1-100 的整数，否则报错；
- `--channels` 按逗号分割并去除首尾空格与空项；
- 校验失败时（必填缺失、渠道不合法、压缩类型不合法、web-mobile 目录不存在等）会一次性汇总列出全部错误，退出码 1。

完整示例（全部参数均显式给出）：

```bash
bingo --cli build \
  --web-mobile ./build/web-mobile \
  --output ./playable-ads \
  --product MyGame \
  --channels Facebook,TikTok,Google \
  --filename "MyGame-{渠道}" \
  --apple-url "https://apps.apple.com/app/id123456789" \
  --google-url "https://play.google.com/store/apps/details?id=com.example.mygame" \
  --compression lossy \
  --quality 75
```

## 5. bingo.config.json

`build` 子命令支持从配置文件读取参数，适合把固定配置固化在工程中，命令行只传变化的部分。

完整字段示例：

```json
{
    "webMobilePath": "./build/web-mobile",
    "outputPath": "./playable-ads",
    "product": {
        "name": "MyGame",
        "alias": "我的游戏",
        "appleUrl": "https://apps.apple.com/app/id123456789",
        "googleUrl": "https://play.google.com/store/apps/details?id=com.example.mygame"
    },
    "channels": ["Facebook", "TikTok", "Google"],
    "filename": "MyGame-{渠道}",
    "compression": {
        "type": "lossless",
        "quality": 80
    }
}
```

字段说明：

| 字段 | 类型 | 对应命令行参数 | 说明 |
| --- | --- | --- | --- |
| `webMobilePath` | string | `--web-mobile` | web-mobile 构建目录路径 |
| `outputPath` | string | `--output` | 输出目录路径 |
| `product.name` | string | `--product` | 产品名称（必填*） |
| `product.alias` | string | — | 产品别名（仅配置文件可设置，CLI 无对应参数） |
| `product.appleUrl` | string | `--apple-url` | App Store 下载链接 |
| `product.googleUrl` | string | `--google-url` | Google Play 下载链接。**注意拼写必须是 `googleUrl`** |
| `channels` | string[] | `--channels` | 渠道列表 |
| `filename` | string | `--filename` | 输出文件名，支持 `{渠道}` / `{channel}` 占位符 |
| `compression.type` | string | `--compression` | `none` / `lossless` / `lossy` |
| `compression.quality` | number | `--quality` | 1-100 整数 |

加载规则：

- 通过 `--config <path>` 显式指定时，文件**必须存在且为合法 JSON 对象**，否则报错退出；
- 未指定 `--config` 时，自动检查**当前工作目录**下是否存在 `bingo.config.json`，存在则读取（结构非法同样报错），不存在则静默忽略，仅用命令行参数与默认值。

优先级（从高到低）：

```text
命令行参数 > 配置文件 > 默认值
```

所有字段均可省略，只写需要的即可；必填项（`webMobilePath`、`outputPath`、`product.name`、`channels`）最终合并后至少要有来源。

## 6. Cocos Creator 3.x 构建钩子接入（推荐）

Cocos Creator 3.x 的构建扩展可以在每次构建完成后自动调用 Bingo CLI，实现零人工干预。以在工程根目录创建 `extensions/bingo-cli-build/` 扩展为例，只需两个文件。

**文件 1：`extensions/bingo-cli-build/package.json`**

```json
{
    "name": "bingo-cli-build",
    "version": "1.0.0",
    "description": "构建完成后自动调用 Bingo CLI 产出可玩广告",
    "contributions": {
        "builder": {
            "hooks": {
                "onAfterBuild": "./hooks/onAfterBuild.js"
            }
        }
    }
}
```

**文件 2：`extensions/bingo-cli-build/hooks/onAfterBuild.js`**

```javascript
"use strict";

const { execFile } = require("child_process");
const path = require("path");

// Bingo 可执行文件路径（按实际安装位置修改）
const BINGO_CLI =
    process.platform === "win32"
        ? path.join(process.env.LOCALAPPDATA, "Bingo可玩广告构建工具", "Bingo 可玩广告构建工具.exe")
        : "/Applications/Bingo 可玩广告构建工具.app/Contents/MacOS/Bingo 可玩广告构建工具";

// 工程根目录：extensions/bingo-cli-build/hooks 的上两级，即 bingo.config.json 所在目录
const PROJECT_ROOT = path.join(__dirname, "..", "..");

function onAfterBuild(options, result) {
    // 仅在构建 web-mobile 平台时执行
    if (options.platform !== "web-mobile") {
        return;
    }

    // result.dest 为本次构建输出目录，即 web-mobile 目录
    const args = ["--cli", "build", "--web-mobile", result.dest];

    console.log(`[bingo-cli-build] 调用 Bingo CLI: ${BINGO_CLI} ${args.join(" ")}`);

    // cwd 设为工程根目录，使 CLI 能自动读取根目录下的 bingo.config.json
    execFile(BINGO_CLI, args, { cwd: PROJECT_ROOT }, (error, stdout, stderr) => {
        if (stdout) {
            console.log(`[bingo-cli-build] stdout:\n${stdout}`);
        }
        if (stderr) {
            console.error(`[bingo-cli-build] stderr:\n${stderr}`);
        }
        if (error) {
            // 只打印失败信息，不抛出异常，避免阻断 Cocos Creator 构建流程
            console.error(`[bingo-cli-build] Bingo CLI 构建失败，退出码: ${error.code}`);
            return;
        }
        console.log("[bingo-cli-build] Bingo CLI 构建完成");
    });
}

module.exports = { onAfterBuild };
```

**配套的工程根目录 `bingo.config.json`**（`--web-mobile` 已由钩子显式传入，配置中无需再写 `webMobilePath`）：

```json
{
    "outputPath": "./playable-ads",
    "product": {
        "name": "MyGame",
        "alias": "我的游戏",
        "appleUrl": "https://apps.apple.com/app/id123456789",
        "googleUrl": "https://play.google.com/store/apps/details?id=com.example.mygame"
    },
    "channels": ["Facebook", "TikTok", "Google"],
    "filename": "MyGame-{渠道}",
    "compression": {
        "type": "lossless",
        "quality": 80
    }
}
```

接入后，在 Cocos Creator 中每次完成 web-mobile 构建，扩展会自动调用 Bingo CLI，产物输出到工程根的 `playable-ads/` 目录。

## 7. Cocos Creator 2.x 接入说明

Cocos Creator 2.4 没有官方的构建后钩子，无法像 3.x 那样自动触发。推荐两个替代方案。

### 方案 a：构建脚本化（推荐）

用脚本先完成 Cocos 命令行构建，再调用 Bingo CLI。以下脚本放在工程根目录执行（同目录需有 `bingo.config.json`）。

macOS / Linux（`build-playable.sh`）：

```bash
#!/usr/bin/env bash
# 一键完成 Cocos 构建 + 可玩广告产出
# 用法: ./build-playable.sh
set -euo pipefail

COCOS_CREATOR="/Applications/Cocos/CocosCreator2.4.11/CocosCreator.app/Contents/MacOS/CocosCreator"
BINGO_CLI="/Applications/Bingo 可玩广告构建工具.app/Contents/MacOS/Bingo 可玩广告构建工具"

# 1. Cocos Creator 2.x 命令行构建 web-mobile（输出到 build/web-mobile）
"$COCOS_CREATOR" --path . --build "platform=web-mobile;debug=false"

# 2. 调用 Bingo CLI 产出可玩广告（参数取自当前目录下的 bingo.config.json）
"$BINGO_CLI" --cli build
```

Windows（`build-playable.bat`）：

```bat
@echo off
rem 一键完成 Cocos 构建 + 可玩广告产出
setlocal

set COCOS_CREATOR=C:\ProgramData\cocos\editors\Creator\2.4.11\CocosCreator.exe
set BINGO_CLI=%LOCALAPPDATA%\Bingo可玩广告构建工具\Bingo 可玩广告构建工具.exe

rem 1. Cocos Creator 2.x 命令行构建 web-mobile（输出到 build\web-mobile）
"%COCOS_CREATOR%" --path . --build "platform=web-mobile;debug=false"
if errorlevel 1 exit /b 1

rem 2. 调用 Bingo CLI 产出可玩广告（参数取自当前目录下的 bingo.config.json）
"%BINGO_CLI%" --cli build
endlocal
```

配套 `bingo.config.json`（此时需包含 `webMobilePath`，相对当前目录）：

```json
{
    "webMobilePath": "./build/web-mobile",
    "outputPath": "./playable-ads",
    "product": {
        "name": "MyGame",
        "alias": "我的游戏",
        "appleUrl": "https://apps.apple.com/app/id123456789",
        "googleUrl": "https://play.google.com/store/apps/details?id=com.example.mygame"
    },
    "channels": ["Facebook", "TikTok"],
    "filename": "MyGame-{渠道}",
    "compression": {
        "type": "lossless",
        "quality": 80
    }
}
```

### 方案 b：监听构建输出目录

在 Cocos Creator 中手动构建，用常驻 Node 脚本监听输出目录，变化停止后自动触发 Bingo CLI（`watch-build.js`，放工程根目录）：

```javascript
"use strict";

// 监听 web-mobile 构建目录，变化稳定后自动调用 Bingo CLI
// 用法: node watch-build.js [web-mobile 目录]（默认 build/web-mobile）

const fs = require("fs");
const path = require("path");
const { execFile } = require("child_process");

const watchDir = path.resolve(process.argv[2] || path.join("build", "web-mobile"));

const BINGO_CLI =
    process.platform === "win32"
        ? path.join(process.env.LOCALAPPDATA, "Bingo可玩广告构建工具", "Bingo 可玩广告构建工具.exe")
        : "/Applications/Bingo 可玩广告构建工具.app/Contents/MacOS/Bingo 可玩广告构建工具";

let timer = null;

function runBingo() {
    console.log(`[watch] 目录稳定，调用 Bingo CLI: ${watchDir}`);
    execFile(BINGO_CLI, ["--cli", "build", "--web-mobile", watchDir], { cwd: process.cwd() }, (error, stdout, stderr) => {
        if (stdout) {
            process.stdout.write(stdout);
        }
        if (stderr) {
            process.stderr.write(stderr);
        }
        console.log(error ? `[watch] Bingo 构建失败，退出码: ${error.code}` : "[watch] Bingo 构建完成");
    });
}

fs.watch(watchDir, { recursive: true }, () => {
    clearTimeout(timer);
    timer = setTimeout(runBingo, 2000); // 防抖：2 秒内无新变化才触发
});

console.log(`[watch] 正在监听 ${watchDir}，请在 Cocos Creator 中完成 web-mobile 构建...`);
```

> 长期项目建议升级到 Cocos Creator 3.8.0+，使用第 6 节的官方构建钩子，接入更简单、触发更可靠。

## 8. 注意事项

- **CLI 与桌面应用共用同一个工作目录（workplace）**：请勿在 CLI 构建进行中同时用桌面应用发起构建，反之亦然，避免相互干扰。
- **体验版（非 VIP）无 CLI 权限**：任何 CLI 调用都会提示升级并以退出码 1 结束。
- **构建记录与桌面应用互通**：CLI 构建同样会写入构建记录，可在桌面应用中查看；记录保存失败仅告警，不影响构建结果与退出码。
- **版本支持**：仅支持 Cocos Creator 2.4.11+ 与 3.8.0+，其他版本会明确报错：`Build failed: unable to identify the Cocos Creator version of the web-mobile build. Only 2.4.11+ and 3.8.0+ are supported.`。
- **输出目录不存在会自动创建**；产物格式与桌面版一致：大多数渠道为单 HTML 文件（资源以 Base122/Base64 内嵌），部分渠道（UnityPlayworks、Mintegral、Facebook、Google、TikTok、OceanEngine、Pangle、Kuaishou、Tencent、BIGO、Vungle、Liftoff、MyTarget、Kwai）输出渠道要求的 zip 包。
- **CI / 受限环境**：CLI 模式支持 `BINGO_USER_DATA_DIR` 环境变量覆盖用户数据目录（workplace 与构建记录所在位置），默认不设置时与桌面应用一致：
  ```bash
  BINGO_USER_DATA_DIR=/path/to/dir "$BINGO" --cli build --web-mobile ...
  ```
