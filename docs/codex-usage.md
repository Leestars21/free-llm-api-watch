# 目录维护说明

查询免费 API 从 [README](../README.md) 开始；修改记录或文档先读 [贡献指南](../CONTRIBUTING.md)。以下命令都在 `free-llm-api-watch/` 仓库目录中执行，使用 Python 3.10+，当前脚本只依赖标准库。

## 离线检查文档

README 和主要目录页由 `scripts/render_docs.py` 生成。修改生成器后，用现有数据重新生成，再检查输出与生成器一致：

```text
python scripts/validate_catalog.py
python scripts/render_docs.py
python -m unittest discover -s tests -p "test_rendered_docs.py"
```

文档整理不需要访问提供商接口，也不应刷新记录的核验日期。

首页按免费方式导航到指南中的实际分组，保留逐条证据日期和可复制的 AI 筛选请求；模型与额度详项留在现有目录。修改分类时同步生成器内的 README 链接与指南锚点，并查看桌面、窄屏和深浅主题下的中英文页面。资源索引以查找效率为主，不为统一视觉添加大图。

## 更新目录证据

人工核验记录在 `data/manual_catalog.json`，提供商配置在 `data/providers.yaml`，中文字段翻译在 `data/translations_zh.json`。修改来源或字段时参照 [目录校验规则](../scripts/validate_catalog.py)，保留可复核的官方链接和实际核验日期。

只有更新目录数据时才运行以下流程；`update_catalog.py` 会联网：

```text
python scripts/update_catalog.py
python scripts/validate_catalog.py
python scripts/score_models.py
python scripts/render_docs.py
python -m unittest discover -s tests -v
```

免费额度、模型是否可用、接口协议和账号资格分别核验。`openai_compatible` 只表示协议兼容性，不证明免费；抓取到模型列表也不证明账号有免费额度。未核实的项目保留其状态，不写成可用推荐。

## 自动维护

独立仓库的 [更新工作流](../.github/workflows/update-catalog.yml) 每日 UTC 00:00 运行，也支持手动触发；来源检查失败时跳过自动提交。[文档工作流](../.github/workflows/validate-docs.yml) 使用现有数据做离线检查。

[子目录工作流模板](../templates/github-actions/update-catalog.yml) 供将此项目放入其他仓库时使用。它与本仓库的实际工作流分开维护；在管理目录中工作时，不修改父目录或相邻项目的工作流。

密钥只放在本地环境变量或 GitHub Secrets，变量名见 [.env.example](../.env.example)。提交短证据和必要字段，保留有用的本地原始资料，但不上传抓取全文、私人账号配置、缓存或 AI 会话。资料边界见 [隐私与风险](privacy-and-risk.md)。
