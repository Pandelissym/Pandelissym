<h2 align="center">Hi, I'm Pandelis 👋</h2>

<p align="center">
  MSc Artificial Intelligence @ UPC Barcelona · Software Engineer @ Dawn Technology (embedded at Pathé)  </br> </br>
  3+ years software engineer <br/>
  BSc Computer Science (cum laude) @ TU Delft </br> </br>
  Building LLM agents, RAG pipelines and reliable backend systems
</p>

<p align="center">
  <a href="https://linkedin.com/in/psymeonidis"><img src="https://img.shields.io/badge/LinkedIn-psymeonidis-0A66C2?style=flat-square" alt="LinkedIn"/></a>
  <a href="mailto:pandelissym@outlook.com"><img src="https://img.shields.io/badge/Email-pandelissym%40outlook.com-0078D4?style=flat-square" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Based_in-Rotterdam-C60B1E?style=flat-square" alt="Rotterdam"/>
</p>

---

```python
pandelis = {
    "studying":  "MSc Artificial Intelligence @ UPC Barcelona",
    "working":   "Backend Cloud Engineer @ Dawn Technology (Pathe VOD platform)",
    "building":  [
        "patchwork: an LLM agent that fixes real GitHub issues, or knows when to escalate",
        "load-balancing: an HTTP load balancer from scratch on node:http",
    ],
    "into":      ["LLM agents", "RAG", "LLM evals", "Software Engineering", "Distributed Systems", "Cloud"],
    "speaks":    ["Greek", "English", "Dutch"],
}
```

## 🚀 Featured projects

| | Project | What it is |
|---|---|---|
| 🛠️ | [**patchwork**](https://github.com/Pandelissym/patchwork)<br/><sub>open source · paid evals not run yet</sub> | An agent that tries to fix real bugs in Python repos, or escalates with a summary of what it tried. It comes with a 111-issue benchmark from click, attrs and more-itertools, using the maintainers' fixes as ground truth. The pieces are a no-network Docker sandbox, two agent designs (fixed state machine and free-form loop), budget caps, an experiment runner, a trace viewer and a demo GitHub App. No resolution rates are published yet.<br/><sub>`Python` `LLM agents` `Evals` `Docker` `pydantic` `uv` `GitHub Actions`</sub> |
| ⚖️ | **load-balancing**<br/><sub>in progress</sub> | An HTTP load balancer built from scratch on `node:http`, with no proxy libraries. It has pluggable strategies (round robin, nginx's smooth weighted round robin, least connections, power of two choices), active health probes with rise/fall thresholds and jitter, passive ejection after repeated failures, and schema-validated config. Integration tests run over real sockets, with no mocks.<br/><sub>`TypeScript` `Node.js` `Vitest` `Zod`</sub> |
| 🇳🇱 | [**ExpatRag**](https://github.com/parepic/ExpatRag)<br/><sub>team project</sub> | A RAG assistant that answers questions about Dutch immigration rules with citations back to IND.nl. I set up the codebase and built the ingestion pipeline ([#18](https://github.com/parepic/ExpatRag/pull/18)): sitemap crawling, text extraction, chunking, and OpenAI embeddings stored in pgvector.<br/><sub>`Python` `RAG` `OpenAI embeddings` `pgvector` `Supabase` `FastAPI` `Next.js`</sub> |
| 🗺️ | [**Barcelona POI recommender simulation**](https://github.com/Pandelissym/recommender-system-evaluator) | An agent-based simulation of 3,000 tourists that compares popularity, interest-based and sustainability-aware recommenders on accuracy *and* overcrowding. The sustainability-aware recommender cut overcrowding events from 99 to 11 compared with the interest-based one.<br/><sub>`Python` `Mesa` `NumPy` `Flask` `React` `Leaflet`</sub> |
| 📦 | [**mini-pnpm**](https://github.com/Pandelissym/mini-pnpm) | pnpm rebuilt from scratch: a content-addressable global store, a hard-linked virtual store, incremental lockfile resolution that only touches the changed subgraph, and tarball integrity verification.<br/><sub>`TypeScript` `Node.js` `npm registry API`</sub> |

## 🤝 Open source & team work

- **[KREAd](https://github.com/Kryha/KREAd)**: composable-NFT dApp live on Agoric mainnet. Wrote most of the smart-contract integration and upgrade test suite ([#83](https://github.com/Kryha/KREAd/pull/83)) and fixed a concurrency race in on-chain character minting.
- **[pebbles](https://github.com/blockchain-boulders/pebbles)**: private on-chain voting on Aztec. 🏆 Won 2 prizes at ETHLondon 2023.

## 💼 Experience

- **Dawn Technology → Pathe** <sub>(2024 – now)</sub>: backend cloud engineer on a large Dutch video-on-demand platform: serverless AWS (Lambda, Step Functions, DynamoDB, CDK), event pipelines and CI/CD.
- **Kryha** <sub>(2022 – 2024)</sub>: Node.js microservices, Kafka, Auth0 and smart contracts for blockchain products.
- **Parkeagle** <sub>(2020 – 2021)</sub>: video-based vehicle detection and tracking in Python.

## 🧰 Toolbox

**AI / ML**<br/>
![LLM agents](https://img.shields.io/badge/LLM_agents-6E40C9?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-6E40C9?style=flat-square)
![LLM evals](https://img.shields.io/badge/LLM_evals-6E40C9?style=flat-square)
![Prompt optimization](https://img.shields.io/badge/Prompt_optimization-6E40C9?style=flat-square)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

**Backend**<br/>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![OpenSearch / Elasticsearch](https://img.shields.io/badge/OpenSearch_%2F_Elasticsearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![Headless CMS](https://img.shields.io/badge/Headless_CMS-4F46E5?style=flat-square)

**Cloud & DevOps**<br/>
![AWS](https://img.shields.io/badge/AWS-Lambda_·_Step_Functions_·_DynamoDB_·_CDK-FF9900?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
