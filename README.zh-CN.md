[![Lusor：让 AI 代理控制真机。真实云端 iPhone 与 Android，全面开源。](.github/assets/lusor-readme-header.png)](https://data.lusor.ai/demos/lusor-snapmotion-1080p60.mp4)

<p align="center">
  <a href="https://data.lusor.ai/demos/lusor-snapmotion-1080p60.mp4"><strong>观看产品演示视频</strong></a>
</p>

<p align="center">
  <a href="https://docs.lusor.ai"><img src="https://badgen.net/badge/docs/docs.lusor.ai/111111" alt="Docs"></a>
  <a href="https://www.npmjs.com/package/@lusor/sdk"><img src="https://badgen.net/npm/v/@lusor/sdk?color=111111&label=%40lusor%2Fsdk" alt="@lusor/sdk on npm"></a>
  <a href="https://www.npmjs.com/package/lusor-ai"><img src="https://badgen.net/npm/v/lusor-ai?color=111111&label=lusor-ai" alt="lusor-ai on npm"></a>
  <a href="NOTICE"><img src="https://badgen.net/badge/license/MIT/111111" alt="MIT license"></a>
  <a href="https://github.com/lusor-ai/lusor"><img src="https://badgen.net/github/stars/lusor-ai/lusor?color=111111&label=stars" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://x.com/lusor_ai"><img src="https://img.shields.io/badge/Follow%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X"></a>
  <a href="https://discord.gg/9tET4gQPV4"><img src="https://img.shields.io/badge/Join%20the%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Discord"></a>
</p>

[Deutsch](https://zdoc.app/de/lusor-ai/lusor) | 
[English](README.md) | 
[Español](https://zdoc.app/es/lusor-ai/lusor) | 
[Français](https://zdoc.app/fr/lusor-ai/lusor) | 
[日本語](https://zdoc.app/ja/lusor-ai/lusor) | 
[한국어](README.ko.md) | 
[Português](https://zdoc.app/pt/lusor-ai/lusor) | 
[Русский](https://zdoc.app/ru/lusor-ai/lusor) | 
**简体中文**

**通过 Claude、ChatGPT、Cursor、Codex、Grok、Hermes、Pi，或直接使用 `@lusor/sdk` 与 `npx lusor-ai` 驱动真实的 iPhone 和 Android 应用。** 模拟器只能测试你自己开发的应用，而 Lusor 运行的是用户日常真正使用的应用。iOS 模拟器只能运行本地自行编译的应用，无法安装 App Store 应用，也没有真实登录态；Lusor 可以在你自己的手机或云端 Lusor Phone 上抓取、爬取并操作真实的 iOS 和 Android 应用。流程固定时运行确定性的 `phone.*` 脚本，页面变化时自动回退到 AI 代理，还可以通过 CDP 将 Playwright 连接到 Android 上的 Chrome。

| 快速入口 | 命令或地址 |
| --- | --- |
| 本地 CLI | `npx lusor-ai` |
| 远程 MCP | `https://mcp.lusor.ai/mcp` |
| Kits 与 App Skills | `npx skills add lusor-ai/lusor` |

- **本地 Android CLI。** 通过 Wi-Fi（`adb connect` 或无线调试）、USB `adb` 或 Android 模拟器直接运行 `npx lusor-ai`，无需 Mac，也无需 Lusor 账号。
- **本地 iPhone CLI。** 在本地控制 iPhone 运行 `npx lusor-ai` 需要配备 Xcode 的 Mac，用于运行 Lusor WebDriverAgent 运行器，并通过隔离隧道（`--wda-url`）、USB `iproxy` 或 iOS 模拟器连接。
- **iOS 27 个人 iPhone 配对。** 通过 TestFlight 测试版应用无需电脑即可经由 Wi-Fi 配对 iPhone，需要 Lusor 账号。iOS 17 至 26 请通过 Lusor for Mac 配对。
- **Lusor Cloud 云手机。** 托管的 Cloud Android 云手机（每台 $40/月）无需本地硬件，需要 Lusor 账号和对应套餐。
- **Lusor Earn（试点候补名单）。** 如果你想将闲置手机或手机机架接入试点计划，请在 [lusor.ai/earn](https://lusor.ai/earn) 提交申请。本地 CLI 工具绝不会自动登记你的手机。
- **按需开启的本地录屏。** 仅当你显式传入 `--record` 时，本地 CLI 才会录制视频，并将 `recording.mp4` 和 `steps.json` 保存在本机。
- **AndroidWorld 基准测试。** 2026 年 11 月 9 日的 Lusor 生产构建在 AndroidWorld 上取得 Mobilerun 评分器 116/116、Google 原始评分器 114/116 的成绩，单任务耗时中位数为 48.2 秒，全部任务模型总成本为 $2.95。详见 [AndroidWorld 评测结果](https://lusor.ai/benchmarks/androidworld)。本仓库中的开源 CLI 和本地运行器尚未进行基准测试。

[文档](https://docs.lusor.ai) · [llms.txt](https://docs.lusor.ai/llms.txt) · [Earn](https://lusor.ai/earn) · [Lusor 与其他工具对比](#lusor-与其他工具对比)

欢迎为本仓库点亮 Star，随时关注最新更新。

## 用 AI 代理一键配置（1 条提示词）

将下面这段提示词粘贴到 Claude Code、Codex、Cursor、ChatGPT、Grok、Hermes、OpenCode 或 Pi 中即可开始：

```text
帮我为 iPhone 或 Android 配置 Lusor。请阅读 https://lusor.ai/agent-onboarding/SKILL.md，指导我通过本地 CLI 或 Lusor MCP 连接手机，然后读取一次“设置”(Settings) 页面以验证连接成功。在修改任何配置或消耗积分之前，请先向我确认。
```

完整配置指南：[onboarding.md](onboarding.md) · [lusor.ai/agent-onboarding/SKILL.md](https://lusor.ai/agent-onboarding/SKILL.md)

## 基于 Pi 构建

Lusor 运行在 [Pi](https://pi.dev) 编程代理运行时（`@earendil-works/pi-coding-agent`）之上。共享的 `InteractEngine` 核心层将编程代理、`@lusor/sdk` 和 `npx lusor-ai` 统一连接到确定性 `phone.*` 脚本、代际 `{ ref, seq }` 快照引用，以及真实的 Android 与 iPhone 驱动。架构详解请阅读 [lusor.ai/blog/built-on-pi](https://lusor.ai/blog/built-on-pi)。

```text
编程代理 / @lusor/sdk / npx lusor-ai
  -> Pi 代理循环 + InteractEngine 核心层
  -> phone.* 脚本 + 代际 { ref, seq } 快照引用
  -> Android 驱动 (Wi-Fi, USB, 模拟器) | iPhone 驱动 (隔离隧道 WDA, USB, 模拟器)
  -> 或 Lusor Cloud (托管 Android/iPhone, Vault, SMS/Mail, Lusor Internet)
```

## 在自己的手机上快速开始（无需注册）

无需 Lusor 账号即可在本地控制真实手机。本地控制支持 Android 的 Wi-Fi（`adb connect` 和无线调试）、USB `adb` 与 Android 模拟器，以及 iPhone 的隔离隧道 WebDriverAgent（`--wda-url`，例如加密 CoreDevice 隧道或 SSH 回环转发）、USB `iproxy` 与 iOS 模拟器。

```bash
# 1. 列出已连接的 Android 手机和 iPhone WDA 运行器
npx lusor-ai devices

# 2. 将应用页面读取为 Markdown（无需模型 API Key）
npx lusor-ai scrape app://settings --formats markdown

# 3. 使用代际 { ref, seq } 快照引用读取屏幕元素并点击指定引用
ID=$(npx lusor-ai interact app://settings --direct '[{"type":"state"}]' | jq -r .id)
npx lusor-ai interact --id "$ID" --direct '{"type":"tap","ref":"e2","seq":1}' --formats markdown
npx lusor-ai interact --id "$ID" --stop
```

`npx lusor-ai devices` 输出示例：

```json
[
  {
    "serial": "emulator-5554",
    "state": "device",
    "model": "sdk_gphone64_arm64",
    "product": "sdk_gphone64_arm64",
    "device": "emu64a"
  }
]
```

`npx lusor-ai scrape app://settings --formats markdown` 输出示例：

```json
{
  "status": "completed",
  "markdown": "# Settings\n- **Network & internet**: Mobile, Wi-Fi, hotspot\n- **Connected devices**: Bluetooth, pairing\n- **Apps**: Assistant, recent apps, default apps\n- **Battery**: 100%\n- **Display & touch**: Dark theme, font size, brightness",
  "metadata": {
    "url": "app://settings",
    "sourceURL": "app://settings",
    "title": "Settings",
    "app": "com.android.settings",
    "screensRead": 2,
    "reachedEnd": true,
    "durationMs": 4120
  },
  "error": null
}
```

### 将 Lusor 添加到你的编程代理

一条命令将所有 Lusor Kits 与 App Skills 安装到你的编程代理中：

```bash
npx skills add lusor-ai/lusor
```

通过 `https://mcp.lusor.ai/mcp` 的 Lusor MCP 服务器将手机接入 AI 应用（使用你的 Lusor 账号登录授权，AI 应用不会接触到密钥），或者从 [`packages/pi`](packages/pi) 安装 MIT 开源的 Pi 扩展 `@lusor/pi-phone-use`。

| 应用 | 添加 Lusor |
| --- | --- |
| [Claude Code](https://docs.lusor.ai/connect/claude) | `claude mcp add --transport http lusor https://mcp.lusor.ai/mcp` |
| [Codex](https://docs.lusor.ai/connect/codex) | `codex mcp add lusor --url https://mcp.lusor.ai/mcp`，然后运行 `codex mcp login lusor` |
| [Pi](https://docs.lusor.ai/connect/pi) | `pi mcp add lusor --url https://mcp.lusor.ai/mcp`，然后运行 `pi mcp login lusor`（或使用 `@lusor/pi-phone-use`） |
| [Hermes](https://docs.lusor.ai/connect/hermes) | `hermes mcp add --url https://mcp.lusor.ai/mcp --auth oauth lusor` |
| [Cursor](https://docs.lusor.ai/connect/cursor) | [将 Lusor 添加到 Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=lusor&config=eyJ1cmwiOiJodHRwczovL21jcC5sdXNvci5haS9tY3AifQ==) |
| [Claude](https://docs.lusor.ai/connect/claude)、[ChatGPT](https://docs.lusor.ai/connect/chatgpt)、[Grok](https://docs.lusor.ai/connect/grok) | 使用 `https://mcp.lusor.ai/mcp` 添加自定义连接器 |

如果编程代理需要直接阅读文档，请将其指向 [docs.lusor.ai/llms.txt](https://docs.lusor.ai/llms.txt) 和 [面向 AI 代理的文档](https://docs.lusor.ai/connect/for-agents)。

---

## Lusor Kits 与 App Skills

本仓库将移动端自动化知识划分为两个采用 MIT 协议的层次：

- **App Skills ([`skills/`](skills))。** 精简的按应用组织的导航手册，告诉代理某个应用里的控件位置、可靠操作步骤以及需要避开的陷阱。
- **Lusor Kits ([`kits/`](kits))。** 面向结果的可运行任务包，结合确定性 `phone.*` 脚本、页面偏离时的 Pi 代理回退、声明式能力权限与暂停闸门、JSON Schema (`output.schema.json`)，以及经过验证的真机输出示例 (`sample-output.json`)。

### 可用 Kits

| Kit | 权限 | 暂停闸门 | 返回内容 |
| --- | --- | --- | --- |
| [`mobile-qa-checkout`](kits/mobile-qa-checkout) | `read`, `act` | 除非明确要求，否则在点击 Finish 前暂停于 Checkout Overview 页面 | 商品明细、商品小计、税费、订单总额、`finishVisible` 与 `finishTapped` |
| [`amazon-price-compare`](kits/amazon-price-compare) | `read` | 只读；除非明确要求，否则绝不加购或下单 | Buy Box 价格、标价、评分、评论数，以及排序后的全新/二手报价 |
| [`airbnb-stay-finder`](kits/airbnb-stay-finder) | `read` | 只读；除非明确要求，否则绝不预订或向房东发消息 | 低于每晚预算上限的排序房源，含显示总价与每晚价格 |
| [`tiktok-video-research`](kits/tiktok-video-research) | `read` | 只读；除非明确要求，否则绝不点赞、评论或关注 | 创作者名称、文案、互动数据、赞助标记与结构化要点 |
| [`social-trend-to-mobile-action`](kits/social-trend-to-mobile-action) | `read`, `act` | 只读主页检查；除非明确要求，否则绝不订阅、关注、点赞、评论或私信 | 排序后的 `/v1/search` 视频发现、头部创作者筛选与原生频道/主页详情（`writeActionExecuted: false`） |
| [`authenticated-purchase`](kits/authenticated-purchase) | `read`, `act`, `transact` | 下单前进入提示引导的人工审批检查点（`awaiting_human`），运行器在发送 `approve` 前校验 `MAX_TOTAL_USD`；Vault 密钥永不进入模型上下文 | 订单回执摘要、商品价格、税费、总价、审批状态与录屏引用 |

### 使用 `@lusor/sdk` 2.1.0 分级执行

优先使用快速的确定性 `phone.*` 脚本和代际 `{ ref, seq }` 快照引用。如果屏幕在步骤中途发生变化，`StaleRefError` 会拦截过期点击，让脚本重新调用 `phone.snapshot()`。如果界面结构超出脚本的处理范围，则直接在同一任务 ID 上将当前实时会话移交给 Pi 代理继续完成。

```ts
import Lusor from "@lusor/sdk";

const lusor = new Lusor({ apiKey: process.env.LUSOR_API_KEY! });

const checkoutSchema = {
  type: "object",
  properties: {
    status: { type: "string" },
    itemTotalUsd: { type: "number" },
    taxUsd: { type: "number" },
    totalUsd: { type: "number" },
    finishVisible: { type: "boolean" },
    finishTapped: { type: "boolean" },
  },
  required: ["status", "itemTotalUsd", "taxUsd", "totalUsd", "finishVisible", "finishTapped"],
};

const code = `
  const labelOf = (el) => String(el.text || el.desc || "");
  async function tapRef(pattern) {
    const snap = await phone.snapshot();
    const target = snap.elements.find((el) => pattern.test(labelOf(el)));
    if (!target?.ref) throw new Error("Missing element: " + pattern);
    try {
      await phone.tap({ ref: target.ref, seq: snap.seq });
    } catch (err) {
      if (!String(err?.message ?? "").startsWith("StaleRefError:")) throw err;
      const fresh = await phone.snapshot();
      const updated = fresh.elements.find((el) => pattern.test(labelOf(el)));
      if (!updated?.ref) throw err;
      await phone.tap({ ref: updated.ref, seq: fresh.seq });
    }
  }
  await tapRef(/add to cart/i);
  await tapRef(/cart/i);
  await tapRef(/checkout/i);
  const overview = await phone.snapshot();
  const finishVisible = overview.elements.some((el) => /finish/i.test(labelOf(el)));
  return JSON.stringify({ status: finishVisible ? "passed_to_overview" : "failed", finishVisible, finishTapped: false });
`;

const turn = await lusor.interact("app://com.swaglabsmobileapp", {
  freshLaunch: true,
  code,
  formats: ["markdown"],
});

try {
  let scriptResult: { status?: string } | null = null;
  if (typeof turn.output === "string") {
    try {
      scriptResult = JSON.parse(turn.output) as { status?: string };
    } catch {
      scriptResult = null;
    }
  }

  if (!turn.success || turn.status !== "completed" || scriptResult?.status !== "passed_to_overview") {
    const fallback = await lusor.interact(turn.id, {
      prompt: "Continue to Checkout Overview, read item totals and tax, and stop before tapping Finish.",
      formats: [{ type: "json", schema: checkoutSchema }],
    });
    console.log(fallback.data?.json);
  } else {
    console.log(scriptResult);
  }
} finally {
  await lusor.stopInteraction(turn.id).catch(() => undefined);
}
```

完整的 [`mobile-qa-checkout`](kits/mobile-qa-checkout) Kit 运行器会在到达 Overview 前自动填写 Swag Labs 结账信息，其真机验证输出位于 [`kits/mobile-qa-checkout/sample-output.json`](kits/mobile-qa-checkout/sample-output.json)：

```json
{
  "status": "passed_to_overview",
  "app": "com.swaglabsmobileapp",
  "items": [
    {
      "name": "Sauce Labs Backpack",
      "unitPriceUsd": 29.99,
      "quantity": 1
    },
    {
      "name": "Sauce Labs Bike Light",
      "unitPriceUsd": 9.99,
      "quantity": 1
    }
  ],
  "itemTotalUsd": 39.98,
  "taxUsd": 3.2,
  "totalUsd": 43.18,
  "finishVisible": true,
  "finishTapped": false,
  "fallbackUsed": false
}
```

---

## 更多真机演示

以下剪辑后的 iPhone 演示视频将原始运行的脱敏步骤摘录与独立的 Kit 示例输出配套展示。本地运行时传入 `--record`，会在 `recording.mp4` 同目录生成动作轨迹文件 `steps.json`。

### TikTok 创业营销搜索

Lusor 在 TikTok 中搜索创业营销技巧并观看视频。

https://github.com/user-attachments/assets/9ab62e8a-730e-4e4d-b339-a67a0677f424

[Kit 运行脚本](kits/tiktok-video-research/run.ts) · [Kit 示例输出](kits/tiktok-video-research/sample-output.json) · [脱敏运行步骤](kits/tiktok-video-research/sample-steps.json)

### Airbnb 里斯本阿尔法玛住宿搜索

Lusor 以 4 倍速在 Airbnb 上搜索里斯本阿尔法玛区每晚 $180 以内的房源。独立的 Kit 示例使用每晚 $120 上限。

https://github.com/user-attachments/assets/d912aba7-9e8c-4021-989f-c1b9d491700b

[Kit 运行脚本](kits/airbnb-stay-finder/run.ts) · [Kit 示例输出](kits/airbnb-stay-finder/sample-output.json) · [脱敏运行步骤](kits/airbnb-stay-finder/sample-steps.json)

---

## 为什么选择 Lusor

- **AndroidWorld 116/116。** 在涵盖 20 款 Android 应用、共 116 个任务的 Google Research 基准测试中，使用 Mobilerun 分支评分器取得满分。该成绩测自 2026 年 11 月 9 日的 Lusor 生产构建，本仓库的开源 CLI 与本地运行器尚未进行基准测试。[查看结果](https://lusor.ai/benchmarks/androidworld)
- **单任务中位耗时 48.2 秒，全部 116 个任务模型总成本 $2.95。** 统计自 2026 年 11 月 9 日完整生产评测，包含所有辅助检查的模型调用费用。
- **前缀友好的提示词缓存（Prompt Caching）。** 固定块上下文裁剪策略会完整保留最近 2 次 UI 读取和最新 1 张截图，并将更早的读取记录（每次 8 次 UI 读取或 2 张截图）压缩为简短文本摘要，让长流程任务持续命中模型提示词缓存。
- **人工介入与 Vault 密钥隔离。** 代理在遇到歧义决策时通过 `request_human` 暂停，在需要密码或双因素验证码时通过 `request_secret` 暂停。在 Lusor Cloud 会话中，保存在 Lusor Vault 或 1Password `secrets` 中的凭证会通过 `type_secret` 直接输入到手机输入框，绝不进入模型上下文。
- **零本地遥测。** `npx lusor-ai` 与 `@lusor/local` 不包含任何统计 SDK、使用量信标或后台上报请求。本地任务运行仅与你连接的手机和你自己的模型提供商通信，其他外部网络调用仅在你显式安装技能或选择 `--cloud` 时发生。
- **自有手机或云手机随心选择。** 既可以在你自己的 Android 或 iPhone 上本地运行，也可以按需开通托管在云端的 Lusor Phone。
- **确定性脚本与代理回退结合。** 页面可预测时执行带代际 `{ ref, seq }` 引用的 `phone.*` 代码轮次，界面发生变化时无缝切换至 Pi 代理轮次。
- **一次配置，打通七大 AI 应用。** 通过 MCP 接入 Claude、ChatGPT、Cursor、Codex、Grok、Hermes 或 Pi，或用 `npx skills add lusor-ai/lusor` 一键安装 Kits 和 App Skills。

---

## Lusor 与其他工具对比

| 框架 | Android + iOS 原生控件树（无 Mirroring 绑定） | Pi 代理 + `phone.*` 脚本 + `{ ref, seq }` | 结构化应用抓取（`scrape`/`crawl`/`map`）与视频 | 提示词缓存循环、`request_human` 与 Vault | 零本地遥测 | 真机云手机 + 代理 IP / 短信 / 邮箱 |
| --- | --- | --- | --- | --- | --- | --- |
| **Lusor** | ✓ 支持 Android（`adb` Wi-Fi、USB、模拟器）与 iOS（WDA 隧道、USB、模拟器）原生 UI 树，并提供 iOS 27 Wi-Fi 配对。 | ✓ 内置 Pi 运行时与 `codemode`、扁平 `phone.*` 脚本，以及 Android 与 iOS 代际 `{ ref, seq }` 引用（`StaleRefError`）。 | ✓ 本地支持 `scrape`、`crawl` 与 `--formats video`（iOS ReplayKit H.264 + 应用音频，Android 视频片段）；Cloud 增加 `map` 与视频 `search()`。 | ✓ 面向提示词缓存的固定块上下文裁剪、`request_human` / `request_secret` 暂停协议，以及 Cloud Vault / 1Password `type_secret` 隔离。 | ✓ `npx lusor-ai` 与 `@lusor/local` 无任何统计 SDK 或后台上报信标。 | ✓ 托管 Android 与 iPhone 真机集群、地区/轮换/静态 IP 与自备 SOCKS5、真实美国短信手机号与 Agent Mail。 |
| **`phone-harness`** | 部分。Android 通过 `adb` 控制；本地 iPhone 依赖 macOS iPhone Mirroring 或实验性 AirPlay/蓝牙 BetterMirroring 结合 OCR/截图。 | ✗ 供外部代理调用的 Python 辅助 CLI（`screenshot()`、`tap()`、`find_text()`）；无内置代理运行时或代际 `{ ref, seq }` 引用。 | ✗ 仅支持截屏与 OCR/视觉识别；无 `scrape`、`crawl`、`map` 或音视频提取。 | ✗ 无提示词缓存裁剪循环、`request_human` / `request_secret` 暂停协议或隔离凭证 Vault。 | ✗ 默认开启可退出的产品统计 CLI 遥测（设置 `DO_NOT_TRACK=1` 可关闭；云端调用会发送 `X-Install-Id`）。 | 部分。提供托管云端 Android 模拟器与 iPhone 及可选 eSIM；无 Agent Mail 或内置单机代理路由。 |
| **Glasshand** | ✗ 闭源托管 iPhone 与 Mac 租用 API，仅通过 HTTPS REST、控制 WebSocket 与 JPEG 截图操作（无 Android，无本地开源驱动）。 | ✗ 面向外部代理的 HTTPS REST / WebSocket 设备租用 API；无内嵌代理运行时、确定性 `phone.*` 脚本或 `{ ref, seq }` 引用。 | ✗ 仅提供托管设备控制与 JPEG 截图 API；无 `scrape`、`crawl`、`map` 或视频读取。 | ✗ 无代理循环、提示词缓存裁剪、`request_human` 暂停工具或隔离凭证 Vault。 | ✗ 仅为闭源托管服务；无本地开源 CLI。 | 部分。提供托管独占 iPhone 与 Mac 及可选 eSIM/短信；无 Cloud Android、Agent Mail 或单机代理路由。 |
| **Callstack `agent-device`** | ✓ 支持 Android 与 iOS 真机、模拟器的原生无障碍树。 | 部分。通过 CLI、MCP 和 Node API 提供 `@e2` 引用、`--settle` 差异比对与 `.ad` / Maestro YAML 回放；无代理运行时或代际 `seq` 校验。 | 部分。支持会话录屏（`record` / `--record-video`）；无 `scrape`、`crawl`、`map` 或结构化应用数据提取。 | ✗ 仅限设备驱动层；无代理循环、提示词缓存裁剪、`request_human` 或 Vault。 | ✓ 本地开源 CLI、MCP 服务器与 Node 客户端，无内置使用量遥测。 | 部分。第三方直连插件（如 TestMu AI）支持托管真机与虚拟设备，DeviceRouter（抢先体验）路由虚拟模拟器；无内置代理 IP、短信或邮箱。 |
| **Mobilerun (`droidrun/mobilerun`)** | ✓ 支持原生 Android（Portal 无障碍服务）与 iOS 驱动。 | 部分。支持自定义 Python 扩展（`@tool`）、`phone.tap_text()` / `agent.do()`，以及带代理接管的屏幕指纹 JSONL 宏回放；无 Pi 运行时、codemode REPL 或 `{ ref, seq }` 引用。 | 部分。支持基于提示词的 Pydantic `output_schema=` 提取；无 `scrape`、`crawl`、`map` 或视频读取。 | 部分。`mobilerun-agents` v0.2.5 在非标记提供商（不含 Claude）上保持近期屏幕可缓存，并提供 `request_user_action` 验证码暂停与凭证脱敏，但不支持固定块屏幕裁剪或机端直接输入 `request_secret`。 | ✗ 默认开启可退出的使用量遥测（设置 `DO_NOT_TRACK=1` 可退出）。 | 部分。提供托管 Cloud Android 与 iOS 集群、托管 Connect 与自备 SOCKS5 代理（含 `smartIp`）及 `Mailboxes`；无内置真实美国短信手机号。 |
| **Mobile Next `mobile-mcp`** | ✓ 支持原生 Android（`adb`）与 iOS（`WDA` / `simctl`）无障碍树及截图。 | ✗ 专注坐标点击与元素引用的轻量 MCP 服务器；无代理运行时、确定性脚本 SDK 或代际 `seq` 校验。 | 部分。支持保存录屏（`mobile_start_screen_recording`）、日志与崩溃报告；无 `scrape`、`crawl`、`map` 或结构化应用数据提取。 | ✗ 无状态 MCP 设备桥接层；无代理循环、提示词缓存裁剪、`request_human` 或 Vault。 | ✗ 默认收集匿名使用量遥测（可通过 `MOBILEMCP_DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` 退出）。 | 部分。可选 Mobile Next Cloud 提供托管真机 iOS 与 Android 设备；无内置单机代理 IP、短信或 Agent Mail。 |
| **Midscene.js** | ✗ 在 Android 与 iOS 上仅使用纯视觉截图控制，按设计跳过无障碍树与选择器。 | ✗ YAML 与 JavaScript 视觉端到端运行器（`act`、`tap`、`query`）；无 Pi 运行时、`phone.*` 脚本或 `{ ref, seq }` 引用。 | 部分。`query()` 可读取单个可见屏幕；无 `scrape`、`crawl`、`map` 或视频读取。 | ✗ 端到端测试运行器，无固定块提示词缓存裁剪、`request_human` 或 Vault 隔离。 | ✓ 调用用户自配视觉模型的本地开源运行器。 | ✗ 仅限本地设备与模拟器；无托管云手机集群、代理 IP、短信或邮箱。 |
| **Minitap `mobile-use`** | 部分。本地环境支持 Android 设备与模拟器（含仅支持 Android 的 Docker 快速启动）以及 macOS 上基于 `fb-idb` 的 iOS 模拟器，不支持本地真实 iPhone。 | ✗ Python LangGraph 自然语言代理循环；无确定性 `phone.*` SDK 或 `{ ref, seq }` 引用。 | 部分。支持基于提示词的 `--output-description` JSON 输出；无 `scrape`、`crawl`、`map` 或视频读取。 | ✗ 无固定块提示词缓存裁剪、`request_human` / `request_secret` 暂停流程或 Vault 隔离。 | ✗ 内置可退出的使用量遥测（设置 `MOBILE_USE_TELEMETRY_ENABLED=false` 可关闭）。 | 部分。提供可选托管云设备；无内置 Agent Mail 或单机代理 IP 与短信套件。 |

如果你的主要需求是自有应用的 QA 与端到端测试，可以选择 `agent-device` 或 Midscene.js；只需要极简 MCP 设备桥接时选 `mobile-mcp`；只需要通过 HTTP 租用 Mac 或 iPhone 时选 Glasshand。如果你想在同一套技术栈里同时拥有带提示词缓存裁剪的闭环 Pi 代理、带代际引用的确定性 `phone.*` 脚本、结构化应用抓取与视频读取、Vault 隔离的人工交接、零本地遥测，以及可选的真机云手机，请选择 Lusor。

---

## Lusor Cloud 功能

Lusor Cloud ([app.lusor.ai](https://app.lusor.ai)) 提供托管 Android 与 iPhone 真机集群、个人手机配对以及完整的 Lusor API。

| 能力 | 已上线功能 |
| --- | --- |
| [**Vault 与 1Password `secrets`**](https://docs.lusor.ai/agents/answer-the-agent#use-saved-secrets) | 在 Lusor Vault 中保存工作区凭证，或连接 1Password 服务账号。在 `secrets` 中仅传入密钥名称（例如 `["amazon.email", "amazon.password"]`），Lusor 会将密码与一次性验证码直接输入手机输入框，密钥值绝不进入模型上下文。 |
| [**短信手机号与 Agent Mail**](https://docs.lusor.ai/phones/phone-numbers-and-email) | 提供真实的非 VoIP 美国接收手机号（`real_sim`）、`voip` 号码与 Agent Mail 邮箱，通过工作区 API 读取收到的短信和邮件。 |
| [**Lusor Internet 与 GPS**](https://docs.lusor.ai/phones/internet-and-static-ip) | 按国家、州/省、城市、住宅或移动网络及 ASN 指定单机出口 IP。支持按需或定时轮换 IP、持久静态 IP、在 Lusor 应用中配置自备 SOCKS5 代理，以及 [GPS 定位与时区](https://docs.lusor.ai/phones/location-and-timezone) 控制。 |
| [**Live View、录屏回放与 `awaiting_human`**](https://docs.lusor.ai/phones/live-view) | 在套餐与设备支持时，可通过只读的 `liveViewUrl` 链接实时观看任务画面。关联的 WebRTC 流 API 适用于用户自行配对的手机，使用 API Key 调用托管手机的原始 WebRTC 流接口会返回 `403`。支持回放视频录像与操作时间线，并可在 `awaiting_human`（`hitl_requested`）状态暂停运行，等待人工通过 `session.answer()` 或 Lusor 应用回复。 |
| [**预算上限与锁屏密码拦截**](https://docs.lusor.ai/billing/credits-and-minutes) | 在 `agent()` 任务中设置 `maxCredits`，统一限制 AI 调用、云手机时长与录屏的总消耗（`stopReason: "credit_limit_reached"`）。遇到锁屏密码与 Face ID 弹窗时自动拒绝，绝不尝试输入（`passcode_prompt` 与 `haltOnInterruption`）。 |
| [**应用数据 API 与持久化代理**](https://docs.lusor.ai/core/overview) | 单次调用即可运行 `agent()`、`scrape()`、`map()`、`crawl()`、`interact()`（支持 code、direct 与 prompt 轮次）、结构化 JSON Schema 输出及具名持久化代理。视频应用 `search()` 对已开通权限的工作区可用；未开通的工作区将返回 `unsupported_format`。 |
| [**Lusor 云手机与个人设备配对**](https://docs.lusor.ai/help/lusor-phones) | 提供托管 Cloud Android 与 Cloud iPhone 实例，以及通过 TestFlight 测试版应用配对个人 iPhone（iOS 17+，iOS 27 无需电脑，iOS 17 至 26 通过 Lusor for Mac）和通过 Lusor Launcher 配对个人 Android 手机。 |

### Cloud SDK 快速开始

在 [app.lusor.ai](https://app.lusor.ai) 的 **API keys** 页面创建密钥，在 **Phones** 页面连接一台手机，然后安装 `@lusor/sdk`：

```bash
npm install @lusor/sdk
export LUSOR_API_KEY="lusor_..."
```

```ts
import Lusor from "@lusor/sdk";

const lusor = new Lusor({ apiKey: process.env.LUSOR_API_KEY! });

const task = await lusor.agent({
  prompt: "Open Settings, open About, and read the OS version and model.",
  maxCredits: 100,
  schema: {
    type: "object",
    properties: {
      version: { type: "string" },
      model: { type: "string" },
    },
    required: ["version", "model"],
  },
});

console.log(task.status, task.data, task.recordingUrl);
```

<details>
<summary>使用 curl 调用同一接口</summary>

```bash
# 1. 在工作区手机上启动任务
TASK_ID=$(curl -sS https://api.lusor.ai/v1/agent \
  -H "X-Api-Key: $LUSOR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Open Settings, open About, and read the OS version and model.",
    "maxCredits": 100
  }' | jq -r .id)

# 2. 查询任务状态与输出结果
curl -sS "https://api.lusor.ai/v1/agent/$TASK_ID" \
  -H "X-Api-Key: $LUSOR_API_KEY"
```

</details>

关于 `scrape()`、`map()`、`crawl()`、`interact()`、`lusor.device(id)`、具名持久化代理（`agents.create` 与 `agents.turns.create`）以及 `phone.sessions.create()` 中的 Vault `secrets`，请查看 [`packages/sdk/README.md`](packages/sdk/README.md)。可直接运行的 npm 示例项目位于 [`examples`](examples) 和 [`kits`](kits)。

---

## 我需要哪一种 Lusor？

| 你的目标 | 推荐方案 | 从这里开始 |
| --- | --- | --- |
| 不注册 Lusor 账号，用自己的模型密钥在自有 Android 或 iPhone 上本地运行 | 本仓库中的 `npx lusor-ai` 与 Lusor Local | [在自己的手机上快速开始](#在自己的手机上快速开始无需注册) |
| 用确定性 `phone.*` 脚本与 Pi 代理回退运行可复现任务 | Lusor Kits 与 `@lusor/sdk` 2.1.0 | [Lusor Kits 与 App Skills](#lusor-kits-与-app-skills) |
| 让代理在你的个人 iPhone 上执行任务 | TestFlight 上的 Lusor iPhone 应用（iOS 17+，iOS 27 无需电脑，iOS 17 至 26 使用 Lusor for Mac） | [加入 TestFlight 测试](https://testflight.apple.com/join/uk1zgamU) · [安装 iPhone 应用](https://docs.lusor.ai/help/install-the-iphone-app) · [连接你的 iPhone](https://docs.lusor.ai/help/connect-your-iphone) |
| 让代理在你的个人 Android 手机上执行任务 | 安装在手机上的 Lusor Launcher | [连接你的 Android 手机](https://docs.lusor.ai/help/connect-your-android) |
| 开通带 Vault、短信/邮箱和 Lusor Internet 的托管云手机 | [app.lusor.ai](https://app.lusor.ai) 上的 Lusor Cloud | [Lusor Cloud 功能](#lusor-cloud-功能) |
| 在 Claude、ChatGPT、Cursor、Codex、Grok、Hermes 或 Pi 中使用手机 | Lusor MCP 服务器或 `@lusor/pi-phone-use` | [将 Lusor 添加到你的编程代理](#将-lusor-添加到你的编程代理) |

## 开源版与 Lusor Cloud 对比

| 模块 | 本仓库开源部分（MIT、BSD-3-Clause） | Lusor Cloud（[app.lusor.ai](https://app.lusor.ai)） |
| --- | --- | --- |
| CLI、SDK 与 Kits | `npx lusor-ai` CLI (MIT)、`@lusor/sdk` (MIT)、Python `lusor` SDK (MIT)、`@lusor/pi-phone-use` (MIT)、`kits/` (MIT)、`skills/` (MIT)、`examples/` (MIT) | 托管 Lusor API 与 MCP 服务器 |
| 手机连接 | 本地 Android（Wi-Fi `adb connect` 与无线调试、USB `adb`、Android 模拟器）；本地 iPhone（隔离隧道 WDA `--wda-url`、USB `iproxy`、iOS 模拟器）；`--cloud` 客户端 | 托管 Cloud Android 与 Cloud iPhone 集群，以及通过 TestFlight iPhone 应用、Lusor for Mac 和 Lusor Launcher 实现免 Xcode 配对 |
| 屏幕读取与爬取 | 本地 UI 树读取（`--read tree`）、自备密钥 `--read hybrid` 与 `--read screen`、多页面 Android 爬取（`packages/local`），以及中性的开源屏幕检查默认值 | 调优后的混合屏幕读取、`map` 应用索引，以及跨视频应用的 `search` |
| 视频与录屏 | 本地 `recording.mp4` 与 `steps.json`（`--record`）、iPhone ReplayKit H.264 与应用音频流，以及单机自备密钥的 `scrape`、`crawl`、`interact --formats video` | 托管 WebRTC Live View、云端视频回放，以及大规模实时多机视频抓取 |
| 密钥、消息与网络 | 本地 Chrome Playwright CDP（`lusor browser`）、Herdr Mod 与 Layout、Rex 手机面板（`lusor rex`） | Lusor Vault 与 1Password `secrets`、真实非 VoIP 美国短信手机号、Agent Mail 邮箱、Lusor Internet（地区、轮换、持久 IP、自备 SOCKS5）、GPS 控制、`maxCredits` 与工作区计费 |

---

## 在本地手机上运行（Android 或 iPhone）

Lusor Local 直接在你的电脑上驱动你自己的手机执行代理任务、抓取、爬取和 `interact` 交互轮次。它使用你自己的 API Key 调用你配置的模型提供商，无需 Lusor 账号。

环境要求：

- **运行时。** Node 22.19 及以上，或 [Bun](https://bun.sh)。使用 Bun 时运行 `bunx --bun lusor-ai`。如需全局安装 `lusor` 命令，运行 `npm install -g lusor-ai`。
- **Android。** 确保 `adb` 在 `PATH` 中，并通过 Wi-Fi（`adb connect` 或无线调试）、USB `adb` 或 Android 模拟器连接手机。
- **iPhone。** 需要配备 Xcode 的 Mac 来运行 [`apps/ios-wda`](apps/ios-wda) 中的 Lusor WebDriverAgent 运行器，并通过隔离隧道（`--wda-url`，例如加密 CoreDevice 隧道或 SSH 回环转发）、USB `iproxy` 或 iOS 模拟器连接。
- **代理运行所需的模型密钥。** `run` 和 `interact --prompt` 需要模型密钥。默认模型为 `deepseek/deepseek-flash`（`DEEPSEEK_API_KEY`）。可通过 `--model` 切换其他提供商，例如配合 `ANTHROPIC_API_KEY` 使用 `anthropic/claude-sonnet-4-6`。

```bash
export DEEPSEEK_API_KEY="sk-..."

# 运行代理任务并在本地保存 recording.mp4 与 steps.json
npx lusor-ai run "Open Settings and tell me which Android version this phone runs." --record

# 将截图和 UI 树发送给你自己的视觉模型
export ANTHROPIC_API_KEY="sk-ant-..."
npx lusor-ai run "Which colour is the Settings icon?" --read hybrid --model anthropic/claude-sonnet-4-6

# 将应用页面读取为 Markdown 并保存截图
npx lusor-ai scrape app://settings --read hybrid --formats markdown,screenshot

# 爬取“设置”及其前两项打开的子页面
npx lusor-ai crawl app://settings --limit 3

# 使用自己的视觉模型和兼容 Whisper 的转写服务观看 5 条 TikTok 视频
export OPENAI_API_KEY="sk-..."
npx lusor-ai crawl app://tiktok --formats video --limit 5

# 为 Playwright 转发 Android 手机上的 Chrome DevTools Protocol
npx lusor-ai browser

# 将转发固定在指定本地端口，而非随机临时端口
npx lusor-ai browser --port 9222
```

`devices` 会输出已连接手机的 JSON 数组，无连接设备时输出 `[]`。如果缺少 `adb` 且没有响应的 iPhone 运行器，它会输出结构化错误并以退出码 2 退出。`run`、`scrape`、`crawl` 和 `interact` 每次输出单个 JSON 对象，成功返回 0，失败返回 1，运行前拒绝返回 2。仅连接一台手机时可以省略 `--device`。完整参数、视频抓取选项、本地 `interact --code` 与 `--direct` 轮次，以及 macOS 上的 `lusor rex` 实时面板，请参阅 [`packages/cli/README.md`](packages/cli/README.md)。

本地运行仅在传入 `--record` 时录制视频，并将 `recording.mp4` 和 `steps.json` 保存在 `./lusor-artifacts/sessions/<session id>/`（或 `--artifacts <dir>`）下。录屏文件始终留在你的电脑本地，绝不上传至 Lusor；只有你主动配置并选择发送的屏幕内容、视频帧与应用音频会发送给你自己的模型、视觉与转写提供商。

### iPhone 与 iOS 模拟器

Lusor Local 通过 [`apps/ios-wda`](apps/ios-wda) 中的 Lusor WebDriverAgent 运行器控制 iPhone 或 iOS 模拟器。

1. 在装有 Xcode 的 Mac 上，按照 [`apps/ios-wda/README.md`](apps/ios-wda/README.md) 中的命令构建运行器，并使用 `xcodebuild test-without-building` 启动。
2. 通过隔离隧道（加密 CoreDevice 隧道或 SSH 回环转发）、借助 libimobiledevice 的 `iproxy 8100 8100` 进行 USB 转发，或在 iOS 模拟器上直接访问 `http://127.0.0.1:8100`。共享 Wi-Fi 局域网绑定会被拒绝。
3. 传入 `--wda-url` 或导出环境变量 `LUSOR_WDA_URL`：

```bash
export LUSOR_WDA_URL=http://127.0.0.1:8100
npx lusor-ai devices --wda-url "$LUSOR_WDA_URL"
npx lusor-ai run "Open Settings and turn on dark mode" --wda-url "$LUSOR_WDA_URL" --record
npx lusor-ai scrape app://settings
```

若同时未指定参数和环境变量，本地命令会默认探测 `http://127.0.0.1:8100`。如果通过 `iproxy` 使用 iPhone 录屏或 `--formats video`，请除 8100 端口外一并转发 9300、9301 和 9302 端口，并确保 `PATH` 中有 `ffmpeg`。ReplayKit Broadcast 会在应用播放声音时同步采集应用音频；Android 视频片段仅含画面。

### 从源码克隆运行

使用 [Bun](https://bun.sh) 安装依赖，并在 `apps/agent-service` 目录下运行 `src/lusor-local.ts`：

```bash
git clone https://github.com/lusor-ai/lusor.git
cd lusor
(cd packages/local && bun install) && (cd apps/agent-service && bun install)
cd apps/agent-service

bun run src/lusor-local.ts devices
bun run src/lusor-local.ts run "Open Settings and tell me which Android version this phone runs."
bun run src/lusor-local.ts crawl app://settings --limit 3
```

嵌入式调用 `runLocal` 及在 [`config.toml`](apps/agent-service/config.toml) 中配置自定义模型的方法，请参阅 [`apps/agent-service/README.md`](apps/agent-service/README.md)。

### 原生 Rust CLI 与 Crates

`crates/` 下的 Rust 工作空间包含三个 MIT 协议包：[`crates/lusor-format`](crates/lusor-format)（支持 `wasm32-unknown-unknown` 目标的屏幕格式化库）、[`crates/lusor-drivers`](crates/lusor-drivers)（确定性本地 Android `adb` 与回环 iPhone WebDriverAgent 驱动及代际快照交互引擎）和 [`crates/lusor-cli`](crates/lusor-cli)（独立 `lusor` 二进制文件，strip 后发布体积 3.75 MiB，冷启动耗时 1.17 ms）。Android 控制支持 Wi-Fi（`adb connect` 和无线调试）、USB `adb` 与 Android 模拟器；iPhone 控制通过隔离隧道（`--wda-url`）、USB `iproxy` 或 iOS 模拟器连接到回环地址（`http://127.0.0.1:8100`）上的 Lusor WebDriverAgent。

```bash
git clone https://github.com/lusor-ai/lusor.git
cd lusor/crates
cargo build --release -p lusor-cli
cargo install --path lusor-cli

lusor --version
lusor devices
lusor doctor
lusor interact --direct '[{"type":"state"}]'
```

所有子命令、退出码与环境变量说明见 [`crates/lusor-cli/README.md`](crates/lusor-cli/README.md)。

### 实验性 Blood 移植版

[`experimental/lusor-blood`](experimental/lusor-blood) 是使用 [Blood](https://github.com/anomalyco/blood)（`0.0.22`）移植的 MIT 开源实验版确定性 Lusor Local 核心。Blood `0.0.22` 属于实验性 pre-alpha 软件，生产环境请使用 TypeScript `lusor-ai` CLI 或 Rust `lusor-cli` 二进制文件。该移植版仅覆盖确定性本地核心，不包含 Blood TLS 与加密库，且完全未使用 `std.Unsafe`。

安装官方 Blood 工具链：

```bash
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
```

在 `experimental/lusor-blood` 中执行检查、测试、构建与基准评测：

```bash
cd experimental/lusor-blood
blood --all-errors check
blood test
blood build --release -o ./lusor-blood
./lusor-blood devices
bash bench/run.sh
```

来自 [`experimental/lusor-blood/BENCHMARKS.md`](experimental/lusor-blood/BENCHMARKS.md) 的三方一致性与性能对比：

| 指标 | TypeScript (Bun) | Rust (`lusor-cli` / bench) | Blood (`lusor-blood`) |
| --- | ---: | ---: | ---: |
| 二进制体积（stripped） | 102.34 MiB (Bun 运行时) | 5.85 MiB CLI / 0.52 MiB bench | 1.25 MiB |
| 冷启动 `--version` 耗时（中位数） | 22.16 ms | 1.41 ms CLI / 1.06 ms bench | 1.04 ms |
| 440 节点 `compact` 格式化（`large_catalog.xml`） | 2.84 ms | 1.16 ms | 1.07 ms |
| 输出 SHA-256 一致性（269 组黄金用例 + 3 份 XML 样例） | 基准 | 完全一致 | 完全一致 |

完整评测方法与注意事项见 [`experimental/lusor-blood/README.md`](experimental/lusor-blood/README.md) 与 [`experimental/lusor-blood/BENCHMARKS.md`](experimental/lusor-blood/BENCHMARKS.md)。

---

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| [`packages/sdk`](packages/sdk) | `@lusor/sdk`，基于 OpenAPI 规范生成类型的 Lusor API TypeScript 客户端。MIT。 |
| [`packages/sdk-python`](packages/sdk-python) | `lusor`，采用下划线命名风格（snake case）的 Lusor API Python 客户端。MIT。 |
| [`packages/cli`](packages/cli) | `lusor-ai`，支持本地手机与 `--cloud` 运行的命令行工具（`npx lusor-ai`、`bunx --bun lusor-ai` 或全局 `lusor`）。MIT。 |
| [`packages/local`](packages/local) | `@lusor/local`，包含本地 Android `adb` 驱动、iPhone WDA 驱动、UI 树读取器、`InteractEngine`、爬取遍历器、屏幕检查与本地录屏器。MIT。 |
| [`apps/agent-service`](apps/agent-service) | 基于 Pi 的 Lusor 手机代理运行器、手机工具集、抓取与爬取运行器及 `lusor-local`。MIT。 |
| [`packages/format`](packages/format) | `@lusor/format`，将屏幕元素序列化为适合模型读取的紧凑文本格式。MIT。 |
| [`packages/pi`](packages/pi) | `@lusor/pi-phone-use`，通过 Lusor Cloud 读取屏幕、爬取应用、搜索视频应用及运行手机代理的 [Pi](https://pi.dev) 扩展。MIT。 |
| [`apps/ios-wda`](apps/ios-wda) | 基于 Appium WebDriverAgent v16.5.0 分支构建的 Lusor WebDriverAgent 运行器。BSD-3-Clause。 |
| [`apps/shared-adb-lib`](apps/shared-adb-lib) | Rust 库，在 `apps/ios-wda` 执行前对照拒绝列表检查命令字段与文本。MIT。 |
| [`crates/lusor-format`](crates/lusor-format) | 与 `@lusor/format` 按字节完全一致的 Rust 屏幕格式化库，支持原生与 `wasm32` 目标。MIT。 |
| [`crates/lusor-drivers`](crates/lusor-drivers) | Rust 本地 Android `adb` 与回环 iPhone WDA 驱动，以及确定性 `InteractEngine`。MIT。 |
| [`crates/lusor-cli`](crates/lusor-cli) | 独立 Rust `lusor` CLI 二进制文件，支持本地设备控制、环境诊断、技能安装与直接交互。MIT。 |
| [`experimental/lusor-blood`](experimental/lusor-blood) | 确定性 Lusor Local 核心的实验性 pre-alpha Blood `0.0.22` 移植版与三方基准测试。MIT。 |
| [`kits`](kits) | 面向结果的可运行移动端自动化任务包，包含 `SKILL.md`、强类型 `@lusor/sdk` 运行器、JSON Schema 与真机验证输出。MIT。 |
| [`skills`](skills) | 按应用分目录组织的精简 Markdown 指南，教导代理高效导航特定应用。MIT。 |
| [`skills-unverified`](skills-unverified) | 尚未在真机上完成验证的社区贡献与草稿应用技能。MIT。 |
| [`examples`](examples) | 基于 `@lusor/sdk` 2.1.0 的可运行 TypeScript 示例，覆盖代理执行、结构化输出与直接控制。MIT。 |
| [`integrations/herdr`](integrations/herdr) | Herdr Mod 与 Layout，用于在终端旁列出手机、启动 `lusor-ai` 任务并查看实时屏幕。MIT。 |
| [`integrations/rex`](integrations/rex) | Rex 手机面板（`rexphone`），用于在 macOS 的 Superlogical Rex 内查看并操控本地 Android、iPhone 与 Lusor Cloud 屏幕。MIT。 |
| [`integrations/raycast`](integrations/raycast) | macOS Raycast 扩展，用于向已连接的 Lusor 手机发起任务，并查看任务状态、只读实时视图与回放。MIT。 |
| [`benchmarks/androidworld`](benchmarks/androidworld) | Lusor 2026 年 11 月 9 日 AndroidWorld 评测的公开证据，包含 6 份 AndroidWorld 测试应用技能（仅作为评测佐证公开，Lusor 代理不会加载它们）。MIT。 |

## 基准测试数据

2026 年 11 月 9 日 AndroidWorld 评测的全部任务数据均已公开，任何人都可以独立核验成绩：

- [评测结果](https://lusor.ai/benchmarks/androidworld) 展示两套评分器的最终得分、耗时与成本。
- [全部 116 个任务](https://lusor.ai/benchmarks/androidworld/tasks) 列出每个任务的结果、操作步骤与录屏视频。
- [原始数据](https://data.lusor.ai/benchmarks/androidworld/2026-11-09/index.json) 提供每个任务的 `task.json`、`steps.json` 与视频文件，并附带 [SHA256SUMS](https://data.lusor.ai/benchmarks/androidworld/2026-11-09/SHA256SUMS) 校验和。
- [lusor-ai/androidworld](https://github.com/lusor-ai/androidworld) 在单个仓库中公开评测方法、逐任务结果与步骤数据。

该 116/116 成绩来自 2026 年 11 月 9 日使用 DeepSeek V4.1 Flash（low effort）运行的 Lusor 生产构建。本仓库中的开源 CLI 和本地运行器属于独立发行版本，尚未进行基准测试。

## 相关资源

- [官方文档](https://docs.lusor.ai)
- [基于 Pi 构建架构详解](https://lusor.ai/blog/built-on-pi)
- [API 参考](https://docs.lusor.ai/api-reference/introduction)
- [SDK 更新日志](packages/sdk/CHANGELOG.md)
- [帮助中心](https://docs.lusor.ai/help)
- [Lusor Earn](https://lusor.ai/earn) 候补名单（托管闲置手机、手机机架及即将推出的白标嵌入服务）

## 参与贡献

欢迎提交 Issue 和 Pull Request，尤其欢迎新的 Kits 与 App Skills。提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。如需报告安全漏洞，请参阅 [SECURITY.md](SECURITY.md)。

## 负责任地使用

请仅在你获得授权的账号和应用上使用 Lusor，并遵守各应用的服务条款。App Skills 与 Kits 仅面向应用导航与正当使用场景，不接受任何用于绕过应用安全机制、速率限制或服务条款的提交。

## 开源协议

仓库根目录以及 `packages/cli`、`packages/local`、`apps/agent-service`、`apps/android-engine`、`apps/android-app`、`packages/sdk`、`packages/sdk-python`、`packages/pi`、`packages/format`、`apps/shared-adb-lib`、`crates/*`、`experimental/lusor-blood`、`integrations/*`、`plugins`、`examples`、`challenges`、`skills`、`kits`、`skills-unverified`、`benchmarks` 和 `docs` 均采用 MIT License 开源（详见 [LICENSE](LICENSE)）。`apps/ios-wda` 源自 WebDriverAgent 分支，采用 [`apps/ios-wda/LICENSE`](apps/ios-wda/LICENSE) 中的 BSD 3-Clause License。[NOTICE](NOTICE) 列出了仓库内包含第三方代码在内的全部许可声明。

---

[官网](https://lusor.ai) · [文档](https://docs.lusor.ai) · [Earn](https://lusor.ai/earn) · [Discord](https://discord.gg/9tET4gQPV4) · [X](https://x.com/lusor_ai) · [隐私政策](https://lusor.ai/privacy) · [服务条款](https://lusor.ai/terms)
