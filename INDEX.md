# AI Library — INDEX

> Tra bảng này trước khi grep cả thư viện. Mỗi repo 1 dòng: path, dùng làm gì, keyword.
> Khi thêm repo mới (qua `repos.txt` + `clone.ps1`/`clone.sh`), thêm 1 dòng vào đây.
> Cập nhật: 2026-12-01 — 95 repo / 13 category, clone --depth 1.

## Tra theo nhu cầu

> Việc thường gặp → repo nào, xem chỗ nào. Grep trong thư mục gợi ý trước.

| Cần làm gì | Repo | Xem ở đâu |
|---|---|---|
| UI màn hình hoàn chỉnh (login, dashboard...) | Best-Flutter-UI-Templates | root theo tên app mẫu |
| State management Flutter | riverpod | `examples/` |
| Animation Flutter | flutter_animate | `example/` |
| Chart / biểu đồ | fl_chart | `example/` |
| Chart nến trading trên web (TS) | tradecanvas (lõi, 0 deps, có thị trường VN), klinechart-ui-core (terminal React) | tradecanvas `packages/core/src/`, `packages/commons/`; klinechart `src/features/chart/` |
| Kiến trúc app chuẩn (Compose) | nowinandroid | `feature/`, `core/` |
| Multi-agent / workflow AI | langgraph, crewAI, autogen | `examples/` mỗi repo |
| RAG / chain / retriever | langchain | `libs/langchain/`, `docs/` |
| Coding agent + sandbox | OpenHands | `openhands/` |
| API async Python | fastapi | `docs_src/` (example theo chủ đề) |
| Scraping / browser automation | playwright-python | `examples/`, `tests/` |
| Kết nối sàn crypto | ccxt | `examples/` |
| Backtest chiến lược | vectorbt (nhanh), backtrader (truyền thống), freqtrade (bot đủ) | vectorbt `examples/`, backtrader `samples/` |
| OCR (có tiếng Việt) | PaddleOCR | `paddleocr/`, `docs/` |
| PDF / convert tài liệu | PyMuPDF, markitdown | `docs/`, `packages/` |
| Workflow automation | n8n, activepieces | `packages/nodes-base/`, `packages/pieces/` |
| Recipe Claude API (tool use, agent, vision, skill, eval, giảm chi phí) | claude-cookbooks | `capabilities/`, `tool_use/`, `claude_agent_sdk/`, `patterns/agents/`, `cost_optimization/`, `skills/` |
| Recipe OpenAI API | openai-cookbook | `examples/` |
| Browser agent (LLM điều khiển browser) | browser-use | `examples/`, `browser_use/` |
| Crawl web ra markdown cho LLM | crawl4ai | `docs/`, `crawl4ai/` |
| Bot Telegram | python-telegram-bot | `examples/` |
| Indicator kỹ thuật (RSI, MACD...) | pandas-ta-classic | `pandas_ta_classic/`, `examples/` |
| Market making / arbitrage | hummingbot | `hummingbot/`, `scripts/` |
| App Flutter production thật | localsend | `app/`, `core/` |
| Parse tài liệu phức tạp (layout, bảng) | docling | `docling/`, `docs/` |
| Gen ảnh/video workflow | ComfyUI | `comfy/`, `comfy_extras/` |
| Dựng video/intro bằng code (không AI gen) + nhạc tổng hợp + QA gate | code-showreel | `render.py`, `music.py`, `check.py`, `.claude/skills/code-showreel/` |
| Giới hạn chi tiêu / policy engine cho agent hoặc bot (kiểm ngoài LLM) | automaton | `src/agent/policy-rules/`, `src/types.ts` |
| Tra cứu best practice Claude Code (agents, commands, skills, hooks, MCP, workflow) | claude-code-best-practice | `best-practice/`, `implementation/`, `orchestration-workflow/` |
| PDF ghép/tách/nén nhẹ (Python) | KillerPDF | root |
| Học cách tự viết lại hệ thống từ đầu (compiler, database, git, docker, redis...) | build-your-own-x | root (README danh mục theo chủ đề, đa ngôn ngữ) |
| An sao tử vi, đổi âm–dương lịch, can chi, giờ mặt trời thật | ziwei-doushu | `lib/ziwei/algorithm.ts`, `lib/ziwei/lunar-solar.ts`, `lib/ziwei/clock-adjust.ts` |
| PDF app đầy đủ tính năng (edit, sign, OCR, convert, merge/split, API) | Stirling-PDF | `app/`, `docs/` |
| PDF desktop app (Electron) giao diện tiếng Việt, xử lý offline | cit-pdf | `desktop/src/`, `src/` |
| TTS tiếng Việt + voice cloning | VieNeu-TTS | `examples/`, `src/` |
| Context DB / memory cho agent (VFS + git versioning) | OpenViking | `crates/ragfs/`, `openviking/retrieve/` |
| Cài / trim Claude Code (giảm context) | everything-claude-code | `scripts/install-plan.js`, `manifests/` |
| Cho agent đọc nội dung sau tường đăng nhập (Twitter/Reddit/XHS/LinkedIn) + pattern doctor/probe/skill-router | agent-reach | `agent_reach/probe.py`, `agent_reach/channels/base.py`, `agent_reach/skill/` |
| Vẽ diagram HTML tương tác (architecture/sequence/ERD/workflow…) hoặc trang explainer từ mô tả / repo code | archify | `archify/SKILL.md`, `archify/schemas/`, `archify/examples/` |
| Pháp lý/thuế công ty một người VN, chuyển HKD lên công ty, bảng hiệu lực văn bản | opc-vn-business-law | `references/00-legal-status.md`, `references/06-conversion-playbook.md`, `assets/` |
| Kho skill cho agent (150 skill đóng gói sẵn: devops, finance, research, creative, mlops...) | hermes-agent | `optional-skills/` theo nhóm |
| Dựng app self-host sau Tailscale (sidecar, HTTPS MagicDNS, không bind IP tailnet cứng) | ScaleTail | `templates/service-template/`, `services/<app>/compose.yaml`, `documentation/standard-setup.md` |
| Tách giao dịch thu/chi từ mail ngân hàng (regex theo ngân hàng khai trong JSON, phân loại theo từ khoá) | finitum | `src/parsers/regex.json`, `src/parsers/parser.py`, `src/parsers/base.py` |
| Mẫu mail biến động số dư Timo (regex tăng/giảm, số dư, nội dung) + báo Telegram | Timo-Gmail-Tracker-GAS-Timo-Telegram, eWatcherBanking | `bot.js`, `app/main.py` |
| Giải mã ngược binary bằng AI (matching decompilation khớp từng byte) + cho agent điều khiển/test game | Yu-Gi-Oh-Forbidden-Memories-Recompiled | `notes/decompilation-workflow.md`, `notes/agent-control.md`, `notes/decompilation-plan.md` |

