# Free LLM API Watch

按免费方式找到大语言模型 API，比较模型、额度、接入条件和官方来源。

[English](README.en.md) · [按免费方式浏览](#browse) · [让 AI 帮你筛选](#ask-ai) · [数据与更新](#data)

<a id="browse"></a>

## 按免费方式浏览

| 你想找什么 | 先看哪些条件 |
| --- | --- |
| [免费层与每月评估](docs/free-api-guide.md#recurring) | 重置周期、共享额度与速率限制 |
| [指定免费模型与社区算力](docs/free-api-guide.md#models-community) | 精确型号、模型范围与排队条件 |
| [新用户赠额与一次性试用](docs/free-api-guide.md#credits) | 领取资格、有效期与用完后的费用 |
| [限时活动](docs/free-api-guide.md#promotions) | 活动范围、期限与结束后的价格 |
| [候补与历史记录](docs/candidate-sources.md) | 缺失证据、已停止服务与待复核项 |

找到方案后，打开[免费 LLM 型号清单](docs/free-models.md)，核对 Model ID、API 地址、能力与逐条核验日期。需要横向比较时看[平台对比](docs/provider-comparison.md)。

### 几条官方入口

| 平台 · 官方说明 | 免费方式 / 核验日期 |
| --- | --- |
| [Google Gemini API / Google AI Studio](https://aistudio.google.com/docs/pricing) | 长期免费层<br>2026-11-16 |
| [GroqCloud](https://console.groq.com/docs/rate-limits) | 长期免费层<br>2026-11-16 |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | 长期免费层<br>2026-11-16 |
| [OpenRouter](https://openrouter.ai/docs/api-reference/limits) | 免费路由模型<br>2026-11-16 |

以上是精选入口，日期对应各自的政策证据。免费层有用量和速率限制；赠额与活动有资格或期限。使用前核对官方来源和账号控制台，型号存在也不代表调用免费。

<a id="ask-ai"></a>

## 让 AI 帮你筛选

复制下面的请求，替换用途和偏好：

> 请阅读 https://github.com/Leestars21/free-llm-api-watch 的免费 API 指南、免费模型清单和平台对比。
>
> 我需要在 Zotero 插件中总结学术论文，希望支持长上下文，最好兼容 OpenAI API。请比较免费额度、模型能力、上下文、速率限制与注册条件。
>
> 请复核官方来源，给出准确 Model ID、API 地址、申请入口与核验日期。区分免费层、赠额、试用和限时活动；历史记录与无法核实的信息单独说明。

实际可用性还需核对供应商文档、账号控制台和 API 测试结果。不要把 API 密钥或私人论文资料放进公开请求。

<a id="data"></a>

## 数据与更新

目录结合人工政策证据和自动型号检查。[更新工作流](.github/workflows/update-catalog.yml) 失败时跳过自动提交；抓取成功也不会刷新政策核验日期，`active` 表示核验日期的证据支持所述结论。[查看状态口径](docs/free-api-guide.md#数据状态和接入)。

[官方平台核验对照](docs/reference-platform-review.md) · [其他 AI API](docs/related-ai-apis.md) · [变更记录](docs/changelog.md) · [隐私与风险](docs/privacy-and-risk.md)

通过 [Issues](https://github.com/Leestars21/free-llm-api-watch/issues) 反馈记录错误或使用问题；数据维护与本地检查见 [贡献指南](CONTRIBUTING.md)。MIT 许可，见 [LICENSE](LICENSE)。
