<div align="center">
  <h1>Riyashika Nedunchezhian</h1>
  <p><strong>B.E. Computer Science Undergraduate · Founding Engineer · Open-Science AI Researcher</strong></p>
  <p>Designing auditable, evaluation-first AI systems — from bias-aware LLM-as-a-Judge harnesses and cost-aware LangGraph routing to multi-tenant, append-only backend architectures.</p>

  <table>
    <tr>
      <td align="center">
        <a href="mailto:riyashikanedunchezhian@gmail.com">
          <img src="https://img.shields.io/badge/Email-riyashikanedunchezhian%40gmail.com-18181B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
        </a>
      </td>
      <td align="center">
        <a href="https://linkedin.com/in/riyashika-nedunchezhian-a17227390">
          <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
        </a>
      </td>
      <td align="center">
        <a href="https://x.com/Riyashika_N">
          <img src="https://img.shields.io/badge/X-%40Riyashika__N-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" />
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/riyashikanedunchezhian-lgtm?tab=repositories">
          <img src="https://img.shields.io/badge/GitHub-Repositories-24292F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repositories" />
        </a>
      </td>
    </tr>
  </table>
</div>

<br />

## Snapshot

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Founding Engineer</strong><br />
      <a href="https://www.obliq.in">OBLIQ.in</a> · <em>Sep 2026 – Present</em><br />
      Owning backend architecture, multi-tenant data isolation, RBAC, and append-only audit trails for CA-firm compliance workflows.
    </td>
    <td width="50%" valign="top">
      <strong>Open-Science Researcher</strong><br />
      Cohere Labs Open Science Community · NASA OSDR<br />
      Investigating LLM evaluation reliability, jury aggregation, position bias, and reproducible data-analysis workflows.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Core Focus</strong><br />
      LLM-as-a-Judge · Agentic Workflows · Evaluation Harnesses<br />
      Building systems that show their reasoning, verify their tool calls, and keep inference costs bounded.
    </td>
    <td width="50%" valign="top">
      <strong>Education &amp; Location</strong><br />
      B.E. Computer Science &amp; Engineering (2025 – 2029)<br />
      Coimbatore Institute of Technology · Tamil Nadu, India
    </td>
  </tr>
</table>

<br />

## Experience & Research

