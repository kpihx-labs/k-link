# k-link Insights

Purpose: autonomous runtime memory for this skill domain to avoid repeated mistakes, repeated dead-end searches, and repeated ineffective action patterns.

## Governance

- Read this file before non-trivial work in this skill domain.
- Update this file at the end of the task whenever a durable insight is learned.
- Keep entries concise, actionable, and focused on anti-repeat value.
- Reorganize, merge, or prune stale entries autonomously to keep signal high.

## Insights

- Initial baseline created automatically from insights governance standard.

### URL card vs image post — mutually exclusive (2026-09-07)

`post-create-full` has 3 modes, never mix:
1. **URL card only:** `{"text":"...", "url":"https://..."}` → OG preview card, no images. Use for hook posts with link.
2. **Image(s) only:** `{"text":"...", "media":[...]}` → image carousel, no URL card. Use for visual/technical posts.
3. **Text only:** `{"text":"..."}` → pure text, no card, no images. Rare.

Mixing `url` + `media[]` in the same payload → LinkedIn 400 error (`IMAGE` ignores `originalUrl`, `ARTICLE` rejects asset URNs). This is documented in SKILL.md but was hit live.

### 2-post thread pattern (2026-09-07)

Validated pattern for longer content:
- **Post 1:** captivating hook + URL card only (no images). Short, punchy, creates curiosity.
- **Post 2:** technical deep-dive + multi-image carousel + URL in text body. References Post 1.

Benefits: Post 1 drives clicks via OG card, Post 2 drives engagement via images. Both cross-reference each other.

### HITL approval flow (2026-09-07)

`post-create-full` opens browser HITL editor. Payload keys `text`, `url`, `title`, `description`, `media`, `visibility` are all editable inline. `edited` flag in response confirms if KπX touched anything. Always wait for HITL before assuming sent.

### URL card + custom OG metadata pattern (2026-09-08)

Validated for news/article posts: `{"text":"...", "url":"https://...", "title":"...", "description":"..."}` → LinkedIn generates an OG preview card with custom title/description overriding the crawled OG metadata. This is the cleanest pattern for sharing external articles with editorial framing. Post published: `urn:li:share:<redacted>` (Navier-Stokes/OpenAI, PUBLIC, ~1600 chars body + URL card).

### Long-form article post with technical benchmark (2026-10-02)

Validated workflow for thought-leadership / technical benchmark posts:
1. **Style alignment**: Do not use generic social media fluff or emoji overload. KπX posts follow a structured, academic, narrative essay format ("Particular to General", intellectual tension, concrete empirical data, philosophical conclusion on technological sovereignty).
2. **Corpus reference**: Always refer to `assets/posts-corpus.md` for voice, rhythm, and tone consistency before generating any post payload.
3. **Payload asset standard**: Payloads are versioned as `assets/posts/post-[sujet].json`.
4. **Execution**: `node $HOME/<workspace>/Proxies/link-proxy/bin/link-proxy.mjs do post-create-full <payload_file>`.
5. **Published post**: `urn:li:share:<redacted>` (NVIDIA Build / Sovereign AI benchmark, PUBLIC, URL card `https://build.nvidia.com`).

### Sovereign Multimodal Ingestion Post — Video + Spatial PDF (2026-10-04)

Validated workflow for sovereign technical infrastructure articles (Docling / VideoPipeline / Spatial PDF):
1. **Thematic focus & duality**: Highlight the video ingestion challenge first. While parsing PDFs as images is already an expensive token burn, multimodal video ingestion is an order of magnitude worse (massive pixel streams, context saturation, dissociated audio). Contrasting both forms creates immediate technical tension.
2. **Confidentiality / Anonymization mandate**: Never mention real corporate entities (e.g. DxO). Use 100% generic architectural mockups (e.g. `ARCHITECTURE SYSTÈME ET PIPELINES`).
3. **Prose & metric formatting**: Use fluent, continuous narrative sentences rather than disjointed telegraphic lines (`screencast 3min -> 24s`). Keep numbers intuitive and standard (`20 pages`, `53 000 tokens`, `1 h`, `3 min`, `24 s`, `1 Ko`) rather than writing numbers out in letters.
4. **Tool ecosystem coupling**: Connect deep document parsers (Docling) with native apt system utilities (`poppler-utils` via `pdftotext`, `pdfinfo`, `pdffonts`, `pdftoppm`) according to the `k-pdf` decision hierarchy: instantaneous raw extraction (0.1s) vs deep spatial-temporal structure.
5. **Execution**: Payload saved as `assets/posts/post-docling-spatial-document-intelligence.json`. Published via `link-proxy do post-create-full`.
6. **Published post**: `urn:li:share:<redacted>` (Docling Video + PDF intelligence, PUBLIC, URL card `https://github.com/docling-project/docling`, approved via HITL with `edited: true`).

### Agentic Token Optimization Post — TOON & Ingestion Asymmetry (2026-10-05)

Validated workflow for deep agentic data infrastructure articles (TOON / tooned / OpenCode token stack):
1. **Hook & angle**: Lead with the contradiction of modern agentic workflows ("We build agentic workflows on top of JSON. But did you know your AI coding agent is burning a third of its context window on JSON punctuation?").
2. **Core architectural asymmetry**: Highlight that while models must still predict and output standard JSON for schema-validated function calling, input tool outputs and cached context can be transparently encoded in TOON (Token-Oriented Object Notation). Models reason over TOON natively without fine-tuning.
3. **Empirical evidence**: Ground the essay with real benchmarks (uniform table: -49.4% bytes / -37.1% BPE tokens; nested payloads: -48.8% bytes / -20.8% BPE tokens) and local workstation production telemetry (`tooned metrics summary`: 278,293 tokens saved across 1,601 automatic conversions, with 16,118 safe passthroughs).
4. **Harness integration**: Detail the OpenCode user-scope plugin hook (`tool.execute.after` in `tooned.ts`) intercepting tool execution results via `tooned hook run --opencode`, coupled with prompt cache TTL enforcement and compaction ladders.
5. **Execution**: Payload saved as `assets/posts/post-toon-token-oriented-object-notation.json`. Published via `link-proxy do post-create-full`.
6. **Published post**: `urn:li:share:<redacted>` (TOON for Agentic Workflows, PUBLIC, English, URL card `https://github.com/toon-format/toon`, approved via HITL with `edited: true`).



