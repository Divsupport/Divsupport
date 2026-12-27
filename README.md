# Divine Oguamanam

Freelance AI/LLM engineer and product marketing manager. I build AI applications and agents.

Computer Science graduate with an MSc in Marketing Analytics and Data Intelligence.

## Featured projects

### AuthHound
Checks a medical prior authorization request against a policy and shows the proof for every answer.

**[Try it live](https://authhound.syskko.com)** · **[Code](https://github.com/Divsupport/authhound)**

Before some scans, a clinic must show the insurer that the patient meets its rules. AuthHound reads
the case notes, quotes the sentence that supports each rule and lists what is missing. The AI only
finds the evidence. Python code confirms each quote, counts the days and sends unclear answers to a person.

- **99.3% right on 300 checks** with synthetic patients, compared with 62.3% for a keyword search
- 90% right on 100 tricky checks written to break it, with 1 dangerous mistake
- Eight languages, a demo workspace without an account, data export and account deletion
- Python, Starlette, PostgreSQL job queue, Pydantic, Stripe in test mode, Docker, GitHub Actions
- Gemma 4 through OpenRouter online, Ollama for local development

Portfolio project with made-up patients only. Not for medical use.

### LumiLearn
An AI study app that turns course documents into quizzes, practice cards and a tutor.

**[Try it live](https://lumilearn.syskko.com)** · **[Code](https://github.com/Divsupport/lumilearn)**

Students upload a course and get quizzes, spaced-repetition cards, and a tutor that answers from
their own documents. The tutor cites the page and the exact sentence it used, and code checks every
citation before it is shown.

- Hybrid retrieval: TF-IDF and multilingual embeddings, combined with reciprocal rank fusion
- A 42-question evaluation set for retrieval and answers
- Stripe subscriptions, email login codes, data export and account deletion
- Python, Starlette, PostgreSQL job queue, Pydantic, Docker, GitHub Actions
- Gemma 4 through OpenRouter online, Ollama for local development

## In progress

### Knowledge graph memory for AI agents
A Python framework that stores what an agent learns as entities and relationships, so the context
survives across sessions. I'm working on ingestion, entity resolution, updates over time, pruning
old memory, and measuring whether graph retrieval improves answers.

Python, Neo4j, NetworkX, LLMs. Repository coming soon.

## Research

**When does generative AI improve organisational knowledge retrieval?**
Design principles for adaptive knowledge management systems.

I want to know when generative AI helps an organisation find and reuse what it already knows, and
when it gets in the way. I'm looking at systems that combine retrieval-augmented generation with
time-aware knowledge-graph memory, to keep knowledge accurate as it changes and make answers easier
to trust. The method is Design Science Research.

## Data projects

- [AdventureWorks data pipeline](https://github.com/Divsupport/AdventureWorks-Data-Engineering-Pipeline-Project): an Azure pipeline with Data Factory, Databricks, Synapse and Power BI.
- RemoteOK job scraper: a Python pipeline that collects, cleans and structures remote tech job listings.
- Telecom churn analysis: SQL Server analysis and Power BI dashboards on customer churn.
- Call center operations dashboard: a Power BI dashboard for call volumes and staff performance.

## Tools

| Area | Tools |
|---|---|
| AI | OpenAI-compatible LLM APIs, OpenRouter, Ollama, RAG, embeddings, evaluation |
| Backend | Python, Starlette, Pydantic, PostgreSQL, Stripe API |
| Data | SQL, SQL Server, Power BI, Neo4j |
| Running it | Docker, Linux, Caddy, Git, GitHub Actions |

## Education

- MSc Marketing Analytics and Data Intelligence, Paris School of Business, France
- BSc Computer Science, Tansian University, Nigeria

## Contact

- Email: justdatawurld@gmail.com
- LinkedIn: [divine-oguamanam](https://linkedin.com/in/divine-oguamanam-a21765337)
- X: [@syskko](https://twitter.com/syskko)