- **Founding Engineer — [OBLIQ.in](https://www.obliq.in)** *(Sep 2026 – Present)*
  - One of the earliest engineers on the founding team; independently built the working backend prototype that earned the role.
  - Designed and implemented an audit workflow platform (**FastAPI, SQLite**) featuring **multi-tenant data isolation**, an **append-only audit trail**, and **role-based access control (RBAC)** end-to-end.
  - Responsible for backend architecture, permission boundaries, and security design for CA-firm audit operations.

- **Community Researcher — Cohere Labs Open Science Community** *(Oct 2026 – Present)*
  - Conducting community-driven research on **LLM evaluation methodology**: multi-judge jury aggregation, order-swap position-bias detection, rubric design, and agentic systems.
  - Aligned with the ML Agents, NLP, and ML Understanding tracks across Cohere's global open-science network.

- **Analysis Working Group Member — NASA OSDR** *(Oct 2026 – Present)*
  - Collaborating with scientists and engineers globally inside NASA's Open Science Data Repository Analysis Working Group on open data analysis and reproducible research pipelines.

- **Bachelor of Engineering (B.E.), Computer Science & Engineering — Coimbatore Institute of Technology** *(2025 – 2029, Expected)*
  - Active in **FOSS CIT** (Technical Team), competitive programming, and systems/AI engineering projects.

<br />

## Engineering Principles

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>1. Measure before trusting</strong><br />
      Never treat a single LLM-as-a-Judge call as ground truth. Require written justifications, aggregate across juries, and quantify disagreement and position bias.
    </td>
    <td width="33%" valign="top">
      <strong>2. Constrain before deploying</strong><br />
      Agentic loops need explicit state, typed routing, sandboxed tool boundaries, and graceful fallbacks — not blind autonomy.
    </td>
    <td width="33%" valign="top">
      <strong>3. Make outputs reproducible</strong><br />
      From SHA-256 input hashing on ML forecasts to append-only audit trails and JSON decision logs, every output should be traceable back to its inputs.
    </td>
  </tr>
</table>

<br />

## Featured Engineering Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/riyashikanedunchezhian-lgtm/llm-evaluation-harness">LLM Evaluation Harness</a></h3>
      <p>Bias-aware LLM-as-a-Judge framework built to test how reliably automated evaluators score model outputs across 4 task categories (factual QA, summarization, code generation, reasoning).</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Claude_%26_GPT_APIs-18181B?style=flat-square" alt="Claude and GPT APIs" />
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
        <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
      </p>
      <details>
        <summary><strong>Architecture &amp; key results</strong></summary>
        <ul>
          <li>5-dimension scoring rubric (correctness, relevance, conciseness, clarity, safety) with <strong>mandatory justification text</strong>, not bare scores.</li>
          <li>3-judge jury aggregation with standard-deviation consensus flagging to surface low-agreement evaluations instead of averaging them away.</li>
          <li>Order-swap evaluation protocol to detect and quantify judge position bias.</li>
          <li>Parallelized via <code>ThreadPoolExecutor</code> (<strong>~3× lower latency</strong>) with per-run token and cost accounting in a Streamlit dashboard.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/riyashikanedunchezhian-lgtm/multi-agent-research-assistant">Multi-Agent Research Assistant</a></h3>
      <p>Multi-node agentic workflow combining ChromaDB RAG, tool-calling, confidence-scored routing, and cost-aware model selection with explicit state tracing.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph" />
        <img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=flat-square" alt="ChromaDB" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      </p>
      <details>
        <summary><strong>Architecture &amp; key results</strong></summary>
        <ul>
          <li>Explicit graph: <code>router → retrieval → tool-calling → synthesis</code> with conditional branching and safe fallback to retrieval.</li>
          <li>Hybrid knowledge layer combining ChromaDB (<code>sentence-transformers</code> embeddings) with calculator, search, code execution, and date tools.</li>
          <li>Cost-aware routing (lighter models for routing, stronger models for synthesis) cutting routing cost <strong>23–48% per query</strong>.</li>
          <li>Graceful degradation on tool failures with full typed LangGraph reasoning-trace observability.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/riyashikanedunchezhian-lgtm/agentic-debugger">Agentic Debugger</a></h3>
      <p>Autonomous coding agent that inspects repositories, diagnoses failures from <code>pytest</code> runs, proposes patches, and verifies fixes inside a sandboxed tool loop.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Tool--Use_Agent-18181B?style=flat-square" alt="Tool-Use Agent" />
        <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
      </p>
      <details>
        <summary><strong>Architecture &amp; key results</strong></summary>
        <ul>
          <li>Controlled 5-tool execution loop (<code>list_files</code>, <code>read_file</code>, <code>write_file</code>, <code>run_tests</code>, <code>finish</code>).</li>
          <li>Sandboxed guardrails blocking path traversal and test-file tampering.</li>
          <li>Emits structured, step-by-step <strong>JSON decision traces</strong> for every action, patch, and verification pass.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/riyashikanedunchezhian-lgtm/traceable-sales-forecasting">Traceable Sales Forecasting</a></h3>
      <p>Deterministic, hash-verified forecasting API trained on the Rossmann Store Sales dataset (1M+ rows, 1,115 stores) with per-run explainability.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Prophet-4267B2?style=flat-square" alt="Prophet" />
        <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
      </p>
      <details>
        <summary><strong>Architecture &amp; key results</strong></summary>
        <ul>
          <li>Reduced MAE by <strong>54%</strong> against a moving-average baseline (<strong>1552 → 707</strong>; 10.8% vs. 24.4% MAPE).</li>
          <li>Added <strong>SHA-256 input hashing</strong> so identical inputs deterministically map to identical forecasts.</li>
          <li>Includes a per-run <code>/explain</code> endpoint surfacing parameters, provenance, and forecast breakdowns.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/riyashikanedunchezhian-lgtm/web-hook-notification-hub">Webhook Notification Hub</a></h3>
      <p>Production-style, containerized webhook ingestion and async delivery service built for zero-trust verification and fault-tolerant retries.</p>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
        <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      </p>
      <details>
        <summary><strong>Architecture &amp; key results</strong></summary>
        <ul>
          <li>GitHub webhook signature verification via <strong>HMAC-SHA256</strong> with constant-time comparison.</li>
          <li>Decoupled Redis + Celery worker queue with delivery-ID + Redis TTL idempotency.</li>
          <li>Sliding-window rate limiter, exponential-backoff retries, and a live event monitoring dashboard.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>Live Web Apps, Tools &amp; Mobile</h3>
      <ul>
        <li><strong><a href="https://unlockd-lac.vercel.app">UNLOCKD</a></strong> — Privacy-conscious browser tools, verified open-source alternatives, original games, and a curated student hub with no mandatory signup.</li>
        <li><strong><a href="https://riyashikanedunchezhian-lgtm.github.io/algoatlas">AlgoAtlas</a></strong> — Open-source interactive platform for learning algorithms from first principles with visualizers and multi-language code.</li>
        <li><strong>CP Vault</strong> — Local-first Chrome &amp; Firefox Manifest V3 extension (TypeScript, Vitest, GitHub Actions &amp; Pages release pipeline).</li>
        <li><strong>Mobile (Kotlin):</strong> <a href="https://github.com/riyashikanedunchezhian-lgtm/kinfolk">kinfolk</a> · <a href="https://github.com/riyashikanedunchezhian-lgtm/Study-mate">Study-mate</a></li>
      </ul>
    </td>
  </tr>
</table>

<br />

## Technical Stack

<table>
  <tr>
    <td width="25%"><strong>Languages</strong></td>
    <td width="75%">
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
      <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
      <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
    </td>
  </tr>
  <tr>
    <td><strong>AI / LLM &amp; Eval</strong></td>
    <td>
      <img src="https://img.shields.io/badge/LLM--as--a--Judge-18181B?style=flat-square" alt="LLM-as-a-Judge" />
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph" />
      <img src="https://img.shields.io/badge/RAG_%26_ChromaDB-FF6F00?style=flat-square" alt="RAG and ChromaDB" />
      <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square" alt="Claude API" />
      <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API" />
      <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini" />
      <img src="https://img.shields.io/badge/sentence--transformers-374151?style=flat-square" alt="sentence-transformers" />
    </td>
  </tr>
  <tr>
    <td><strong>Backend &amp; Infra</strong></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
      <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
    </td>
  </tr>
  <tr>
    <td><strong>ML &amp; Data</strong></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
      <img src="https://img.shields.io/badge/Prophet-4267B2?style=flat-square" alt="Prophet" />
      <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
    </td>
  </tr>
  <tr>
    <td><strong>Security &amp; Mobile</strong></td>
    <td>
      <img src="https://img.shields.io/badge/RBAC_%26_Multi--Tenancy-1F2937?style=flat-square" alt="RBAC and Multi-Tenancy" />
      <img src="https://img.shields.io/badge/HMAC--SHA256-334155?style=flat-square" alt="HMAC-SHA256" />
      <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android" />
      <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
      <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
    </td>
  </tr>
</table>

<br />

## Open Source, Communities & Programs

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Open Source &amp; Community</strong><br />
      <ul>
        <li>Technical Team Member — <strong>FOSS CIT</strong></li>
        <li>Member — <strong>FOSSASIA</strong></li>
        <li><strong>Google Product Expert</strong></li>
        <li>Contributor — open-source Python &amp; documentation ecosystems (e.g., <a href="https://github.com/fury-gl/fury/issues/1188">fury-gl/fury</a>)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Research &amp; Developer Programs</strong><br />
      <ul>
        <li>Community Researcher — <strong>Cohere Labs Open Science Community</strong></li>
        <li>Analysis Working Group Member — <strong>NASA OSDR</strong></li>
        <li>Selected Member — <strong>NVIDIA Developer Program</strong></li>
        <li>Selected Member — <strong>AMD Developer Program</strong> &amp; <strong>6G Developer Program</strong></li>
      </ul>
    </td>
  </tr>
</table>

<br />

## GitHub Activity

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github-readme-stats.vercel.app/api?username=riyashikanedunchezhian-lgtm&show_icons=true&hide_border=true&bg_color=0D1117&title_color=E6EDF3&text_color=9CA3AF&icon_color=58A6FF" alt="GitHub Stats" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=riyashikanedunchezhian-lgtm&layout=compact&hide_border=true&bg_color=0D1117&title_color=E6EDF3&text_color=9CA3AF" alt="Top Languages" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://streak-stats.demolab.com/?user=riyashikanedunchezhian-lgtm&hide_border=true&background=0D1117&ring=58A6FF&fire=58A6FF&currStreakLabel=E6EDF3&sideLabels=9CA3AF&dates=9CA3AF" alt="GitHub Streak" width="75%" />
    </td>
  </tr>
</table>

<br />

## Open to Collaborating On

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Engineering &amp; R&amp;D</strong><br />
      Early-stage startup internships (part-time/remote or semester breaks) in LLM evaluation, agentic systems, backend infrastructure, AI security