## Flutter

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| awesome-flutter | `Flutter\awesome-flutter` | Danh mục package/tutorial Flutter — tra cứu tìm package theo nhu cầu | awesome, list, package |
| samples | `Flutter\samples` | Sample chính thức của Flutter team — pattern chuẩn cho mọi chủ đề (navigation, isolate, add-to-app, desktop...) | sample, official, pattern, demo |
| Best-Flutter-UI-Templates | `Flutter\Best-Flutter-UI-Templates` | Template UI hoàn chỉnh (hotel, fitness, course...) — copy layout/screen | ui, template, screen, card |
| flutter_animate | `Flutter\flutter_animate` | Animation declarative 1 dòng — fade, scale, slide, shimmer, blur | animation, fade, scale, slide, shimmer |
| flex_color_scheme | `Flutter\flex_color_scheme` | Theme Material 3 nâng cao — light/dark, color scheme | theme, material3, dark mode, color |
| riverpod | `Flutter\riverpod` | State management chuẩn — provider, async, codegen; xem `examples/` | state, provider, riverpod, async |
| fl_chart | `Flutter\fl_chart` | Chart thuần Dart — line, bar, pie, radar; xem `example/` | chart, graph, line, bar, pie |
| getwidget | `Flutter\getwidget` | Thư viện widget dựng sẵn (button, card, carousel...) | widget, button, card, carousel |
| localsend | `Flutter\localsend` | App production thật (share file cross-platform, Riverpod) — tham khảo kiến trúc app hoàn chỉnh; xem `app/` | production, architecture, riverpod, cross-platform |

## Android

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| awesome-android-ui | `Android\awesome-android-ui` | Danh mục thư viện UI Android — tra cứu | awesome, ui, animation |
| nowinandroid | `Android\nowinandroid` | App mẫu chính thức Google — kiến trúc chuẩn Compose + Hilt + Room | compose, architecture, hilt, modular |
| compose-samples | `Android\compose-samples` | Bộ sample Jetpack Compose chính thức (JetNews, Jetsnack...) | compose, sample, ui, animation |

