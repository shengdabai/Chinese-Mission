# Chinese Mission

[中文](#中文) · [Web demo](https://chinese-mission.vercel.app)

Practice Mandarin by completing a task: order a drink, take a taxi, or introduce yourself. Each mission starts with a short warm-up, moves into a conversation, and ends with a debrief. Pinyin, glosses, and hints help you keep going when you do not know what to say. The app has 20 missions across six everyday settings.

## Try a mission locally

Use Node.js 22 or newer and npm (CI uses Node 22). From the repository root, run:

```bash
npm ci
USE_RULE_ENGINE=true npm run dev -- --hostname 127.0.0.1
```

1. Open [http://127.0.0.1:3000](http://127.0.0.1:3000) and choose **Start Free**. Set your preferences on the onboarding page.
2. Choose a café mission from **Missions**, finish its warm-up, and type your order in Chinese. Open the hints or glossary if you get stuck.
3. Finish the conversation and open the debrief to see feedback and useful patterns. Save phrases for later practice.

You do not need an account, payment details, or a model key. Progress and saved phrases stay in this browser. Rule mode turns off the chat and debrief model; it does **not** make the browser session network-free. Chat audio may play automatically through the Edge TTS route, which can send text to an external service. Voice input uses browser or device speech services. Use sample phrases and avoid entering personal information. To verify the rule engine without browser audio, use the API smoke test below.

## Project map

| Entry | Purpose |
| --- | --- |
| [`src/app/`](src/app/) | Next.js pages, the mission flow, and HTTP route handlers. |
| [`src/lib/engine/`](src/lib/engine/) | Rule-based dialogue and debrief. See the [rule engine guide](docs/offline-rule-engine.md) for supported phrases and limitations. |
| [`src/lib/server/`](src/lib/server/) | Provider request budgets and shared quota storage. |
| [`tests/`](tests/), [CI workflow](.github/workflows/ci.yml) | Regression suites and acceptance smoke script. |
| [`ios/`](ios/), [iOS build guide](docs/ios-deploy-guide.md) | Capacitor shell and device build instructions. This is not an App Store availability claim. |

## Verify a change

```bash
npm test
npm run build
node tests/offline-smoke.mjs
```

`npm test` runs both Vitest and Node's test runner. Use the checked-in npm lockfile rather than switching package managers. The smoke test requires a build and starts its own server on an available loopback port. It forces rule mode, uses sample inputs, and asserts `aiPowered: false` for chat and debrief. Run it in a clean checkout and shell without provider keys or Upstash / Vercel KV settings: the script inherits quota-store configuration. It does not verify browser audio, a live model, or production Redis.

The unchanged smoke script can hit the per-minute debrief limit when it sends its cases from one local connection source. In the current isolated run, the first ten debrief requests returned 200 and the next one returned 429 with `Retry-After: 60`. A separate loopback check still received 429 after honoring the first delay, this time with `Retry-After: 600` from the independent ten-minute budget. Follow the most recent retry hint. The original smoke run did not pass. Do not disable the limiter or count unit-test and build results as a passing smoke test.

## Server and release notes

- Model-backed chat and debrief are optional. Provide `AI_API_KEY`, `AI_BASE_URL`, and `AI_MODEL` to the server through your environment or secret manager; never put keys in client variables or commit them. When a model is enabled, exercise it separately with synthetic input.
- `/api/chat`, `/api/debrief`, and `/api/tts` check request budgets before provider calls. With both `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` set (or the Vercel KV equivalents), the budget is shared across instances. An exceeded budget returns 429; an unavailable shared store returns 503. With neither setting, counters are per instance. A partial configuration returns 503 on provider paths and reports `quotaStore: "misconfigured"`.
- For an authorized production release, use the repository's existing `main` → Vercel flow. Read `GET /api/health` and check `ok: true`, the seven-character commit prefix in `sha`, and `quotaStore: "upstash"`. `quotaShared: true` also covers `misconfigured`, and the health route does not probe Redis. If separately authorized, exercise the model path with a benign practice turn and confirm `aiPowered: true`. Do not copy live credentials into test fixtures.
- If a release fails, select the previous Ready deployment in Vercel and use **Promote to Production**. Check health again before calling the rollback complete. Follow [SECURITY.md](SECURITY.md) for security reporting.

The app does not provide cloud account sync or a checkout. The pricing page describes plans; it does not sell them.

## 中文

[English](#chinese-mission) · [网页入口](https://chinese-mission.vercel.app)

Chinese Mission 用任务练中文。你可以在咖啡馆点饮料、打车或做自我介绍。每个任务先热身，再对话，最后复盘。对话带拼音、注释和提示，卡住时可以查看参考表达。

**本地试用：** 使用 Node.js 22 或更新版本。在仓库根目录运行 `npm ci`，再运行 `USE_RULE_ENGINE=true npm run dev -- --hostname 127.0.0.1`。打开 [http://127.0.0.1:3000](http://127.0.0.1:3000)，点 **Start Free**，完成引导后选一个咖啡馆任务。完成热身，用键盘输入点单内容，结束后查看复盘。不需要创建账号、付款或配置模型密钥；进度和词汇本保存在当前浏览器。

**规则模式不等于断网。** 它关闭聊天和复盘的模型调用；聊天的自动播报仍可能经 Edge TTS 发送文本。语音输入也可能使用浏览器或系统的语音服务。试用时请使用示例短句，不输入个人信息。

**本地验证：** 在未配置模型和 Redis/KV 的干净环境中，先运行 `npm test`、`npm run build`，再运行 `node tests/offline-smoke.mjs`。脚本在本机启动临时服务，检查聊天与复盘的 `aiPowered` 均为 `false`，不经过浏览器语音。真实模型、语音和生产 Redis 需要单独验收。更多边界见[规则引擎说明](docs/offline-rule-engine.md)和[上面的服务端说明](#server-and-release-notes)。

**烟测已知限制：** 当前原脚本从同一来源连续请求复盘时会触发每分钟限流。隔离复现中前 10 次返回 200，第 11 次返回 429，响应带 `Retry-After: 60`。另一次独立回环检查按首次提示等待后，仍被单独的十分钟预算拒绝，新的响应为 429，带 `Retry-After: 600`。以最近一次响应的等待提示为准。原烟测仍未通过，不应关闭限流，也不能用单测或构建通过替代烟测。

## License and related projects

[MIT License](LICENSE) · [LinguaLens](https://github.com/shengdabai/LinguaLens) · [HSK Prep Platform](https://github.com/shengdabai/hsk-prep-platform) · [ChineseThinking](https://github.com/shengdabai/ChineseThinking)
