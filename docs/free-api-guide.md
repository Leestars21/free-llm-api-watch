# 免费 API 使用指南

[官方平台核验对照](reference-platform-review.md) · [免费 LLM 型号](free-models.md)

最近一条证据核验日期：2026-12-23；各记录的核验日期可能不同。

## 免费方式

| 類型 | 含義 |
| --- | --- |
| `free_model` | 官方資料確認特定模型 API 價格為零，或明確列為免費模型。 |
| `stable_free_tier` | 持續免費層；仍可能有額度、RPM、TPM 或模型准入限制。 |
| `monthly_evaluation_tier` | 每月重置的評估额度；例如共享的月度 API 調用次數。 |
| `new_user_credit` | 符合條件的新用户可领取的 Token 或用量上限，常有地区与有效期限制。 |
| `trial_credit` | 一次性或限时评估额度，不代表长期免费。 |
| `limited_time_promotion` | 明确限定活动时间和资格的免费方案。 |
| `community_volunteer` | 依赖志愿算力，模型、排队时间和吞吐量会动态变化。 |

## 已确认方案

按免费方式分组；“已确认”仅指各自核验日期的官方证据。逐条核对资格、有效期与[数据状态](#数据状态和接入)后再接入。

[免费层与每月评估](#recurring) · [指定模型与社区](#models-community) · [赠额与试用](#credits) · [限时活动](#promotions)

<a id="recurring"></a>

### 免费层与每月评估

| 平台 | 类型 | 额度 | 单位 | 适用范围 | 有效期 | 绑卡/实名/地区 | 核验日期 | 官方来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cloudflare Workers AI | 长期免费层（有用量/速率限制） | 每天 10,000 Neurons | Neurons/天 | 账号共享 | 官方未公布固定结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [Workers AI pricing and changelog](https://developers.cloudflare.com/workers-ai/platform/pricing/) |
| Cohere API | 每月免费评估额度 | 符合条件的评估 Key 每月最多 1,000 次 API 调用，多个端点共享；另有端点/型号 RPM 限制。 | 次模型调用/月 | 账号共享 | 评估 Key 资格；生产用途需申请 Production Key。 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [Cohere rate limits and model access](https://docs.cohere.com/v2/docs/rate-limits) |
| Google Gemini API / Google AI Studio | 长期免费层（有用量/速率限制） | 指定模型输入/输出 Token 免费；每个项目的免费层限额按模型和账号设置 | 模型价格与账号速率限制 | 按模型独立 | 未公布固定结束日期；模型和地区资格可能变化 | 绑卡 否；实名 未知；地区 可用国家 / 地区因模型和账号而异 | 2026-11-16 | [Gemini Developer API pricing and rate limits](https://aistudio.google.com/docs/pricing) |
| GroqCloud | 长期免费层（有用量/速率限制） | Free Plan 内可免费调用列出的模型，但受每个模型的速率上限约束；没有单独赠送 Token 包 | 免费计划调用（受型号速率限制） | 账号共享 | 未公布固定结束日期；免费计划条款和模型可用性可能变化 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [Groq Free Plan rate limits and supported models](https://console.groq.com/docs/rate-limits) |
| Hugging Face Inference Providers | 长期免费层（有用量/速率限制） | 免费账号每月共享 $0.10 推理额度；政策可能调整 | 美元额度/月 | 账号共享 | 按 Hugging Face 当前政策续发；各模型没有独立固定额度 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Inference Providers pricing](https://huggingface.co/docs/inference-providers/en/pricing) |
| Mistral La Plateforme | 长期免费层（有用量/速率限制） | Free 模式提供账号级月度用量预算；公开文档没有给出统一数值 | 账号用量预算 | 账号共享 | 官方未公布固定结束日期 | 绑卡 否；实名 未知；地区 未说明 | 2026-11-01 | [Mistral free mode and usage limits](https://docs.mistral.ai/admin/billing-usage/usage-limits) |
| ModelScope Inference / 魔搭社区 | 长期免费层（有用量/速率限制） | 每日登录领取 200 魔粒；绑定阿里云账号后每日再领 50，多种平台任务共享 | MoLi 积分/天 | 账号共享 | 短期魔粒生效后 24 小时、长期魔粒 90 天；查看账号内积分类型与到期时间 | 绑卡 否；实名 未知；地区 未说明 | 2026-11-16 | [ModelScope MoLi points announcement](https://www.modelscope.cn/posts/435591) |
| NVIDIA Build / API Catalog | 长期免费层（有用量/速率限制） | 开发者会员可免费调用指定托管 NIM 端点，用于原型、研究、开发和测试；未公布统一数字赠额 | developer_endpoint_access | 账号共享 | 需开发者会员资格及端点仍开放；未公布固定结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [NVIDIA NIM General FAQ](https://docs.api.nvidia.com/nim/docs/product) |
| Ollama Cloud | 长期免费层（有用量/速率限制） | Free 方案每月包含部分云端模型的起步用量；额度数值未公开，在账号内显示；最多 1 个并发请求 | 额度积分（数值未公开） | 账号共享 | 每月额度；具体规则以账号页面为准 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Ollama Cloud pricing](https://www.ollama.com/pricing) |
| Vercel AI Gateway | 长期免费层（有用量/速率限制） | 符合条件的 Free 团队账号每月有 $5 AI Gateway 额度 | 美元额度/月 | 账号共享 | 购买额度后不再享有免费月额度 | 绑卡 是；实名 未知；地区 未说明 | 2026-11-01 | [Vercel AI Gateway pricing and live model catalog](https://vercel.com/docs/ai-gateway/pricing) |

<a id="models-community"></a>

### 指定免费模型与社区算力

| 平台 | 类型 | 额度 | 单位 | 适用范围 | 有效期 | 绑卡/实名/地区 | 核验日期 | 官方来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AI Horde / AI Horde OpenAI API | 社区志愿算力（动态排队） | 没有固定 Token / 请求赠额；匿名访问可使用社区志愿算力，排队优先级最低 | 志愿算力容量 | 平台共享 | 试运行服务，范围可能调整 | 绑卡 否；实名 未知；地区 未说明 | 2026-11-01 | [AI Horde OpenAI API docs](https://oai.aihorde.net/) |
| Novita AI | 指定免费模型 | 当前模型页显示输入和输出均为每百万 Token $0 | 美元/百万 Token | 按模型独立 | 价格可能变化；使用前请复核模型页 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Novita Ling 3.1 Flash model details](https://novita.ai/models/model-detail/inclusionai-ling-3.1-flash?from=pricing) |
| OpenRouter | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | 模型价格 | 账号共享 | 模型的免费状态可能随时变化 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [OpenRouter free model limits](https://openrouter.ai/docs/api-reference/limits) |
| SiliconFlow | 指定免费模型 | 实时模型广场中部分型号调用价为零；没有统一的平台 Token 赠额 | 动态型号目录 | 按模型独立 | 型号资格随实时模型目录变化 | 绑卡 未知；实名 是；地区 未说明 | 2026-11-16 | [SiliconFlow rate limits and model gallery](https://docs.siliconflow.cn/docs/userguide/faqs/rate-limit-and-upgradation) |
| Zhipu BigModel / GLM | 指定免费模型 | GLM-4.6V-Flash 输入和输出 Token 免费；仍受账号并发限制 | 模型价格 | 按模型独立 | 当前定价未注明固定结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [BigModel GLM-4.6V-Flash pricing and model guide](https://docs.bigmodel.cn/cn/guide/start/pricing) |
| Zhipu BigModel / GLM | 指定免费模型 | GLM-4.7-Flash 输入、输出和缓存命中 Token 免费；仍受账号并发限制 | 模型价格 | 按模型独立 | 当前定价未注明固定结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [BigModel GLM-4.7-Flash pricing](https://docs.bigmodel.cn/cn/guide/start/pricing) |

<a id="credits"></a>

### 新用户赠额与一次性试用

| 平台 | 类型 | 额度 | 单位 | 适用范围 | 有效期 | 绑卡/实名/地区 | 核验日期 | 官方来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alibaba Cloud Model Studio / Qwen | 新用户赠额 / 免费使用上限 | 符合条件的新账号通常每个模型获得约 100 万 Token；具体额度因模型而异 | Token/模型 | 按模型独立 | 从适用的开通、模型发布、额度审批日期中的最晚日期起算 90 天；以控制台为准 | 绑卡 未知；实名 是；地区 仅限中国北京地域且账号符合资格 | 2026-11-16 | [Model Studio new-user free quota](https://help.aliyun.com/zh/model-studio/new-free-quota/) |
| Baidu Qianfan / ERNIE | 新用户赠额 / 免费使用上限 | 新用户 20 元优惠券；官方产品页未列出具体免费 API 型号。 | 人民币 | 一次性 | 发放后一个月。 | 绑卡 未知；实名 是；地区 账号地区与手机号要求待核对。 | 2026-11-16 | [Baidu Qianfan new-user coupon](https://cloud.baidu.com/doc/Qianfan/index.html) |
| Cerebras Inference | 一次性试用额度 | 一次性 5 美元推广额度，有效 30 天；需有效支付方式，不会自动扣款；到期或用尽后 API 暂停，除非另购 PayGo。 | 美元抵扣额 | 一次性 | 激活后 30 天；定价页未公布单独活动截止日。 | 绑卡 是；实名 未知；地区 未知 | 2026-11-16 | [Cerebras current pricing](https://www.cerebras.ai/pricing) |
| Novita AI | 新用户赠额 / 免费使用上限 | 成功邀请后，邀请人与受邀人各得 $10；邀请人奖励累计上限 $500 | 美元 | 按用户 | 已核对的邀请页面未说明条款和额度有效期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Novita referral program](https://novita.ai/referral/) |
| Reka AI Vision API | 一次性试用额度 | 符合条件的新用户可试用 180 分钟视频索引 | 视频分钟 | 一次性 | 注册时显示试用条款；已核对定价页未写明到期日 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Reka Vision API pricing](https://docs.reka.ai/vision/pricing) |
| Replicate | 一次性试用额度 | 部分模型可在短期评估期间免费运行；未公布统一额度 | 未知 | 一次性 | 模型要求设置账单时，免费评估即结束 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Replicate billing documentation](https://replicate.com/docs/topics/billing) |
| Tencent Cloud TokenHub | 一次性试用额度 | 公告未公布额度；仅符合条件的旧平台迁移用户可领取。 | 未知 | 一次性 | 公告称领取后 3 个月。 | 绑卡 未知；实名 未知；地区 以迁移用户账号资格为准。 | 2026-11-01 | [Tencent Cloud migration announcement](https://cloud.tencent.com/announce/detail/2287) |
| Volcengine Ark / Doubao | 新用户赠额 / 免费使用上限 | 新用户按模型获得免费在线推理额度，具体 Token 余额和有效期在控制台查看 | tokens/model; amount varies | 按模型独立 | 赠额有效期见控制台；安心体验模式关闭后无法再次开启 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-16 | [Ark free inference quota and Safe Experience mode](https://docs.volcengine.com/docs/ark/free-inference-quota?lang=zh) |

<a id="promotions"></a>

### 限时活动

| 平台 | 类型 | 额度 | 单位 | 适用范围 | 有效期 | 绑卡/实名/地区 | 核验日期 | 官方来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Novita AI | 限时活动 | 当前模型页显示输入和输出均为每百万 Token $0，属于上线促销 | 美元/百万 Token | 按模型独立 | 上线促销；已核对页面未注明结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Novita Apodex 1.1 Mini launch and pricing](https://blogs.novita.ai/apodex-1-1-mini-on-novita-ai-api-quickstart-pricing/) |
| Novita AI | 限时活动 | 部分 Ling 3.0 型号当前显示输入/输出 $0；目录将其标记为限时免费 | 美元/百万 Token | 按模型独立 | 限时活动；已核对页面未注明结束日期 | 绑卡 未知；实名 未知；地区 未说明 | 2026-11-01 | [Novita Ling 3.0 model details](https://novita.ai/pricing) |
| SenseNova / SenseTime | 限时活动 | Flash-Lite 专属池：滚动 5 小时 60,000 积分、滚动周 600,000 积分；用完后可消耗可用通用积分 | points/rolling_window | 账号共享 | 公测权益，结束时间未公布；消费返赠活动已于 2026-10-27 下线 | 绑卡 未知；实名 未知；地区 注册需手机号验证；本次未确认政府身份实名认证要求 | 2026-11-16 | [SenseNova Flash-Lite public-beta dedicated pool](https://platform.sensenova.cn/docs) |
| SenseNova / SenseTime | 限时活动 | 公测通用池：滚动 5 小时 120,000 积分、滚动周 1,200,000 积分；两层上限同时生效 | points/rolling_window | 账号共享 | 公测权益，结束时间未公布，后续可能调整 | 绑卡 未知；实名 未知；地区 注册需手机号验证；本次未确认政府身份实名认证要求 | 2026-11-16 | [SenseNova public-beta points pool rules](https://platform.sensenova.cn/docs) |
| Tencent Cloud TokenHub | 限时活动 | 适用语言模型每个型号 100 万 Token；每个型号需冻结 10 美元账户余额/额度，删除端点后返还。 | Token/模型 | 按模型独立 | 领取后一年；活动截止 2026-12-31。 | 绑卡 未知；实名 未知；地区 账号地区及资格请在 TokenHub 控制台核对。 | 2026-11-02 | [TokenHub free experience package terms](https://intl.cloud.tencent.com/zh/document/product/1300/80423) |

## 核心 LLM

模型类型与使用能力分开记录。`text_llm` 是文本 LLM；`multimodal_llm` 同时支持文本交互和至少一种非文本模态。模型清单可证明型号存在，只有独立免费政策或官方价格才能证明免费。

### 型号、方案与接入

| 平台 | 精确 Model ID | 类型 | Offer ID | 免费类型 | 额度范围 | API Base | OpenAI 兼容 | 来源 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alibaba Cloud Model Studio / Qwen | qwen3.8-max | 文本大语言模型 | model-studio-new-user-model-quota | 新用户赠额 / 免费使用上限 | 符合条件的新账号通常每个模型获得约 100 万 Token；具体额度因模型而异 | https://dashscope.aliyuncs.com/compatible-mode/v1 | 是 | [Model Studio new-user free quota example](https://help.aliyun.com/zh/model-studio/new-free-quota/) |
| Cloudflare Workers AI | @cf/google/gemma-4-26b-a4b-it | 文本大语言模型 | workers-ai-daily-neurons | 长期免费层（有用量/速率限制） | 每天 10,000 Neurons | https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run | 部分兼容 | [Cloudflare Workers AI model catalog](https://developers.cloudflare.com/workers-ai/models/) |
| Cloudflare Workers AI | @cf/zai-org/glm-4.7-flash | 文本大语言模型 | workers-ai-daily-neurons | 长期免费层（有用量/速率限制） | 每天 10,000 Neurons | https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run | 部分兼容 | [Workers AI GLM-4.7-Flash model page](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/) |
| Cohere API | command-a-03-2025 | 文本大语言模型 | cohere-evaluation-key | 每月免费评估额度 | 符合条件的评估 Key 每月最多 1,000 次 API 调用，多个端点共享；另有端点/型号 RPM 限制。 | https://api.cohere.com/v2 | 部分兼容 | [Cohere models catalog](https://docs.cohere.com/v1/docs/models) |
| Cohere API | command-r7b-12-2024 | 文本大语言模型 | cohere-evaluation-key | 每月免费评估额度 | 符合条件的评估 Key 每月最多 1,000 次 API 调用，多个端点共享；另有端点/型号 RPM 限制。 | https://api.cohere.com/v2 | 部分兼容 | [Cohere models catalog](https://docs.cohere.com/v1/docs/models) |
| Cohere API | north-mini-code-1.0 | 文本大语言模型 | cohere-evaluation-key | 每月免费评估额度 | 符合条件的评估 Key 每月最多 1,000 次 API 调用，多个端点共享；另有端点/型号 RPM 限制。 | https://api.cohere.com/v2 | 部分兼容 | [Cohere North Mini Code model](https://docs.cohere.com/docs/north-mini-code-1.0) |
| Google Gemini API / Google AI Studio | gemini-3.1-flash-lite | 多模态大语言模型 | gemini-api-free-tier | 长期免费层（有用量/速率限制） | 指定模型输入/输出 Token 免费；每个项目的免费层限额按模型和账号设置 | https://generativelanguage.googleapis.com | 部分兼容 | [Gemini 3.1 Flash-Lite model and pricing](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite) |
| Google Gemini API / Google AI Studio | gemini-3.5-flash-lite | 多模态大语言模型 | gemini-api-free-tier | 长期免费层（有用量/速率限制） | 指定模型输入/输出 Token 免费；每个项目的免费层限额按模型和账号设置 | https://generativelanguage.googleapis.com | 部分兼容 | [Gemini 3.5 Flash-Lite model and pricing](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite) |
| Google Gemini API / Google AI Studio | gemini-3.8-flash | 多模态大语言模型 | gemini-api-free-tier | 长期免费层（有用量/速率限制） | 指定模型输入/输出 Token 免费；每个项目的免费层限额按模型和账号设置 | https://generativelanguage.googleapis.com | 部分兼容 | [Gemini 3.8 Flash model guide and linked free offer](https://aistudio.google.com/docs/models/gemini-3.8-flash) |
| Google Gemini API / Google AI Studio | gemini-4-hydrogen | 多模态大语言模型 | gemini-api-free-tier | 长期免费层（有用量/速率限制） | 指定模型输入/输出 Token 免费；每个项目的免费层限额按模型和账号设置 | https://generativelanguage.googleapis.com | 部分兼容 | [Gemini 4 Hydrogen model guide and linked free offer](https://aistudio.google.com/docs/models/gemini-4-hydrogen) |
| GroqCloud | openai/gpt-oss-120b | 文本大语言模型 | groqcloud-free-plan | 长期免费层（有用量/速率限制） | Free Plan 内可免费调用列出的模型，但受每个模型的速率上限约束；没有单独赠送 Token 包 | https://api.groq.com/openai/v1 | 是 | [Groq Free Plan limits and supported models](https://console.groq.com/docs/rate-limits) |
| GroqCloud | openai/gpt-oss-20b | 文本大语言模型 | groqcloud-free-plan | 长期免费层（有用量/速率限制） | Free Plan 内可免费调用列出的模型，但受每个模型的速率上限约束；没有单独赠送 Token 包 | https://api.groq.com/openai/v1 | 是 | [Groq Free Plan limits and supported models](https://console.groq.com/docs/rate-limits) |
| GroqCloud | qwen/qwen3.8-27b | 文本大语言模型 | groqcloud-free-plan | 长期免费层（有用量/速率限制） | Free Plan 内可免费调用列出的模型，但受每个模型的速率上限约束；没有单独赠送 Token 包 | https://api.groq.com/openai/v1 | 是 | [Groq Free Plan limits and supported models](https://console.groq.com/docs/rate-limits) |
| Novita AI | apodex/apodex-1.1-mini | 文本大语言模型 | novita-apodex-1-1-mini-launch-promotion | 限时活动 | 当前模型页显示输入和输出均为每百万 Token $0，属于上线促销 | https://api.novita.ai/openai | 是 | [Novita Apodex 1.1 Mini model details](https://novita.ai/models/model-detail/apodex-apodex-1.1-mini?from=pricing) |
| Novita AI | inclusionai/ling-3.0-flash-fin | 文本大语言模型 | novita-ling-3-0-limited-promotion | 限时活动 | 部分 Ling 3.0 型号当前显示输入/输出 $0；目录将其标记为限时免费 | https://api.novita.ai/openai | 是 | [Novita Ling 3.0 Flash Fin model details](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-fin) |
| Novita AI | inclusionai/ling-3.0-flash-sante | 文本大语言模型 | novita-ling-3-0-limited-promotion | 限时活动 | 部分 Ling 3.0 型号当前显示输入/输出 $0；目录将其标记为限时免费 | https://api.novita.ai/openai | 是 | [Novita Ling 3.0 Flash Sante model details](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-sante?from=pricing) |
| Novita AI | inclusionai/ling-3.0-flash-vl | 多模态大语言模型 | novita-ling-3-0-limited-promotion | 限时活动 | 部分 Ling 3.0 型号当前显示输入/输出 $0；目录将其标记为限时免费 | https://api.novita.ai/openai | 是 | [Novita Ling 3.0 Flash VL model details](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-vl) |
| Novita AI | inclusionai/ling-3.1-flash | 文本大语言模型 | novita-ling-3-1-flash-free | 指定免费模型 | 当前模型页显示输入和输出均为每百万 Token $0 | https://api.novita.ai/openai | 是 | [Novita Ling 3.1 Flash model details](https://novita.ai/models/model-detail/inclusionai-ling-3.1-flash?from=pricing) |
| NVIDIA Build / API Catalog | deepseek-ai/deepseek-v4.1-flash | 多模态大语言模型 | nvidia-hosted-developer-endpoints | 长期免费层（有用量/速率限制） | 开发者会员可免费调用指定托管 NIM 端点，用于原型、研究、开发和测试；未公布统一数字赠额 | https://integrate.api.nvidia.com/v1 | 是 | [DeepSeek V4.1 Flash on NVIDIA model guide and linked free offer](https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash) |
| NVIDIA Build / API Catalog | nvidia/nemotron-3.5-lightning-30b-a3b | 文本大语言模型 | nvidia-hosted-developer-endpoints | 长期免费层（有用量/速率限制） | 开发者会员可免费调用指定托管 NIM 端点，用于原型、研究、开发和测试；未公布统一数字赠额 | https://integrate.api.nvidia.com/v1 | 是 | [NVIDIA Nemotron 3.5 Lightning 30B A3B model guide and linked free offer](https://build.nvidia.com/nvidia/nemotron-3.5-lightning-30b-a3b) |
| OpenRouter | google/gemma-4-26b-a4b-it:free | 多模态大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | google/gemma-4-31b-it:free | 多模态大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | liquid/lfm-3-1.7b:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free | 多模态大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3-ultra-550b-a55b:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3.5-lightning:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3.5-super-vl:free | 多模态大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | particle-ai/particle-1:free | 多模态大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | prime-intellect/intellect-4:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | recursive/flint-v1.1:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | scaledown/toolcall:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | z-ai/glm-5.3:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | ~recursive/flint-latest:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| OpenRouter | ~z-ai/glm-latest:free | 文本大语言模型 | openrouter-free-model-route | 免费路由模型 | 没有 Token 赠额；仅当前 API 返回所有价格维度均为零的模型按免费路由处理 | https://openrouter.ai/api/v1 | 是 | [OpenRouter models API](https://openrouter.ai/api/v1/models) |
| SenseNova / SenseTime | sensenova-6.8-flash | 多模态大语言模型 | sensenova-beta-general-points | 限时活动 | 公测通用池：滚动 5 小时 120,000 积分、滚动周 1,200,000 积分；两层上限同时生效 | https://token.sensenova.cn/v1 | 是 | [SenseNova 6.8 Flash model guide and linked free offer](https://platform.sensenova.cn/docs) |
| SenseNova / SenseTime | sensenova-6.8-flash-lite | 多模态大语言模型 | sensenova-beta-flash-lite-points | 限时活动 | Flash-Lite 专属池：滚动 5 小时 60,000 积分、滚动周 600,000 积分；用完后可消耗可用通用积分 | https://token.sensenova.cn/v1 | 是 | [SenseNova 6.8 Flash Lite model guide and linked free offer](https://platform.sensenova.cn/docs) |
| Tencent Cloud TokenHub | deepseek-v4-flash | 文本大语言模型 | tokenhub-language-model-free-package-2026 | 限时活动 | 适用语言模型每个型号 100 万 Token；每个型号需冻结 10 美元账户余额/额度，删除端点后返还。 | https://tokenhub.tencentmaas.com/v1 | 是 | [Tencent TokenHub DeepSeek V4 model guide](https://cloud.tencent.com/document/product/1823/132248) |
| Tencent Cloud TokenHub | glm-5.3-flash | 文本大语言模型 | tokenhub-language-model-free-package-2026 | 限时活动 | 适用语言模型每个型号 100 万 Token；每个型号需冻结 10 美元账户余额/额度，删除端点后返还。 | https://tokenhub.tencentmaas.com/v1 | 是 | [Tencent TokenHub model inventory](https://cloud.tencent.com/document/product/1823/130078) |
| Vercel AI Gateway | inclusionai/ling-3.1-flash-1019 | 文本大语言模型 | vercel-ai-gateway-monthly-credit | 长期免费层（有用量/速率限制） | 符合条件的 Free 团队账号每月有 $5 AI Gateway 额度 | https://ai-gateway.vercel.sh/v1 | 是 | [Vercel AI Gateway model catalog](https://vercel.com/ai-gateway/models?features=free) |
| Vercel AI Gateway | nvidia/nemotron-3.5-lightning-free | 文本大语言模型 | vercel-ai-gateway-monthly-credit | 长期免费层（有用量/速率限制） | 符合条件的 Free 团队账号每月有 $5 AI Gateway 额度 | https://ai-gateway.vercel.sh/v1 | 是 | [Vercel AI Gateway model catalog](https://vercel.com/ai-gateway/models?features=free) |
| Zhipu BigModel / GLM | glm-4.6v-flash | 多模态大语言模型 | bigmodel-glm-4.6v-flash-free | 指定免费模型 | GLM-4.6V-Flash 输入和输出 Token 免费；仍受账号并发限制 | https://open.bigmodel.cn/api/paas/v4 | 部分兼容 | [GLM-4.6V-Flash model guide and linked free offer](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.6v-flash) |
| Zhipu BigModel / GLM | glm-4.7-flash | 文本大语言模型 | bigmodel-glm-4.7-flash-free | 指定免费模型 | GLM-4.7-Flash 输入、输出和缓存命中 Token 免费；仍受账号并发限制 | https://open.bigmodel.cn/api/paas/v4 | 部分兼容 | [GLM-4.7-Flash model guide and current pricing](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.7-flash) |

### 模态、能力与限速

| 平台 | Model ID | 输入模态 | 输出模态 | 能力标签 | 工具调用 | 结构化输出 | 推理 | 上下文 | 速率限制 | 免费资格 | 核验日期 | 能力依据 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alibaba Cloud Model Studio / Qwen | qwen3.8-max | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 速率限制独立；额度用完即停默认关闭，使用前请检查控制台设置 | 绑卡：未知；实名：是；地区：仅限中国北京地域且账号符合资格 | 2026-11-01 | [能力依据](https://help.aliyun.com/zh/model-studio/new-free-quota/) |
| Cloudflare Workers AI | @cf/google/gemma-4-26b-a4b-it | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 另有模型级限制；部分模型不适用免费额度，请查 Workers AI 型号目录 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://developers.cloudflare.com/workers-ai/models/) |
| Cloudflare Workers AI | @cf/zai-org/glm-4.7-flash | 文本 | 文本 | Agent 工作流 | 支持 | 未知 | 未知 | 未知 | 另有模型级限制；部分模型不适用免费额度，请查 Workers AI 型号目录 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/) |
| Cohere API | command-a-03-2025 | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 聊天模型常见限制为 20 RPM；实际端点与型号限制以官方表格为准。 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://docs.cohere.com/v1/docs/models) |
| Cohere API | command-r7b-12-2024 | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 聊天模型常见限制为 20 RPM；实际端点与型号限制以官方表格为准。 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://docs.cohere.com/v1/docs/models) |
| Cohere API | north-mini-code-1.0 | 文本 | 文本 | Agent 工作流, 代码生成, 长上下文 | 支持 | 支持 | 未知 | 256,000 Token | RPM 20 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://docs.cohere.com/docs/north-mini-code-1.0) |
| Google Gemini API / Google AI Studio | gemini-3.1-flash-lite | 音频, 图像, PDF, 文本, 视频 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,048,576 Token | RPM / TPM / RPD 依项目与模型而变；本次核验的文本模型免费层不提供 Google Search / Maps grounding | 绑卡：否；实名：未知；地区：可用国家 / 地区因模型和账号而异 | 2026-11-02 | [能力依据](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite) |
| Google Gemini API / Google AI Studio | gemini-3.5-flash-lite | 音频, 图像, PDF, 文本, 视频 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,048,576 Token | RPM / TPM / RPD 依项目与模型而变；本次核验的文本模型免费层不提供 Google Search / Maps grounding | 绑卡：否；实名：未知；地区：可用国家 / 地区因模型和账号而异 | 2026-11-02 | [能力依据](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite) |
| Google Gemini API / Google AI Studio | gemini-3.8-flash | 音频, 图像, PDF, 文本, 视频 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,048,576 Token | RPM / TPM / RPD 依项目与模型而变；本次核验的文本模型免费层不提供 Google Search / Maps grounding | 绑卡：否；实名：未知；地区：可用国家 / 地区因模型和账号而异 | 2026-11-16 | [能力依据](https://aistudio.google.com/docs/models/gemini-3.8-flash) |
| Google Gemini API / Google AI Studio | gemini-4-hydrogen | 音频, 图像, PDF, 文本, 视频 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,048,576 Token | RPM / TPM / RPD 依项目与模型而变；本次核验的文本模型免费层不提供 Google Search / Maps grounding | 绑卡：否；实名：未知；地区：可用国家 / 地区因模型和账号而异 | 2026-11-16 | [能力依据](https://aistudio.google.com/docs/models/gemini-4-hydrogen) |
| GroqCloud | openai/gpt-oss-120b | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 131,072 Token | RPM 30，RPD 1000，TPM 8000，TPD 200000 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://console.groq.com/docs/tool-use/overview) |
| GroqCloud | openai/gpt-oss-20b | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 131,072 Token | RPM 30，RPD 1000，TPM 8000，TPD 200000 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://console.groq.com/docs/tool-use/overview) |
| GroqCloud | qwen/qwen3.8-27b | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 131,072 Token | RPM 30，RPD 1000，TPM 8000，TPD 200000 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://console.groq.com/docs/tool-use/overview) |
| Novita AI | apodex/apodex-1.1-mini | 文本 | 文本 | 未确认 | 支持 | 支持 | 支持 | 256,000 Token | 模型页未说明固定速率限制 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://novita.ai/models/model-detail/apodex-apodex-1.1-mini?from=pricing) |
| Novita AI | inclusionai/ling-3.0-flash-fin | 文本 | 文本 | 未确认 | 支持 | 未知 | 支持 | 256,000 Token | 模型页未说明固定速率限制 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-fin) |
| Novita AI | inclusionai/ling-3.0-flash-sante | 文本 | 文本 | 未确认 | 支持 | 未知 | 支持 | 256,000 Token | 模型页未说明固定速率限制 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-sante?from=pricing) |
| Novita AI | inclusionai/ling-3.0-flash-vl | 图像, 文本, 视频 | 文本 | 图像理解 | 支持 | 未知 | 支持 | 256,000 Token | 模型页未说明固定速率限制 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-02 | [能力依据](https://novita.ai/models/model-detail/inclusionai-ling-3.0-flash-vl) |
| Novita AI | inclusionai/ling-3.1-flash | 文本 | 文本 | 未确认 | 支持 | 未知 | 支持 | 256,000 Token | 模型页未说明固定速率限制 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://novita.ai/models/model-detail/inclusionai-ling-3.1-flash?from=pricing) |
| NVIDIA Build / API Catalog | deepseek-ai/deepseek-v4.1-flash | 图像, 文本 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 未知 | 支持 | 1,000,000 Token | 以账号和端点实际限制为准；当前来源未确认统一 40 RPM 或无限额度 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-16 | [能力依据](https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash) |
| NVIDIA Build / API Catalog | nvidia/nemotron-3.5-lightning-30b-a3b | 文本 | 文本 | Agent 工作流, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,000,000 Token | 以账号和端点实际限制为准；当前来源未确认统一 40 RPM 或无限额度 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-16 | [能力依据](https://build.nvidia.com/nvidia/nemotron-3.5-lightning-30b-a3b) |
| OpenRouter | google/gemma-4-26b-a4b-it:free | 图像, 文本, 视频 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 262,144 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | google/gemma-4-31b-it:free | 图像, 文本, 视频 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 262,144 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | liquid/lfm-3-1.7b:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 262,144 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free | 音频, 图像, 文本, 视频 | 文本 | Agent 工作流 | 支持 | 未知 | 未知 | 256,000 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3-ultra-550b-a55b:free | 文本 | 文本 | Agent 工作流 | 支持 | 未知 | 未知 | 1,000,000 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3.5-lightning:free | 文本 | 文本 | Agent 工作流 | 支持 | 未知 | 未知 | 1,000,000 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | nvidia/nemotron-3.5-super-vl:free | 图像, 文本, 视频 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 1,000,000 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | particle-ai/particle-1:free | 图像, 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 1,048,576 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | prime-intellect/intellect-4:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 1,048,576 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | recursive/flint-v1.1:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 262,144 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | scaledown/toolcall:free | 文本 | 文本 | Agent 工作流 | 支持 | 未知 | 未知 | 1,000,000 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | z-ai/glm-5.3:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 1,048,576 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | ~recursive/flint-latest:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 262,144 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| OpenRouter | ~z-ai/glm-latest:free | 文本 | 文本 | Agent 工作流 | 支持 | 支持 | 未知 | 1,048,576 Token | 20 RPM；累计购买少于 10 credits 为 50 RPD，达门槛后 1,000 RPD；官方 FAQ 说明从 9 credits 可按取整宽限生效，以 Key 返回的限额为准 | 绑卡：否；实名：未知；地区：未知 | 2026-12-23 | [能力依据](https://openrouter.ai/api/v1/models) |
| SenseNova / SenseTime | sensenova-6.8-flash | 图像, 文本 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 支持 | 支持 | 1,000,000 Token | 通用池两层上限同时约束；不能相加或换算为固定 Token 赠额 | 绑卡：未知；实名：未知；地区：注册需手机号验证；本次未确认政府身份实名认证要求 | 2026-11-16 | [能力依据](https://platform.sensenova.cn/docs) |
| SenseNova / SenseTime | sensenova-6.8-flash-lite | 图像, 文本 | 文本 | Agent 工作流, 图像理解 | 支持 | 未知 | 未知 | 未知 | 专属池用完可回退到通用池；旧返赠积分保留原有效期，当前消费不再返赠 | 绑卡：未知；实名：未知；地区：注册需手机号验证；本次未确认政府身份实名认证要求 | 2026-11-16 | [能力依据](https://platform.sensenova.cn/docs) |
| Tencent Cloud TokenHub | deepseek-v4-flash | 文本 | 文本 | Agent 工作流, 长上下文, 推理 | 支持 | 未知 | 支持 | 1,000,000 Token | 速率限制另行适用，未在该赠额说明中给出。 | 绑卡：未知；实名：未知；地区：账号地区及资格请在 TokenHub 控制台核对。 | 2026-11-02 | [能力依据](https://cloud.tencent.com/document/product/1823/132248) |
| Tencent Cloud TokenHub | glm-5.3-flash | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 速率限制另行适用，未在该赠额说明中给出。 | 绑卡：未知；实名：未知；地区：账号地区及资格请在 TokenHub 控制台核对。 | 2026-11-02 | [能力依据](https://cloud.tencent.com/document/product/1823/130078) |
| Vercel AI Gateway | inclusionai/ling-3.1-flash-1019 | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 上游服务商和模型自身的免费层速率限制仍然适用 | 绑卡：是；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://vercel.com/ai-gateway/models?features=free) |
| Vercel AI Gateway | nvidia/nemotron-3.5-lightning-free | 文本 | 文本 | 未确认 | 未知 | 未知 | 未知 | 未知 | 上游服务商和模型自身的免费层速率限制仍然适用 | 绑卡：是；实名：未知；地区：未知 | 2026-11-01 | [能力依据](https://vercel.com/ai-gateway/models?features=free) |
| Zhipu BigModel / GLM | glm-4.6v-flash | 文件, 图像, 文本, 视频 | 文本 | Agent 工作流, 图像理解, 长上下文, 推理 | 支持 | 未知 | 支持 | 128,000 Token | 在 BigModel 控制台查看当前并发限制及工具/服务费用 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-16 | [能力依据](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.6v-flash) |
| Zhipu BigModel / GLM | glm-4.7-flash | 文本 | 文本 | Agent 工作流, 代码生成, 长上下文, 推理 | 支持 | 支持 | 支持 | 200,000 Token | 当前并发限制和单独工具费用请在 BigModel 控制台查看 | 绑卡：未知；实名：未知；地区：未知 | 2026-11-16 | [能力依据](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.7-flash) |

## 额度与速率限制

- `free_quota` 记录免费总量、共享余额或模型价格；`rate_limits` 单独记录 RPM、TPM、RPD、TPD 和并发上限。
- `quota_scope=per_model` 表示按型号发放；`account_shared` 表示账号共享；`one_time` 表示一次性方案。
- 若限速在平台控制台按账号或型号变化，目录不推算请求数或 Token 额度。
- `unknown` 表示当前官方证据无法确认；能力标签只有在有官方来源时才显示。

## 数据状态和接入

- `active` 表示来源在核验日期支持所述结论，不等于本项目实际发起了 API 调用。
- `stale` 表示最新自动检查失败，旧自动数据保留供复核，当前不推荐。
- `withdrawn` 表示成功的完整来源检查确认型号下架或价格不再免费。
- `verified_at` 是政策或型号证据实际核对日期，不会随自动目录抓取更新。

完整首页见 [中文 README](../README.md) 与 [English README](../README.en.md)。扩展模型见[相关 AI API 目录](related-ai-apis.md)。