## AI / Agent

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| langgraph | `AI\langgraph` | Framework agent dạng graph — state machine, multi-agent, checkpoint | agent, graph, workflow, langchain |
| crewAI | `AI\crewAI` | Multi-agent theo vai trò (crew) — task delegation | agent, crew, role, multi-agent |
| autogen | `AI\autogen` | Framework multi-agent của Microsoft — conversation, group chat | agent, autogen, conversation, microsoft |
| OpenHands | `AI\OpenHands` | Coding agent tự hành hoàn chỉnh — sandbox, browser, runtime; xem `openhands/` | coding agent, sandbox, autonomous, runtime |
| langchain | `AI\langchain` | Framework LLM app — chain, RAG, retriever, integration; xem `libs/langchain/` | llm, rag, chain, retriever, embedding |
| claude-cookbooks | `AI\claude-cookbooks` | Recipe chính thức Claude API — tool use, agent SDK, vision, extended thinking, **Skills**, **eval**, **cost optimization** (prompt caching / Batch API −50%), **Managed Agents**, 5 pattern agent (chaining, routing, parallel, orchestrator-workers, evaluator-optimizer); xem `capabilities/`, `tool_use/`, `patterns/agents/`, `cost_optimization/`, `skills/`, `managed_agents/` | claude, anthropic, tool use, agent sdk, recipe, skill, eval, prompt cache, batch, classification, rag, citation |
| openai-cookbook | `AI\openai-cookbook` | Recipe chính thức OpenAI API — 260 notebook theo chủ đề; xem `examples/` (lưu ý: repo sparse-checkout, xem ghi chú cuối file) | openai, gpt, recipe, notebook |
| browser-use | `AI\browser-use` | Agent điều khiển browser bằng LLM (Playwright) — form, click, extract; xem `examples/` | browser agent, playwright, automation, llm |
| crawl4ai | `AI\crawl4ai` | Crawler tối ưu cho LLM — output markdown sạch, extract có cấu trúc; xem `docs/` | crawl, scraping, markdown, extract |
| firecrawl | `AI\firecrawl` | API crawl/scrape/search web cho agent (AGPL-3.0). Dùng qua cloud cần tài khoản + API key; tự host bằng `docker-compose.yaml` (7 service, API mặc định không xác thực, giới hạn container api 8G + playwright 4G); xem `SELF_HOST.md`, `skills/` (5 skill). Đã có crawl4ai chạy cục bộ miễn phí — đánh giá 14/11/2026: chưa cài | crawl, scrape, search, mcp, self-host, agpl |
| last30days-skill | `AI\last30days-skill` | Skill Claude Code nghiên cứu một chủ đề trong 30 ngày gần nhất trên Reddit/HN/Polymarket/GitHub (không cần key), YouTube qua yt-dlp, X qua cookie Firefox hoặc API (MIT, Python ≥3.12, không hook, không telemetry); cài `/plugin marketplace add mvanhorn/last30days-skill`; xem `skills/last30days/SKILL.md`, `SECURITY.md`, `CONFIGURATION.md` | research, trend, reddit, hackernews, youtube, x, skill |
| claude-code-best-practice | `AI\claude-code-best-practice` | Tổng hợp best practice Claude Code — agents, commands, skills, hooks, MCP, settings, orchestration (Command→Agent→Skill), so sánh nhiều dev workflow (Superpowers, Spec Kit...); xem `best-practice/`, `implementation/`, `orchestration-workflow/`, `tips/` | claude code, agent, command, skill, hook, mcp, workflow, best practice |
| agent-reach | `AI\agent-reach` | CLI cho agent đọc/search 15 nền tảng (Twitter, Reddit, YouTube, GitHub, Bilibili, 小红书, LinkedIn, RSS, web) — **KHÔNG phải wrapper**: nó chỉ cài tool upstream + `doctor` + SKILL.md dạy agent gọi CLI gốc. Học: probe thật thay vì `which()` (`probe.py`), backend list có thứ tự + fallback (`channels/base.py`), scrub secret ở output boundary (`utils/text.py`), atomic write chmod 600 chống symlink (`config.py`), contract test cho adapter (`tests/test_channel_contracts.py`). Cookie login = rủi ro khoá acc, xem SECURITY.md trước khi dùng thật | agent, cli, scraping, twitter, reddit, youtube, cookie, doctor, health check, probe, fallback, skill, mcp |
| rea | `AI\rea` | REA "Reverse Engineer Anything" (morluto/rea, MIT): một MCP server cho agent dịch ngược binary native, app, hành vi runtime (bridge Hopper/Frida…). Bản chính chủ chỉ ở `morluto/rea` / rea.tools / npm `rea-agents` — repo cùng tên khác có thể là bản nhái. Clone nông 20/11/2026 (commit `8bb01b5`), **chưa cài** (`npx rea-agents setup` chưa chạy). Xem `README.md`, `docs/`, `src/`, `mcp.json` | reverse engineering, dịch ngược, decompile, binary, mcp, frida, hopper, agent |
| hallmark | `AI\hallmark` | Skill thiết kế web/landing page chống "AI slop" (Nutlope / Together AI, MIT, 58k sao): 50 theme ở `skills/hallmark/references/themes/` (mỗi theme 1 file ≤8 KB), luật "Floor" (token màu/font ở `:root`, `:focus-visible`, không `transition: all`, `overflow-x: clip`…), `scripts/sloplint.mjs` soát trang ở 8 khổ màn hình, `/hallmark redesign|audit <path>`. **Chưa cài**: `install-hook.mjs` sẽ thêm hook; `imagegen.mjs` gọi api.together.xyz nếu có `TOGETHER_API_KEY` (không có thì bỏ qua). Hợp dùng khi làm web/dashboard cho bot, landing OneShot | design, ui, landing page, anti-ai-slop, theme, lint, css, skill |
| hermes-agent | `AI\hermes-agent` | Agent tự hành của NousResearch — bản upstream của Hermes đang chạy trên CT102. Giá trị chính: **`optional-skills/` 150 skill viết sẵn** (docker, ast-grep, grill-me, stocks, mlops, creative...) để bốc sang Hermes, và **cách dựng system prompt 3 tầng stable/context/volatile** (`agent/system_prompt.py`) — chỉ mục skill nằm đầu dải volatile để không phá prefix cache. Xem thêm `tools/` (memory frozen-snapshot, skills progressive disclosure) | agent, hermes, skill, system prompt, prompt cache, memory, cron, telegram |
| codegraph | `AI\codegraph` | Code graph cho agent (TS + kernel Rust, SQLite/FTS5, MCP 1 tool `codegraph_explore`, tự sync). Chỉ tham khảo, CHƯA cài: telemetry mặc định bật, installer sửa `~/.claude.json` + `settings.json` + `CLAUDE.md`. Đọc `src/resolution/`, `src/mcp/tools.ts`, `docs/benchmarks/` | code graph, call graph, blast radius, tree-sitter, mcp, sqlite |
| graphify | `AI\graphify` | Biến code + docs/PDF/ảnh/video thành knowledge graph (Python, NetworkX, Leiden), ra `graph.json` + `graph.html` + `GRAPH_REPORT.md`; cạnh gắn EXTRACTED/INFERRED. Đã cài CLI trên máy cty (`graphify 0.9.102`, đo 01/12/2026) và đang dùng `graphify update .` cho Thu Chi + `10.Ke Toan` (ra `graphify-out/`, không tốn LLM). Lưu ý khi cài: installer thêm hook Bash/Grep/Read/Glob; docs đi qua LLM. Đọc `ARCHITECTURE.md`, `SECURITY.md`, `graphify/security.py` | knowledge graph, code graph, community, tree-sitter, networkx, obsidian |
| OpenViking | `AI\OpenViking` | Context database cho agent (ByteDance/Volcengine). Rust core `crates/ragfs` = VFS thuần (plugin localfs/s3fs/memfs/kvfs/sqlfs/queuefs + git tự cài trên gitoxide + lock + AES-GCM) — **Apache-2.0**, sạch, đáng đọc/mượn. Não (L0/L1/L2, embedding, retrieval) nằm ở Python `openviking/retrieve`, `session`, `storage` — **AGPL-3.0**. Repo 0.4.x, đổi API nhanh. | context db, agent memory, rag, vfs, rust, ragfs, mcp |
| everything-claude-code (ECC) | `AI\everything-claude-code` | **Không phải repo tham khảo — đây là bộ cài Claude Code.** Chạy `install.ps1` từ đây để cài theo profile/module thay vì bật plugin full (plugin full = 281 skill ≈ 18k token nạp mỗi phiên). Xem plan trước khi cài: `node scripts/install-plan.js --list-profiles` hoặc `--modules <ids>`. Cần `npm install` một lần. | ecc, install, profile, module, context, skill, token |
| automaton | `AI\automaton` | Runtime TypeScript cho agent tự hành có ví (Conway Research): ReAct + heartbeat + SOUL.md, tự sửa code, sinh agent con. **"AI tự kiếm tiền" chỉ là prompt, không có cơ chế thu tiền.** Đáng học: treasury policy kiểm ngoài LLM (`src/types.ts` `DEFAULT_TREASURY_POLICY`), policy rule mỗi file (`src/agent/policy-rules/`), loop detector (`src/agent/loop-detector.ts`), hạ model theo ngân sách (`src/inference/router.ts`), memory nhiều lớp (`src/memory/`). Phân tích đầy đủ: `00.Claude\04.Docs\automaton-research.md`. Chỉ chạy thử trong CT cô lập, ví vài USD | agent, autonomous, policy engine, spend limit, treasury, loop detector, memory, x402, wallet, survival |
| knowledge-work-plugins | `AI\knowledge-work-plugins` | Plugin chính chủ Anthropic cho Claude Cowork/Claude Code theo nghề (finance, legal, sales, data, productivity, HR...) — mỗi plugin gói skill + connector + slash command + sub-agent; mẫu chuẩn để tự viết plugin/skill. **Apache-2.0** | plugin, skill, cowork, claude code, connector, finance, legal |
| Windows-MCP | `AI\Windows-MCP` | MCP server cho computer use trên Windows 10/11 (Python ≥3.14, MIT): điều khiển app qua UI Automation (`src/uia`, `src/tree`), PowerShell, registry, filesystem, process | mcp, windows, computer use, uia, automation, desktop |
| opc-vn-business-law | `AI\opc-vn-business-law` | Skill tham khảo pháp lý–thuế–kế toán cho công ty một người VN (Diginno, CC-BY-4.0 + script MIT, mốc 17/10/2026): chọn mô hình HKD/DNTN/TNHH MTV, checklist chuyển HKD lên công ty, Chủ tịch công ty (Đ85 LDN), kế toán trưởng (NĐ174/TT58/2026), dự thảo Luật DNNVV 2026 Đ20 k8. Đáng học: **bảng trạng thái hiệu lực văn bản** (`references/00-legal-status.md`) làm cổng trước khi trích dẫn. **KHÔNG cài làm skill** (description "BẮT BUỘC dùng" quá rộng). Lỗi soát 26/10: còn hướng dẫn lệ phí môn bài + thuế khoán (NQ 198/2025 đã bỏ từ 01/01/2026 — cần đối chiếu), thiếu miễn TNDN 3 năm DN mới; ví dụ 8 tỷ dùng 20% trong khi bảng ghi 17%; `so_sanh_thue.py:chuan_hoa_ty_le` nhập `--ty-le 1` (1%) bị báo lỗi | pháp lý, thuế, kế toán, tnhh mtv, hộ kinh doanh, chuyển đổi, kế toán trưởng, dnnvv, skill, vietnam |
| archify | `AI\archify` | Agent skill vẽ diagram (Apache-2.0, v3.2): agent viết **JSON-IR** theo schema → `archify/bin/archify.mjs finalize` render ra 1 file HTML standalone tương tác (10 loại: architecture, workflow, sequence, dataflow, lifecycle, erd, class, tree, timeline, waterfall + explainer 1 trang). Node ≥18 thuần, **không cần npm install**; gate validate→deliver→check→browser-check (dùng Chrome máy). Test laptop 25/10: `doctor` OK, `finalize` sequence pass ~12s. Có update-check gọi `tt-a1i.github.io` — tắt bằng env `ARCHIFY_UPDATE_CHECK_DISABLED=1`. Đáng học: LLM viết IR có schema thay vì vẽ SVG trực tiếp, validator sinh sẵn, atomic delivery giữ bản tốt cuối (`bin/finalize.mjs`) | diagram, architecture, sequence, erd, mermaid, html, skill, visualization, explainer, json schema |
| browsentic | `AI\browsentic` | Extension Chrome/Edge/Brave/Arc/Firefox + Bridge local (TypeScript, WXT, Apache-2.0): side panel trong trình duyệt **đang đăng nhập**, Bridge spawn agent CLI sẵn có (claude/codex/agy…) — không API key, không cloud; kiêm MCP server. 52 tool thao tác trang, approval gate, che credential, blocked sites. 1 maintainer, Windows experimental. Clone 27/10/2026 để **phát triển thêm** — muốn sửa code thì fork sang `Meow1088` và làm ngoài thư viện (thư viện không sửa repo con). Đáng học: `docs/internals/transport.md` (pairing), `docs/internals/guardrails.md`, `src/` | browser agent, chrome extension, side panel, mcp, claude code, codex, agy, wxt, typescript |
| my-office | `AI\my-office` | Văn phòng 3D (Next.js 16 + three.js, MIT) cho các phiên Claude Code: mỗi phiên là một nhân vật ngồi bàn, đọc file thì đi thư viện, chạy lệnh thì vào phòng server; duyệt approval ngay trong văn phòng, xem RAM/dev server từng phiên. Port 4310, demo `npm run dev` → `/?demo` (không cần Claude Code). **Cảnh báo:** `bin/cli.mjs install` ghi hook + statusline vào `~/.claude/settings.json` (repo claude-config đồng bộ 3 máy, cấm path Windows) — cài thật thì phải xem diff settings trước. Clone 31/10/2026, dự định đưa vào PhongKeToan | claude code, hooks, 3d, three.js, nextjs, dashboard, session monitor, statusline |
| van-phong-ao-3d | `AI\van-phong-ao-3d` | Văn phòng ảo 3D theo dõi phiên Claude Code + Codex (MIT, Node ≥18, 0 dependency npm; three.js 0.160 + addons tải từ CDN jsdelivr). Đáng đọc `public/index.html`: công thức cảnh đẹp mà nhẹ — `MeshStandardMaterial` + môi trường PMREM (`RoomEnvironment`) + tone mapping ACES + bóng mềm 2048, vân gỗ/thảm vẽ bằng canvas, robot capsule + đầu cầu + kính mắt phát sáng (`makeBot`), bàn 2 màn hình + ghế xoay (`makeDesk`), camera nhìn bao quát OrbitControls, nhãn CSS2D, màn hình lớn CSS3D. **Chỉ clone, KHÔNG cài:** `server.js` đọc `~/.claude` + `~/.codex`, có `execFile`; README bảo dán link cho agent tự cài và trỏ sang repo chủ khác (`vinaichatbot-rgb`). Đã dùng làm mẫu cho màn 3D PhongKeToan (12/11/2026) | 3d, three.js, văn phòng ảo, robot, PBR, canvas texture |
| img2threejs | `AI\img2threejs` | Dựng lại vật trong MỘT ảnh mẫu thành mô hình Three.js viết thuần bằng code (Apache-2.0, skill v2.0.1 cho Claude Code/Codex): `SKILL.md` là file định tuyến, `forge/` là script Python stdlib (state → assessment → spec → build theo pass → chụp → so ảnh → review, tối đa 6 vòng sửa), `grimoire/` là sổ tay từng bước. Repo tự ước tính 80–180k token/món (`docs/TOKEN_COST.md`, chưa phải số đo). **Chỉ clone, KHÔNG cài:** cài chuẩn là `npx img2threejs install` (link skill vào `~/.claude/skills`); soát tĩnh 12/11/2026: `forge/` không gọi mạng, mạng chỉ ở `bin/`, `scripts/ci/`, `integrations/vision` (tải model MediaPipe). Plugin riêng `img2threejs/plugin-img2glb` (chưa clone) gọi Space Hugging Face `trellis-community/TRELLIS` ra file GLB — đo 12/11: 35 giây/món, 1,58 MB, 16.400 tam giác, hạn mức ẩn danh hết sau 1 lần gọi/ngày. Đang thử cho màn 3D PhongKeToan (12/11/2026) | image to 3d, three.js, procedural, glb, trellis, skill |
| van-phong-ai | `AI\van-phong-ai` | "Công ty ảo" chạy `claude -p` ra lệnh qua Telegram + bảng điều khiển web `localhost:8080` (Phạm Linh / toihocai.com; giấy phép riêng: dùng + sửa tự do, cấm bán lại; tạo 12/11/2026, mọi commit trong 1 ngày). 1 file `van_phong.py` ~1.490 dòng stdlib + `index.html`. Vai sẵn: CEO chia việc (chờ bấm ✅), Thư Ký giữ khay việc theo mốc giờ, Kế Toán ghi `/thu` `/chi`. Đáng học: đọc `stream-json` để báo tiến độ từng bước tool lên Telegram (`goi_claude`, `mo_ta_cong_cu`), khoá 1 việc + hàng chờ + `/tieptuc` khi hết lượt, tự thử lại bằng model khác, `che_bi_mat` trước khi gửi báo lỗi. **Chỉ clone, KHÔNG cài** (soát tĩnh 21/11/2026, chưa chạy): `--allowedTools` có `Read` + `WebFetch` không giới hạn đường dẫn (README nói chỉ trong `van-phong/` — chưa đo); không tách config nên nạp cả `~/.claude` của máy; ăn chung hạn mức gói; `CAI-DAT.bat` có thể thêm shortcut Startup | claude -p, telegram bot, multi agent, stream-json, hàng chờ, văn phòng ai, dashboard |
| plugins (cursor/plugins) | `AI\plugins` | Kho plugin chính thức của Cursor (MIT theo từng plugin, repo gốc không khai licence chung; 18k sao lúc 22/11/2026). Ba khối: `third_party/` (mỗi hãng 1 `mcp.json` trỏ URL MCP chính hãng — dùng như danh bạ MCP: Gmail, Xero, NetSuite, Interactive Brokers…; vài hãng không có `mcp.json`), `pstack/` (bộ workflow của Lauren Tan: skill "principle", playbook, statechart/TLA+; bản cho Claude Code sinh tự động ở `harness/pstack/claude-code/`, bảng đổi tên tool Cursor → Claude Code ở `docs/harness/claude-code.md`), và plugin lẻ (`cursor-team-kit`, `thermos`, `ralph-loop`, `advisor`, `cli-for-agent`…). Skill đáng chép khi cần: `harness/pstack/claude-code/skills/blast-radius`, `.../show-me-your-work`, `cursor-team-kit/skills/verify-this`, `cli-for-agent/skills/cli-for-agents`. **Chỉ clone, KHÔNG cài `pstack`** (đọc tĩnh 22/11/2026, chưa chạy): `setup-pstack` ghi `~/.claude/rules/pstack-models.md` nạp mọi phiên với mặc định Opus xhigh + panel 3 model (va với chia tầng model); `poteto-mode` cho việc gửi ra ngoài "proceed without asking"; adapter tự ghi `Skill` tool từ chối phần lớn skill pstack | cursor, plugin, skill, mcp url, pstack, blast radius, verify, decision log, cli cho agent |
| system_prompts_leaks | `AI\system_prompts_leaks` | Kho system prompt "lộ" của các sản phẩm AI (asgeirtj, CC0, cập nhật liên tục — commit mới nhất 29/11/2026; clone 30/11/2026, ~2.270 file / 58 MB, toàn văn bản, không có gì để cài). Có Claude.ai, Claude Code (CLI/desktop/cloud/headless theo từng model, kèm `skills/`, `agents/`, `output-styles/`), Claude in Chrome, artifact types, tool definitions API; ChatGPT, Codex, Gemini, Antigravity (`Google/antigravity`), Grok, Cursor, Perplexity, Meta, GLM, Qwen, DeepSeek… Dùng để: học cách hãng lớn viết prompt/skill/tool description khi soạn prompt cho bot riêng (Hermes, Kế Toán, Thu Chi); tra hành vi mặc định của Claude Code/agy khi viết CLAUDE.md, hook, skill (biết luật nào đã có sẵn khỏi lặp); so sánh cách các hãng làm cùng một việc. **Độ tin:** 30/11/2026 đối chiếu `Anthropic/claude-code/claude-code-opus-5.5.md` với prompt thật của phiên Claude Code trên máy cty — khớp nguyên văn 7/7 câu mẫu; riêng `Anthropic/official/` là bản Anthropic tự công bố. Hãng khác chưa đối chiếu. Chỗ đáng đọc: `claude-code/prompts/` (prompt nén hội thoại, plan mode, bộ phân loại auto mode), `reasoning-effort.md`, `claude-code/skills/` (59 skill gốc) | system prompt, prompt engineering, claude code, skill, tool definition, codex, gemini, antigravity, cursor, chatgpt |
| X-Templates | `AI\X-Templates` | Khung phát triển phần mềm có agent AI (www-donghanhcungban-org, MIT, v3.38.0, tạo 04/07/2026; clone 30/11/2026 commit `f907c2d`, ~1.090 file / 35 MB, tài liệu chủ yếu tiếng Việt). Gồm thư viện yêu cầu có ID cố định theo mức MUST/SHOULD/MAY (`framework/01-baseline` → `18-cross-cutting`, ~206 file md: bảo mật, test, vận hành, AI engineering…), ghép blueprint theo loại phần mềm + ngành + cỡ S/M/L (`xt.py compose`), CLI `scripts/xt.py` (`doctor`, `blueprint-status`, `loop`, `pr`, `release-check`, dashboard `app`), mẫu tài liệu `framework/templates/` (spec, ADR, runbook, release), và bộ harness Claude Code `.claude/` (skill `factory`, `autopilot`, `tdd`, `review`, `incident`…; 8 agent executor/reviewer; 12 hook guard). Đáng đọc: `framework/00-method/lifecycle.md` (chọn đường theo cỡ việc), `framework/11-autonomous-loop/`, `.claude/hooks/` (mẫu hook chặn lệnh/sửa file). **Chỉ clone, KHÔNG cài** (đọc README 30/11/2026, chưa chạy): installer cần CPython ≥3.13 + POSIX (Windows phải WSL2/Docker), ghi `.claude/` (hook + `settings.json`) vào repo đích, va với ECC + chia tầng model nếu cài vào dự án của mình | framework, blueprint, checklist, requirement, autopilot, factory, hook, release check, adr, runbook, tiếng việt |
| Understand-Anything | `AI\Understand-Anything` | Plugin Claude Code (chạy được cả Codex, Cursor, Copilot, Gemini CLI, Antigravity…) biến codebase / kho tài liệu thành đồ thị tri thức + dashboard web để xem, tìm, hỏi (Egonex-AI, MIT; clone 01/12/2026 commit `b232f35` ngày 25/11/2026, 538 file / ~55 MB). Lệnh `/understand` (pipeline nhiều agent quét file, hàm, class, phụ thuộc → `.ua/knowledge-graph.json`, lần sau chỉ quét file đổi, `--language vi`), `/understand-dashboard`, `-chat`, `-diff` (ảnh hưởng của thay đổi), `-explain`, `-onboard`, `-domain` (nghiệp vụ: domain → flow → step), `-knowledge` (wiki kiểu Karpathy), `-figma`. Đáng đọc: `understand-anything-plugin/skills/` (9 skill), `agents/` (12 agent: project-scanner, file-analyzer, architecture-analyzer, graph-reviewer, tour-builder…), `packages/core` (parser tree-sitter), `packages/dashboard`, `hooks/` (mẫu hook tự cập nhật sau commit). **Mẫu đáng học cho hệ manager/coder/scout** (đọc 01/12/2026): (1) tự kiểm bằng con số — agent được giao sẵn danh sách và buộc số kết quả bằng đúng tổng đó, tự đếm trước khi ghi (`agents/file-analyzer.md:299-303`); (2) cổng dừng khi lỗi — cho đúng 1 lần sửa, vẫn lỗi thì dừng, không ghi đè kết quả cũ, cấm chép dữ liệu cũ vào cho qua cổng (`skills/understand/SKILL.md:432-440`); (3) coi README/manifest của dự án bị quét là dữ liệu không tin cậy, bỏ qua lệnh nhúng (`SKILL.md:282`, `:606`); (4) việc máy làm được (chia lô, ráp, chuẩn hoá) giao script, LLM chỉ làm phần hiểu nghĩa; (5) agent ghi kết quả trung gian ra đĩa (`.ua/intermediate/`) thay vì trả về ngữ cảnh. Có `READMEs/README.vi-VN.md`. Cùng mảng với `codegraph`, `graphify`; khác `graphify` ở chỗ mỗi nút có tóm tắt do LLM viết + tầng kiến trúc + tour (tốn token), còn `graphify update` dựng từ AST không tốn token và cạnh có nhãn EXTRACTED/INFERRED kèm dòng nguồn. **Chỉ clone, KHÔNG cài** (đọc README 01/12/2026, chưa chạy): cài qua plugin marketplace hoặc `install.ps1` (clone về `~/.understand-anything/repo` + tạo symlink), plugin đăng ký hook `PostToolUse` (Bash) + `SessionStart`; README cảnh báo lần `/understand` đầu ngốn nhiều token. **Đại ka chốt 01/12/2026: chỉ để làm tài liệu tham khảo, không dùng.** Đã chạy thử tay (không cài) trên bản sao Thu Chi: 72 file → 343 nút / 732 cạnh / 8 tầng / tour 13 bước / bài giảng 43 file, 14 agent Sonnet ~1,63 triệu token; tên nhóm file gần như không lên (dashboard chỉ nhận khi trùng ≥ 50% nhóm nó tự tính). Kết quả + script + cách xem lại: `04.Docs\tham-khao\Claude\understand-anything-thu-chi-2026-12-01\` | knowledge graph, codebase, onboarding, dashboard, tour, diff impact, domain, wiki, tree-sitter, plugin, multi-agent |

## Automation

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| n8n | `Automation\n8n` | Workflow automation self-host — node, trigger, webhook; tham khảo khi làm Ai-bao-gia | workflow, automation, webhook, node |
| activepieces | `Automation\activepieces` | Workflow automation TypeScript — connector (pieces) dễ đọc; xem `packages/pieces/` | workflow, pieces, connector, typescript |
| n8n-workflows, n8n-templates (×2), n8nworkflows.xyz | `Automation\...` | Kho workflow n8n mẫu (JSON) để import/tham khảo | n8n, workflow, template, json |
| snmp-topo-lan-card | `Automation\snmp-topo-lan-card` | Card Home Assistant Lovelace vẽ sơ đồ LAN (ISP → pfSense → switch → cổng) từ SNMP Switch Manager, flow theo băng thông thật; 1 file `snmp-topo-lan-card.js`, MIT | home assistant, snmp, lan, topology, pfsense, switch, lovelace |
| ScaleTail | `Automation\ScaleTail` | 134 stack Docker Compose self-host (immich, vaultwarden, paperless, uptime-kuma, ntfy, open-webui…), mỗi app 1 sidecar Tailscale riêng: node tailnet + HTTPS qua `TS_SERVE_CONFIG`, app `network_mode: service:tailscale`, không mở cổng LAN, Funnel tắt. Chỉ tham khảo, KHÔNG cài; lưu ý image `tailscale:latest` không ghim, `TZ` mặc định Amsterdam, MIT | tailscale, sidecar, docker compose, self-host, homelab, magicdns, serve, funnel |
| phonebox | `Automation\phonebox` | Biến điện thoại Android cũ (7+) thành bàn điều khiển/màn phụ cho PC qua USB hoặc Wi-Fi: agent desktop .NET 10 (`agent/PhoneBox.Agent`) + app Android (`android/app`), 120 widget (CPU/GPU/RAM, hạn mức Claude/Codex, phiên Claude Code + duyệt Allow/Deny từ điện thoại, media, macro phím, Home Assistant, webhook), trình sửa layout trên web. Chỉ tham khảo, CHƯA cài, chưa soát telemetry; MIT | android, desk panel, stream deck, widget, system monitor, claude code, usb, adb, dotnet |
| nvmapanel | `Automation\nvmapanel` | Control panel VPS nhẹ (web, DB, mail, app Node/Go, game server), có tiếng Việt. Repo CHỈ có README/CHANGELOG/SECURITY/LICENSE: `install.sh` và panel là file nhị phân trong Releases, mã đóng (EULA); chỉ phần tài liệu là MIT. Cài bằng `curl … \| sudo bash`, không chạy được trong LXC. Chỉ tham khảo, KHÔNG cài | vps, control panel, hosting, cpanel, webmin, closed-source |

## Python

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| fastapi | `Python\fastapi` | Web framework async — API, dependency injection; docs trong `docs/` | api, async, web, pydantic |
| playwright-python | `Python\playwright-python` | Browser automation — scraping, testing | browser, scraping, automation, test |
| python-telegram-bot | `Python\python-telegram-bot` | Framework bot Telegram chuẩn (Hermes/Meme-Bot đang dùng) — handler, webhook, polling; xem `examples/` | telegram, bot, handler, webhook |

## Trading

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| freqtrade | `Trading\freqtrade` | Bot trading crypto hoàn chỉnh — strategy, backtest, risk, hyperopt | bot, strategy, backtest, risk |
| ccxt | `Trading\ccxt` | Thư viện kết nối 100+ sàn — API thống nhất (OKX, Binance...) | exchange, api, okx, binance |
| vnstock | `Trading\vnstock` | Dữ liệu chứng khoán VN — giá, tài chính, VNIndex | vietnam, stock, vnindex, data |
| backtrader | `Trading\backtrader` | Backtest framework truyền thống — strategy, indicator, broker sim; xem `samples/` | backtest, strategy, indicator, cerebro |
| vectorbt | `Trading\vectorbt` | Backtest vectorized (pandas/numba) — quét tham số nhanh, portfolio; xem `examples/` | backtest, vectorized, portfolio, numba |
| pandas-ta-classic | `Trading\pandas-ta-classic` | 250+ indicator kỹ thuật trên pandas (continuation của pandas-ta gốc đã gỡ) | indicator, rsi, macd, ta, pandas |
| hummingbot | `Trading\hummingbot` | Bot market-making/arbitrage production-grade — connector sàn, strategy | market making, arbitrage, connector, strategy |
| OctoBot | `Trading\OctoBot` | Bot trading crypto có Web UI — monorepo `packages/` (trading, evaluators, backtesting, tentacles = plugin strategy/indicator); có connector Polymarket (ký EIP712, neg-risk) ở `packages/tentacles/Trading/Exchange/polymarket`; app GPL-3.0, tentacles LGPL-3.0 | bot, crypto, web ui, tentacles, grid, dca, polymarket |
| tradecanvas | `Trading\tradecanvas` | Thư viện chart trading Canvas2D/WebGL, 0 deps, MIT — 18 loại chart, 134 indicator, 73 công cụ vẽ, adapter Binance/Bybit/…, lệnh kéo trên chart, replay/backtest; **có sẵn thị trường VN** (HOSE/HNX/UPCOM/VN30F, bước giá, trần/sàn, phiên — `packages/commons`); DataFeed riêng chỉ cần `getBars`+`subscribeBars` | chart, candlestick, indicator, webgl, vn market, hose, datafeed |
| klinechart-ui-core | `Trading\klinechart-ui-core` | Terminal trading React 19 + Tailwind v4 trên KlineCharts v10 (Apache-2.0, tạo 10/11/2026, còn non) — toolbar, vẽ, VPVR/FRVP, R:R kéo SL/TP, watchlist/orderbook, i18n có `vi`; ~18 deps | react, terminal, klinecharts, volume profile, risk reward |

## Office

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| markitdown | `Office\markitdown` | Convert mọi file (PDF, Word, Excel, ảnh) sang Markdown — hữu ích cho pipeline AI | pdf, word, excel, markdown, convert |
| PyMuPDF | `Office\PyMuPDF` | Đọc/ghi/render PDF tốc độ cao — extract text, table, ảnh | pdf, extract, render, text |
| PaddleOCR | `Office\PaddleOCR` | OCR đa ngôn ngữ (có tiếng Việt) — detect + recognize, có MCP server; xem `paddleocr/` | ocr, text detection, vietnamese, recognize |
| docling | `Office\docling` | Parse tài liệu phức tạp (PDF/DOCX, layout, bảng) ra format AI-ready | pdf, parse, layout, table, docx |
| KillerPDF | `Office\KillerPDF` | Ghép/tách/nén/xoay PDF gọn nhẹ bằng Python | pdf, merge, split, compress |
| Stirling-PDF | `Office\Stirling-PDF` | Web app PDF đầy đủ tính năng (edit, merge/split, OCR, convert, sign, watermark, API REST) — self-hosted qua Docker; xem `app/`, `docs/` | pdf, editor, ocr, sign, api, self-hosted, docker |
| cit-pdf | `Office\cit-pdf` | BentoPDF đóng gói Electron + Việt hoá 100% (merge/split, nén, OCR offline, ký, in) — mẫu Electron an toàn (contextIsolation, IPC) xem `desktop/src/main.ts`; AGPL-3.0 | pdf, electron, desktop, vietnamese, ocr, i18n |

## Content

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| ComfyUI | `Content\ComfyUI` | Workflow engine gen ảnh/video node-based — nền cho OneShot; xem `comfy/`, `comfy_extras/` | image, video, generation, workflow, node |
| code-showreel | `Content\code-showreel` | Video 12s dựng 100% bằng code (numpy + pillow + ffmpeg): starfield, wireframe 3D, bình minh biển, title + HUD; nhạc tổng hợp bằng numpy; `check.py` kiểm keyframe/frame đen/nháy; kèm skill Claude Code quy trình duyệt khung → render → QA | video, intro, showreel, procedural, ffmpeg, numpy, synth, audio, skill |
| hyperframes | `Content\hyperframes` | HeyGen HyperFrames 0.9.45 — viết HTML, render ra mp4 cục bộ, làm cho agent (Apache-2.0; Node ≥22 + ffmpeg + Chrome; không cần tài khoản để render local; telemetry BẬT mặc định → `npx hyperframes telemetry disable`); 9 skill; xem `skills/`, `docs/quickstart.mdx`, `docs/packages/cli.mdx`, `CREDITS.md` (GSAP + vài font có giấy phép riêng). Clone nặng 1,6 GB | video, html, render, motion, agent, skill, ffmpeg |
| remotion | `Content\remotion` | Dựng video bằng React (giấy phép riêng: miễn phí cho cá nhân và công ty ≤3 người, lớn hơn phải mua Company License — xem `LICENSE.md`); 10 skill ở `packages/skills/skills/`; clone 896 MB | video, react, render, motion, skill |
| Concat | `Content\Concat` | Trình dựng video desktop kiểu CapCut (Rust, AGPL-3.0, v0.2.12): phụ đề tự động, tách giọng, TTS, xoá nền, keyframe, xuất 4K; AI chạy cục bộ; có **MCP server sẵn** (`concat --mcp`, xem `docs/MCP.md`) + JSON-RPC để agent tự cắt video; `logs.rs` ghi rõ không gửi telemetry. Chỉ tham khảo, chưa cài; clone 130 MB | video, editor, capcut, caption, tts, mcp, rust, agent |

## Audio

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| VieNeu-TTS | `Audio\VieNeu-TTS` | TTS tiếng Việt với voice cloning tức thời (vài giây audio mẫu) — chạy on-device, real-time trên CPU, output 24kHz; xem `examples/`, `src/` | tts, text-to-speech, vietnamese, voice cloning, on-device, speech synthesis |

## Reference

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| build-your-own-x | `Reference\build-your-own-x` | Danh mục tutorial tự viết lại hệ thống thật từ đầu (compiler, database, git, docker, redis, web server, blockchain...) đa ngôn ngữ — tra khi cần hiểu cơ chế bên trong trước khi tự implement | tutorial, from scratch, compiler, database, git, docker, redis, learning |
| rexapf-ui-study | `Reference\rexapf-ui-study` | Mổ xẻ giao diện landing page tối kiểu claude.com (rexapf.com, chụp 27/10/2026): token màu/chữ, hero aurora + glow theo chuột, chữ sáng theo cuộn, scrollytelling sticky, reveal + đếm số, kỷ luật hiệu năng/reduced-motion — copy từ `demo.html`, KHÔNG phải repo git (tự làm, không có trong repos.txt) | landing page, dark theme, scrollytelling, scroll animation, hero, css, vanilla js, ui reference |
| ziwei-doushu | `Reference\ziwei-doushu` | Engine an sao Tử Vi Đẩu Số (TypeScript/Next.js, code MIT, dữ liệu CC-BY-4.0) theo hệ 倪海厦《天纪》: lập lá số, tứ hoá, cách cục, cổ thư. Lõi ở `lib/ziwei/` (`algorithm.ts`, `lunar-solar.ts` đổi âm–dương qua `lunar-javascript`, `clock-adjust.ts` giờ mặt trời thật, `dst-cn.ts` giờ mùa hè TQ, `patterns-*.ts`). Chỉ tham khảo, KHÔNG `npm install` (kéo cả Anthropic SDK/pg/redis); bộ dữ liệu giải đoán 56 GB tải riêng, không clone theo. Hợp tham khảo cho app Lịch Âm | tử vi, ziwei, lịch âm, lunar, can chi, tứ hoá, typescript |
| TablePro | `Reference\TablePro` | Database client native, đa engine, nguồn mở (kiểu TablePlus; **AGPL-3.0** ⇒ chỉ tham khảo, không chép code vào sản phẩm đóng). App Apple viết bằng Swift (`apple/`); lõi Rust dùng chung (`core/crates`, xem `core/ARCHITECTURE.md`); Linux GTK4 (`linux/`); Windows C#/WinUI 3 đang làm (`windows/`). Có sẵn `AGENTS.md`/`CLAUDE.md` theo từng phần. Bản clone 195 MB | database client, sql editor, postgres, mysql, nosql, rust, swift, winui, gtk |
| Ghost-Downloader-3 | `Reference\Ghost-Downloader-3` | Trình tải đa luồng nguồn mở kiểu IDM (Python/PyQt, **GPL-3.0** ⇒ chỉ tham khảo). Lõi ở `app/` (`engine.py`, `services/`), plugin giao thức ở `features/` (http, bittorrent, m3u8, ed2k, ftp, yt_dlp, bili, huggingface...), extension trình duyệt GD4B ở `browser_extension/`. Có sẵn `AGENTS.md`/`CLAUDE.md`. Clone 26/11/2026, 37 MB | downloader, idm, multi-thread, torrent, m3u8, yt-dlp, browser extension, pyqt |

## API

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| public-apis | `API\public-apis` | Danh mục API public miễn phí theo chủ đề | api, public, free, list |

## Finance

> Thêm 13/11/2026 cho dự án `03.Apk\01.Thu Chi`. Chỉ clone + soát tĩnh, CHƯA cài, chưa chạy. Ngoài Timo không repo nào có ngân hàng Việt Nam.

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| finitum | `Finance\finitum` | Mail ngân hàng → chi tiêu/chuyển khoản (Python/FastAPI, MIT, ngân hàng Chile). Đáng lấy: luật tách khai trong `src/parsers/regex.json` (thêm ngân hàng = thêm khối JSON), engine `src/parsers/parser.py`, phân loại theo từ khoá chuẩn hoá NFKD `src/parsers/base.py`, chống trùng theo Message-ID `src/email_service/ingest.py`. Hạ tầng nặng (Postgres, Redis, Celery, Dash) — không bê. ⚠️ `infra/email-worker/wrangler.toml` ghi cứng `finitum.app` của tác giả | thu chi, expense, bank email, regex json, category, dedupe |
| eWatcherBanking | `Finance\eWatcherBanking` | Poll IMAP đọc mail biến động số dư Timo để xác nhận nạp tiền (Python/Flask, không có file LICENSE). Đáng lấy: regex Timo trong `app/main.py`. Bẫy cần tránh: đánh dấu đã đọc TRƯỚC khi xử lý ⇒ lỗi giữa chừng mất thư; lưu Redis không bền; ghi cứng số tài khoản mặc định | timo, imap, biến động số dư, vietnam bank |
| Timo-Gmail-Tracker-GAS-Timo-Telegram | `Finance\Timo-Gmail-Tracker-GAS-Timo-Telegram` | Google Apps Script: mail Timo → Google Sheets + Telegram (không có LICENSE). Đáng lấy: regex tăng/giảm/số dư/nội dung trong `bot.js`, ý gắn nhãn Gmail chống trùng. Bẫy: gắn nhãn cả thư không tách được, webhook không kiểm secret, token nằm trong URL | timo, apps script, telegram, google sheets, biến động số dư |
| gmail-statement-fetcher | `Finance\gmail-statement-fetcher` | Tải PDF/ZIP sao kê từ Gmail qua IMAP (Python stdlib, MIT, ngân hàng Đài Loan) — KHÔNG tách giao dịch. Đáng lấy: thêm ngân hàng bằng `config.json`, chống trùng theo UID, chặn ZIP bomb trong `fetcher.py` | sao kê, statement, imap, pdf, config json |
| sage | `Finance\sage` | Mail forward về mail server tự host → Postgres → Grafana (Python, MIT, ngân hàng Mỹ). Chỉ tham khảo schema `docker/db/init/2_init_schema.sql` (lưu thư thô tách riêng bảng giao dịch); hạ tầng quá nặng, không chống trùng thật | email, postgres, grafana, transaction schema |
| firefly-iii | `Finance\firefly-iii` | Quản lý tài chính cá nhân tự host (PHP/Laravel, **AGPL-3**, clone 14/11/2026). Đáng đọc: ngân sách = `BudgetLimit` theo kỳ, 3 kiểu tự động RESET/ROLLOVER/ADJUSTED (`app/Enums/AutoBudgetType.php`); rollover chỉ cộng phần dư dương, âm thì về mức gốc (`app/Jobs/CreateAutoBudgetLimits.php:245-258`). Luật phân loại là dòng DB, chạy cả khi sửa giao dịch ⇒ có thể đè danh mục sửa tay (`app/TransactionRules/Actions/SetCategory.php`) | budget, rollover, rules, category, self-host, laravel |
| actual | `Finance\actual` | Actual Budget (TS monorepo, MIT, 172 MB, clone 14/11/2026). Ngân sách kiểu phong bì: `leftover = budgeted + spent + carryover` (`packages/loot-core/src/server/budget/envelope.ts:57-62`), cờ carryover theo từng danh mục. Học luật từ sửa tay: đổi danh mục ⇒ tạo/sửa luật payee→danh mục (`packages/loot-core/src/server/transactions/transaction-rules.ts:969-1060`) | envelope budget, carryover, payee rule, learn category |
| pckt | `Finance\pckt` | App Flutter ghi chi tiêu từ SMS + email ngân hàng, chạy trên máy (GPL-3, ngân hàng Ấn Độ, KHÔNG có ngân hàng VN, clone 14/11/2026). Đáng lấy nhất: sửa danh mục tay ⇒ khoá dòng `categoryLocked` + học luật merchant, áp lại chỉ cho dòng chưa khoá (`lib/data/db/database.dart:263-279`); chống trùng SMS↔email bằng điểm cộng dồn, mã tham chiếu trùng là quyết định (`lib/ingestion/dedup/dedup_engine.dart`); regex trước, LLM sau (`lib/ingestion/parser/sms_parser.dart`). ⚠️ có gọi mạng: LLM provider, IMAP/Gmail OAuth, tải model | sms, email, expense, dedupe, category lock, flutter, llm |

## Game

| Repo | Path | Dùng làm gì | Keyword |
|---|---|---|---|
| Yu-Gi-Oh-Forbidden-Memories-Recompiled | `Game\Yu-Gi-Oh-Forbidden-Memories-Recompiled` | Game PS1 Yu-Gi-Oh! Forbidden Memories giải mã ngược (tay + AI, khớp từng byte bản gốc) rồi port native PC (C, Windows/Linux). Phần port **MIT**, game thuộc Konami, không kèm dữ liệu đĩa. Đáng đọc nhất là `notes/`: quy trình matching decompilation với agent (`decompilation-workflow.md`: giới hạn bộ nhớ, đọc đoạn hẹp, không chạy agent nền), cho agent điều khiển game từ Python + biến bug thành replay (`agent-control.md`), bản đồ symbol (`semantic-symbol-map.csv`); mod framework + FM Editor ở `tools/pc/fm_editor/`. Tham khảo cho CT109 `rea-lab`. Clone 65 MB (24/11/2026), chưa build | decompilation, reverse engineering, ps1, recompile, port, agent test, replay, mod, c |

## Repo tắt trong repos.txt (bỏ `#` nếu cần rồi chạy clone.ps1/clone.sh)

(Hiện không có — toàn bộ repo trong manifest đã bật)

## Ghi chú kỹ thuật

- **openai-cookbook**: upstream có thư mục tên chứa dấu cách cuối (`extracted_invoice_json `) — Windows không checkout được. Đã fix local bằng sparse-checkout loại `examples/data/hotel_invoices/` + `core.protectNTFS=false` (chỉ riêng repo này). Máy mới clone bị lỗi tương tự thì làm lại 2 bước đó rồi `git reset --hard HEAD`.
- **pandas-ta-classic**: thay cho `twopirllc/pandas-ta` gốc (đã bị gỡ khỏi GitHub, tác giả chuyển bản trả phí).
