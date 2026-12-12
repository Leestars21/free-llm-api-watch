# 贡献指南

中文 · [English](CONTRIBUTING.en.md)

欢迎通过 [Issues](https://github.com/Leestars21/free-llm-api-watch/issues) 补充官方来源、指出过期记录或反馈使用问题。请附记录或 Model ID、来源链接、核验日期和观察到的差异，不附 API Key、完整响应或私人账号资料。

## 修改数据与文档

使用 Python 3.10+；当前脚本使用标准库，CI 使用 Python 3.11。人工证据保存在 `data/manual_catalog.json`，提供商配置在 `data/providers.yaml`，中文字段翻译在 `data/translations_zh.json`。具体维护流程见 [目录维护说明](docs/codex-usage.md)。

README 和主要目录页由 `scripts/render_docs.py` 生成。调整结构或文案时修改生成器并同步中英文，不只改输出文件。额度、资格和模型关系必须有对应的官方证据；不要因文档修改而更新核验日期。

只调整文档时，可以离线检查现有目录并生成页面：

```text
python scripts/validate_catalog.py
python scripts/render_docs.py
python -m unittest discover -s tests -p "test_rendered_docs.py"
```

提交前检查相对链接、图片引用、README 的实际显示和 Git diff。需要调整数据解析或推荐规则时，再运行相关测试。自动抓取会访问提供商接口，只有维护数据时才运行，不用来证明文档修改有效。

## 资料与提交

保留有用的本地核验材料，但只提交有再分发条件且经过脱敏的短证据和必要字段。不要提交缓存、抓取全文、账号配置、AI 会话、测试输出或任务报告；隐私边界见 [隐私与风险](docs/privacy-and-risk.md)。

PR 简述数据或读者路径的具体问题、改动和相关验证。优先更新现有说明和有意义的变更记录，不新增阶段总结。
