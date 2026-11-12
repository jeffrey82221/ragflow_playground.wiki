<head></head><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">下面根據 RAGFlow v1.0.0 tag 的原始碼整理（2026-11-06 發布）。設定入口其實有三種，不只兩種：</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong><code>.env</code></strong>：<code>docker-compose.yml</code><span class="Apple-converted-space"> </span>會用<span class="Apple-converted-space"> </span><code>env_file: .env</code><span class="Apple-converted-space"> </span>把整份檔注入 container，Go 服務直接讀這些環境變數（<a href="https://github.com/infiniflow/ragflow/blob/v1.0.0/docker/docker-compose.yml">docker-compose.yml</a>、<a href="https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/common/environments.go">environments.go</a>）。</li><li><strong><code>service_conf.yaml.template</code></strong>：也是在部署時設定，但要改 template 檔或另外掛載。只有寫成<span class="Apple-converted-space"> </span><code>${VAR}</code><span class="Apple-converted-space"> </span>的欄位會從<span class="Apple-converted-space"> </span><code>.env</code><span class="Apple-converted-space"> </span>帶入值（<a href="https://github.com/infiniflow/ragflow/blob/v1.0.0/docker/service_conf.yaml.template">service_conf.yaml.template</a>）。</li><li><strong>UI</strong>：每個 tenant 自己設定，資料存在資料庫裡。</li></ul><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">外部 API 與設定位置</h2>


