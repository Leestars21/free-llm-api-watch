# Free LLM API Watch

Find LLM APIs by free offer, then compare models, allowances, access requirements and official sources.

[中文](README.md) · [Browse free offers](#browse) · [Ask AI to help](#ask-ai) · [Data and updates](#data)

<a id="browse"></a>

## Browse free offers

| What you need | What to check first |
| --- | --- |
| [Free tiers and monthly evaluation](docs/free-api-guide.md#recurring) | Reset periods, shared allowances and rate limits |
| [Specific free models and community compute](docs/free-api-guide.md#models-community) | Exact models, eligible routes and queue conditions |
| [New-user grants and one-time trials](docs/free-api-guide.md#credits) | Eligibility, expiry and charges after the grant |
| [Limited-time promotions](docs/free-api-guide.md#promotions) | Scope, end date and subsequent prices |
| [Candidate and historical records](docs/candidate-sources.md) | Missing evidence, retired services and pending reviews |

Once you find an offer, open the [free LLM model directory](docs/free-models.en.md) for Model IDs, endpoints, capabilities and individual review dates. Use the [provider comparison](docs/provider-comparison.md) to compare options. The offers guide, candidates and comparison are currently in Chinese.

### A few official starting points

| Provider · official details | Free offer / review date |
| --- | --- |
| [Google Gemini API / Google AI Studio](https://aistudio.google.com/docs/pricing) | Recurring free tier<br>2026-11-16 |
| [GroqCloud](https://console.groq.com/docs/rate-limits) | Recurring free tier<br>2026-11-16 |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | Recurring free tier<br>2026-11-16 |
| [OpenRouter](https://openrouter.ai/docs/api-reference/limits) | Free router model<br>2026-11-16 |

These selected links retain their policy evidence dates. Free tiers have usage and rate limits; grants and promotions have eligibility or expiry conditions. Check official sources and your account before use. A listed model does not prove free access.

<a id="ask-ai"></a>

## Ask AI to help

Copy this request and adjust the use case and preferences:

> Please read the free API guide, free model directory and provider comparison at https://github.com/Leestars21/free-llm-api-watch.
>
> I need an API to summarize academic papers in a Zotero plugin, with a long context window and preferably OpenAI API compatibility. Compare free allowances, model capabilities, context, rate limits and sign-up requirements.
>
> Check official sources and provide exact Model IDs, endpoints, sign-up links and review dates. Distinguish free tiers, grants, trials and promotions. Identify historical records and anything you cannot verify separately.

Confirm actual availability against provider documentation, your account console and API test results. Keep API keys and private paper material out of public requests.

<a id="data"></a>

## Data and updates

The catalog combines manual policy evidence and automated model checks. The [update workflow](.github/workflows/update-catalog.yml) skips automatic commits when checks fail. A successful fetch does not refresh policy review dates; `active` means the evidence supports the stated conclusion at its review date. See [status definitions](docs/free-api-guide.md#数据状态和接入), in Chinese.

[Official platform review](docs/reference-platform-review.en.md) · [Other AI APIs](docs/related-ai-apis.en.md) · [Changelog](docs/changelog.en.md) · [Privacy and risk](docs/privacy-and-risk.md)

Report record errors or usage problems through [Issues](https://github.com/Leestars21/free-llm-api-watch/issues). See the [contribution guide](CONTRIBUTING.en.md) for data maintenance and local checks. MIT license; see [LICENSE](LICENSE).
