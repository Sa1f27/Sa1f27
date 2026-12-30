<img src="https://huzaifah-dev.vercel.app/github-banner.png?v=3" alt="Huzaifah, AI engineer. AI agents, voice agents and backend systems." width="100%" />

I build AI agents, LLM systems and the backends that run them in production. My specialty is [voice agents](https://live-agent-xi.vercel.app), AI that holds real phone conversations at scale. Based in Hyderabad, India, working remotely.

You can find more on my [portfolio](https://huzaifah-dev.vercel.app), [LinkedIn](https://www.linkedin.com/in/huzaifah27) and [Medium](https://medium.com/@huzaif027), or reach me by [email](mailto:huzaif027@gmail.com).

<br />

<img src="https://huzaifah-dev.vercel.app/github-capabilities.png?v=3" alt="AI agents: LLM agents that use tools and act on real systems, with tool calling, MCP, multi-agent workflows, and RAG measured against a benchmark. Voice agents, my specialty: agents that hold phone and web conversations, with telephony, turn-taking, interruptions, and telling a person from a voicemail. Backend systems: backends and agent fleets that scale with load, with async APIs, autoscaling on custom metrics, CI/CD and monitoring on AWS." width="100%" />

## Experience

### AI Voice Agent Developer, Crypto Association Georgia
Remote, Jan 2026 to now

Built the voice agents and backend for [Callixo](https://www.callixo.ai), the company's outbound AI calling platform: 50,000+ leads dialed a day, 100+ concurrent live calls, sub-second turns.

- Designed it provider-agnostic: one CRM, several voice engines. Built and ran it on LiveKit, Retell AI, FreeSWITCH with a custom PJSIP media bot, and SignalWire, then kept what worked best.
- Built the scaling: an EC2 Auto Scaling Group that grows and shrinks the agent fleet on a custom load metric, a warm pool for fast scale-out, and a drain hook so scaling down never drops a live call.
- Machine detection for voicemail, IVRs and call screeners that runs alongside the call and leans toward keeping real people on the line.
- FastAPI and PostgreSQL backend and Next.js dashboards, shipped with Docker and GitHub Actions to AWS and monitored with Prometheus and Grafana.

### AI Developer Intern, Lanciere Technologies
Hyderabad, Feb to Aug 2025

- Took an AI interview platform to voice-to-voice interviews on OpenAI, Llama and Whisper, cutting hiring cycles by 30%.
- Cheat detection with YOLOv11, OpenCV and voice analytics inside the live interview pipeline.
- Agentic interviewer on LangGraph and CrewAI with persistent memory across a full interview.
- Cut live interview latency with batching and caching, serving 100+ assessments a day on AWS.

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.callixo.ai"><img src="https://huzaifah-dev.vercel.app/projects/callixo-landing.webp" alt="Callixo screenshot" width="100%" /></a>
      <h3><a href="https://www.callixo.ai">Callixo</a></h3>
      Production voice agents and backend I built at Crypto Association Georgia for its AI calling platform: LiveKit and FreeSWITCH agents, answering machine detection and autoscaling on AWS. 100+ concurrent calls with sub-second turns. The codebase is private.
      <br /><br />
      <code>LiveKit</code> <code>Retell AI</code> <code>FreeSWITCH</code> <code>FastAPI</code> <code>AWS</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sa1f27/MindCanvas"><img src="https://huzaifah-dev.vercel.app/projects/mindcanvas-map.webp?v=4" alt="MindCanvas: a 3D knowledge map of pages in glowing clusters" width="100%" /></a>
      <h3><a href="https://github.com/Sa1f27/MindCanvas">MindCanvas</a></h3>
      RAG over the pages you read: each page is embedded, clustered and linked into a 3D knowledge graph, and every answer cites its source pages. Published as a <a href="https://ijesr.org/index.php/ijesr/article/view/1635">first-author paper</a>.
      <br /><br />
      <code>FastAPI</code> <code>pgvector</code> <code>RAG</code> <code>TypeScript</code> <code>three.js</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Sa1f27/Live-Agent"><img src="https://huzaifah-dev.vercel.app/projects/live-agent-call.webp?v=4" alt="Live Agent during a call: the voice drawn live, the words and the time of the last reply" width="100%" /></a>
      <h3><a href="https://github.com/Sa1f27/Live-Agent">Live Agent</a></h3>
      An open-source voice agent for the browser over WebRTC and the phone over SIP. You write the prompt and try it without a key, or bring your own LLM key and phone line. It tells a person from a voicemail and times every reply. <a href="https://live-agent-xi.vercel.app">Open the site</a>, or <a href="https://huzaifah-dev.vercel.app/voice">talk to the one that answers as me</a>.
      <br /><br />
      <code>LiveKit Agents</code> <code>WebRTC</code> <code>SIP</code> <code>Gemini Live</code> <code>FastAPI</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sa1f27/predictive-maintenance-mlops"><img src="https://huzaifah-dev.vercel.app/projects/predmaint-models.webp" alt="Predictive Maintenance: the champion and challenger models, the promotion gate and drift monitoring" width="100%" /></a>
      <h3><a href="https://github.com/Sa1f27/predictive-maintenance-mlops">Predictive Maintenance</a></h3>
      End-to-end MLOps on real fleet sensor data: survival models predict component failure, with an MLflow registry, a gated champion and challenger, drift-triggered retraining and Dagster pipelines. Cuts maintenance cost 26% on held-out data.
      <br /><br />
      <code>LightGBM</code> <code>Survival analysis</code> <code>MLflow</code> <code>Dagster</code> <code>FastAPI</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Sa1f27/HireSense-Final"><img src="https://huzaifah-dev.vercel.app/projects/hiresense.jpg" alt="HireSense screenshot" width="100%" /></a>
      <h3><a href="https://github.com/Sa1f27/HireSense-Final">HireSense</a></h3>
      AI voice agents that interview candidates and call their references, with LLM scoring of the transcripts and cross-checks of CV, LinkedIn and GitHub.
      <br /><br />
      <code>Next.js</code> <code>Supabase</code> <code>Whisper</code> <code>ElevenLabs</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sa1f27/GraphRAG"><img src="https://huzaifah-dev.vercel.app/projects/graph-rag-landing.webp" alt="Graph RAG: a question, the medical concepts found in it, the articles indexed with them and the cited verdict" width="100%" /></a>
      <h3><a href="https://github.com/Sa1f27/GraphRAG">Graph RAG</a></h3>
      A RAG system measured on 500 expert-answered questions: hybrid search, a medical knowledge graph and a reranker over 62,000 PubMed abstracts. Finds the right source for 81% of plain-language questions, against 45% for keyword search, and cites every sentence.
      <br /><br />
      <code>pgvector</code> <code>MedCPT</code> <code>Knowledge graph</code> <code>FastAPI</code> <code>MCP</code> <code>React</code>
    </td>
  </tr>
</table>

More in the [full project list](https://huzaifah-dev.vercel.app/projects), and the voice work in depth on [voice agents](https://huzaifah-dev.vercel.app/voice).

## Stack

| | |
| --- | --- |
| **AI** | LLMs, AI agents, tool calling, MCP, RAG, LangGraph, LangChain, CrewAI, Qdrant, Transformers, OpenCV |
| **Voice** | LiveKit, Retell AI, SIP/RTP, FreeSWITCH, PJSIP, SignalWire, Twilio, STT/TTS, speech-to-speech models |
| **Backend** | Python, asyncio, FastAPI, PostgreSQL, Redis, WebSockets, REST |
| **Infra** | AWS (EC2, RDS, S3, Auto Scaling), Docker, Nginx, GitHub Actions, Prometheus, Grafana |
| **Frontend** | TypeScript, React, Next.js, Tailwind |

## Highlights

- **First-author paper:** *An AI system for transforming scattered web data into an interactive, queryable knowledge graph*, International Journal of Engineering & Science Research, 2026.
- **Hackathons:** seven, including the OpenAI Buildathon and Google's Agentic AI Hackathon, with two podium finishes.
- **Practice:** 291 LeetCode problems solved and six technical articles on [Medium](https://medium.com/@huzaif027).
- **Education:** B.E. Computer Science (AI & ML), First Division with Distinction, CGPA 8.48.

<br />

The fastest way to reach me is [email](mailto:huzaif027@gmail.com). I reply within a day.