| 類別 | 外部服務／API | 對效能的貢獻 | `.env` | `service_conf` | UI |
|---|---|---|---|---|---|
| Chat LLM | OpenAI、Anthropic、Gemini、DeepSeek、Qwen、Azure、Bedrock、vLLM、Ollama 等，共 91 家（[[llm_factories.json](https://github.com/infiniflow/ragflow/blob/v1.0.0/conf/llm_factories.json)](https://github.com/infiniflow/ragflow/blob/v1.0.0/conf/llm_factories.json)） | 回答品質、Agent 推理、知識圖譜與 Wiki 抽取 | ✗（程式有定義 `OPENAI_API_KEY`，但沒有地方使用） | △ `user_default_llm.chat_model`，作為新 tenant 的預設 | ✓ 設定 > 模型供應商（主要入口） |
| Embedding | 外部：OpenAI、Jina、Voyage、Cohere、SiliconFlow 等；或自架 TEI | 檢索召回率 | △ 只能設自架 TEI：`TEI_MODEL`、`TEI_HOST`，再加 profile `tei-cpu`／`tei-gpu` | ✓ 預設 `embedding_model` 指向 TEI | ✓ |
| Rerank | Jina、Cohere、Voyage、NVIDIA、Qwen、SiliconFlow 等 | 排序精準度 | ✗（只有 `RERANK_TOKEN_LIMIT_MODE` 這種行為參數） | △ `rerank_model` | ✓ |
| VLM（Image2Text） | Gemini、OpenAI、Moonshot、VolcEngine 等 | 圖片、圖表、掃描 PDF 的理解 | ✗ | △ `image2text_model` | ✓ |
| ASR／TTS | OpenAI、Qwen、Fish Audio、Tencent Cloud、Xinference 等 | 語音輸入與輸出 | ✗ | △ `asr_model` | ✓ |
| PDF 解析／OCR | MinerU | 版面與表格解析品質 | ✓ `MINERU_APISERVER`、`MINERU_API_KEY`、`MINERU_BACKEND`、`MINERU_SERVER_URL`，有設定就會自動加入供應商清單（[[model_service.go](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/service/model_service.go)](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/service/model_service.go)） | ✗ | ✓ 模型供應商的 OCR 類 |
| | PaddleOCR | 同上 | ✓ `PADDLEOCR_BASE_URL`、`PADDLEOCR_API_URL`、`PADDLEOCR_ACCESS_TOKEN` | ✗ | ✓ |
| | OpenDataLoader、SoMark、MonkeyOCR | 同上 | ✓ `OPENDATALOADER_*`、`SOMARK_*`、`MONKEYOCR_*` | ✗ | ✓ OpenDataLoader、SoMark |
| | Mistral OCR | 同上 | ✗ | ✗ | ✓ 只能在 UI 設定 |
| | Docling Server | 同上 | ✓ `USE_DOCLING`、`DOCLING_SERVER_URL`、`DOCLING_API_KEY` | ✗ | ✗ |
| | Tencent TCADP | 同上 | ✓ `TCADP_APISERVER_URL`、`TCADP_API_KEY` | ✓ `tcadp_config` | ✗ |
| Agent 搜尋工具（可用 env 當備援） | Tavily（含 Extract）、Querit、DeepL、QWeather | 即時網路資訊、翻譯、天氣 | ✓ `TAVILY_API_KEY`、`QUERIT_API_KEY`、`DEEPL_API_KEY`、`QWEATHER_API_KEY` | ✗ | ✓ Agent 節點的 `api_key` 會優先使用 |
| Agent 搜尋工具（只能在 UI 設） | Google（走 SerpAPI）、You.com、Sofya、Search1API、Keenable、BGPT、TuShare | 搜尋、學術、金融資料 | ✗（Keenable 只能用 `KEENABLE_API_URL` 改網址） | ✗ | ✓ 只能填在 Agent 節點 |
| Agent 免金鑰工具 | DuckDuckGo、Wikipedia、ArXiv、PubMed（填 email）、Google Scholar、Yahoo Finance、GitHub 搜尋、SearXNG（填自架網址） | 補充公開資訊 | ✗ | ✗ | ✓ 只需在節點設定參數 |
| 程式碼執行 Sandbox | 自架 executor、Aliyun AgentRun、E2B、UCloud、Tenki、SSH | Code 節點 | ✓ `SANDBOX_*`、`AGENTRUN_*`、`UCLOUD_SANDBOX_API_KEY`、`TENKI_API_KEY`、`SSH_*` | ✗ | ✓ Admin UI 的 Sandbox Settings |
| MCP Server（RAGFlow 當 client 連出去） | 外部 MCP 工具 | 擴充 Agent 能用的工具 | ✗（`RAGFLOW_MCP_*` 是讓 RAGFlow 自己當 MCP server，方向相反） | ✗ | ✓ 設定 > MCP |
| 資料來源同步 | Confluence、Notion、Google Drive、Gmail、S3、Jira、GitHub、GitLab、Slack、SharePoint、Salesforce 等，約 40 種 | 自動匯入知識 | △ Google Drive／Gmail 的 OAuth：`OAUTH_GOOGLE_DRIVE_CLIENT_ID`／`SECRET`、`*_WEB_OAUTH_REDIRECT_URI` | ✗ | ✓ 設定 > 資料來源，憑證在這裡填 |
| 聊天頻道 | 後端已實作：Telegram、Discord、飛書、DingTalk、WeCom、LINE、QQBot、WhatsApp | 讓 Agent 接到 IM 平台 | △ WhatsApp gateway：`WHATSAPP_GATEWAY_*` | ✗ | ✓ 設定 > Chat Channel |
| Agentic RAG 判斷模型（進階） | 外部判斷用 LLM 端點 | 檢索決策與篩選 | ✓ `RAGFLOW_DECISION_URL`、`RAGFLOW_DECISION_KEY`、`RAGFLOW_DECISION_MODEL` | ✗ | ✗ |
| 寄信 SMTP | 郵件伺服器 | 邀請成員、重設密碼 | ✗ | ✓ `smtp` 區段 | ✗ |
| 雲端物件儲存 | S3、OSS、Azure Blob、GCS | 取代 MinIO | ✓ OSS 用 `STORAGE_IMPL`、`ACCESS_KEY`、`SECRET_KEY`、`ENDPOINT` | ✓ `s3`、`azure`、`gcs` 區段 | ✗ |

## 外部 開源 API 與設定位置


| 類別 | 外部服務／API | 對效能的貢獻 | `.env` | `service_conf` | UI |
|---|---|---|---|---|---|
| Chat LLM | DeepSeek、Qwen、vLLM、Ollama 等，共 91 家（[[llm_factories.json](https://github.com/infiniflow/ragflow/blob/v1.0.0/conf/llm_factories.json)](https://github.com/infiniflow/ragflow/blob/v1.0.0/conf/llm_factories.json)） | 回答品質、Agent 推理、知識圖譜與 Wiki 抽取 | ✗（程式有定義 `OPENAI_API_KEY`，但沒有地方使用） | △ `user_default_llm.chat_model`，作為新 tenant 的預設 | ✅ 設定 > 模型供應商（主要入口） |
| Embedding | • nomic-embed-text：輕量、英文 RAG 效果極佳（768 維度）。
• bge-m3 / bge-large-zh：支援多語言（中文表現優異）。
• qwen3-embedding：支援更大上下文長度。；或自架 TEI | 檢索召回率 | △ 只能設自架 TEI：`TEI_MODEL`、`TEI_HOST`，再加 profile `tei-cpu`／`tei-gpu` | ✅ 預設 `embedding_model` 指向 TEI | ✅ |
| Rerank | Jina、Cohere、Voyage、NVIDIA、Qwen、SiliconFlow 等 | 排序精準度 | ✗（只有 `RERANK_TOKEN_LIMIT_MODE` 這種行為參數） | △ `rerank_model` | ✓ |
| VLM（Image2Text） | Gemini、OpenAI、Moonshot、VolcEngine 等 | 圖片、圖表、掃描 PDF 的理解 | ✗ | △ `image2text_model` | ✓ |
| ASR／TTS | OpenAI、Qwen、Fish Audio、Tencent Cloud、Xinference 等 | 語音輸入與輸出 | ✗ | △ `asr_model` | ✓ |
| PDF 解析／OCR | MinerU | 版面與表格解析品質 | ✓ `MINERU_APISERVER`、`MINERU_API_KEY`、`MINERU_BACKEND`、`MINERU_SERVER_URL`，有設定就會自動加入供應商清單（[[model_service.go](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/service/model_service.go)](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/service/model_service.go)） | ✗ | ✓ 模型供應商的 OCR 類 |
| | PaddleOCR | 同上 | ✓ `PADDLEOCR_BASE_URL`、`PADDLEOCR_API_URL`、`PADDLEOCR_ACCESS_TOKEN` | ✗ | ✓ |
| | OpenDataLoader、SoMark、MonkeyOCR | 同上 | ✓ `OPENDATALOADER_*`、`SOMARK_*`、`MONKEYOCR_*` | ✗ | ✓ OpenDataLoader、SoMark |
| | Mistral OCR | 同上 | ✗ | ✗ | ✓ 只能在 UI 設定 |
| | Docling Server | 同上 | ✓ `USE_DOCLING`、`DOCLING_SERVER_URL`、`DOCLING_API_KEY` | ✗ | ✗ |
| | Tencent TCADP | 同上 | ✓ `TCADP_APISERVER_URL`、`TCADP_API_KEY` | ✓ `tcadp_config` | ✗ |
| Agent 搜尋工具（可用 env 當備援） | Tavily（含 Extract）、Querit、DeepL、QWeather | 即時網路資訊、翻譯、天氣 | ✓ `TAVILY_API_KEY`、`QUERIT_API_KEY`、`DEEPL_API_KEY`、`QWEATHER_API_KEY` | ✗ | ✓ Agent 節點的 `api_key` 會優先使用 |
| Agent 搜尋工具（只能在 UI 設） | Google（走 SerpAPI）、You.com、Sofya、Search1API、Keenable、BGPT、TuShare | 搜尋、學術、金融資料 | ✗（Keenable 只能用 `KEENABLE_API_URL` 改網址） | ✗ | ✓ 只能填在 Agent 節點 |
| Agent 免金鑰工具 | DuckDuckGo、Wikipedia、ArXiv、PubMed（填 email）、Google Scholar、Yahoo Finance、GitHub 搜尋、SearXNG（填自架網址） | 補充公開資訊 | ✗ | ✗ | ✓ 只需在節點設定參數 |
| 程式碼執行 Sandbox | 自架 executor、Aliyun AgentRun、E2B、UCloud、Tenki、SSH | Code 節點 | ✓ `SANDBOX_*`、`AGENTRUN_*`、`UCLOUD_SANDBOX_API_KEY`、`TENKI_API_KEY`、`SSH_*` | ✗ | ✓ Admin UI 的 Sandbox Settings |
| MCP Server（RAGFlow 當 client 連出去） | 外部 MCP 工具 | 擴充 Agent 能用的工具 | ✗（`RAGFLOW_MCP_*` 是讓 RAGFlow 自己當 MCP server，方向相反） | ✗ | ✓ 設定 > MCP |
| 資料來源同步 | Confluence、Notion、Google Drive、Gmail、S3、Jira、GitHub、GitLab、Slack、SharePoint、Salesforce 等，約 40 種 | 自動匯入知識 | △ Google Drive／Gmail 的 OAuth：`OAUTH_GOOGLE_DRIVE_CLIENT_ID`／`SECRET`、`*_WEB_OAUTH_REDIRECT_URI` | ✗ | ✓ 設定 > 資料來源，憑證在這裡填 |
| 聊天頻道 | 後端已實作：Telegram、Discord、飛書、DingTalk、WeCom、LINE、QQBot、WhatsApp | 讓 Agent 接到 IM 平台 | △ WhatsApp gateway：`WHATSAPP_GATEWAY_*` | ✗ | ✓ 設定 > Chat Channel |
| Agentic RAG 判斷模型（進階） | 外部判斷用 LLM 端點 | 檢索決策與篩選 | ✓ `RAGFLOW_DECISION_URL`、`RAGFLOW_DECISION_KEY`、`RAGFLOW_DECISION_MODEL` | ✗ | ✗ |
| 寄信 SMTP | 郵件伺服器 | 邀請成員、重設密碼 | ✗ | ✓ `smtp` 區段 | ✗ |
| 雲端物件儲存 | S3、OSS、Azure Blob、GCS | 取代 MinIO | ✓ OSS 用 `STORAGE_IMPL`、`ACCESS_KEY`、`SECRET_KEY`、`ENDPOINT` | ✓ `s3`、`azure`、`gcs` 區段 | ✗ |


✓ 表示支援，△ 表示部分支援或只當預設值，✗ 表示不支援。

## 部署建議

- **全部要用 UI 設定**：所有 LLM、Embedding、Rerank、VLM、TTS/ASR 的 API key，以及 Agent 搜尋工具、MCP、資料來源、聊天頻道。
- **可以只用 `.env` 設定**：PDF 解析服務（MinerU、PaddleOCR、Docling、TCADP 等）、Tavily／Querit／DeepL／QWeather 的全域備援金鑰、Sandbox 供應商，以及自架 TEI embedding。
- **要改 `service_conf.yaml.template`**：SMTP，以及新 tenant 預設使用哪個模型（`user_default_llm`）。

## 注意事項

- 社群版的 OAuth/OIDC 登入是空實作，`ParseOAuthConfig` 直接回傳 nil（[[stub.go](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/server/config/stub.go)](https://github.com/infiniflow/ragflow/blob/v1.0.0/internal/server/config/stub.go)），應該屬於企業版功能。
- 前端的聊天頻道清單列了約 25 種，但後端 v1.0.0 只實作了上表那 8 種。
- Agent 工具清單裡有 Bing，但我在 `internal/agent/tool` 底下找不到對應的 Go 實作。

<sub>Created with [[Perplexity](https://www.perplexity.ai/computer/tasks/df344537-81a9-4367-892e-9bb7b3c124d7)](https://www.perplexity.ai/computer/tasks/df344537-81a9-4367-892e-9bb7b3c124d7)</sub>