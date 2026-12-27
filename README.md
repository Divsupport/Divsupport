# Divine Oguamanam

Freelance AI/LLM engineer and product marketing manager, working on LLM applications, retrieval and agent memory.
Computer Science graduate with an MSc in Marketing Analytics and Data Intelligence.

## About

I studied Computer Science and then moved into data: SQL, pipelines, dashboards and analytics.
I now build LLM-powered applications in Python. I'm mostly interested in retrieval, evaluation,
and how AI agents keep and reuse context over long tasks.

My research question is a practical one: when does generative AI actually help an organisation
find and reuse what it already knows, and when does it get in the way?

## Featured project

### LumiLearn
An AI study app, live at [lumilearn.syskko.com](https://lumilearn.syskko.com).

Students upload a course and get quizzes, spaced-repetition practice cards, and a tutor that
answers from their own documents. The tutor cites the page and the exact sentence it used, and
every citation is checked in code before it is shown.

- Python, Starlette, PostgreSQL, background workers with a database job queue
- Hybrid retrieval (TF-IDF and multilingual embeddings, reciprocal rank fusion)
- LLM through OpenRouter, Ollama for local development, structured output with Pydantic
- Stripe subscriptions, email login codes, GDPR data export and account deletion
- Docker on a VPS, GitHub Actions tests, a 42-question evaluation set for retrieval and answers

[Repository](https://github.com/Divsupport/lumilearn)

## Research

**When does generative AI improve organisational knowledge retrieval?**
Design principles for adaptive knowledge management systems.

I'm looking at systems that combine retrieval-augmented generation with time-aware
knowledge-graph memory. The aim is to keep organisational knowledge accurate as it changes,
reduce context loss, and make answers easier to trust. The method is Design Science Research.

Topics: RAG, knowledge graphs, agent memory, knowledge management, information systems.

## In progress

### Knowledge graph memory for AI agents
A Python framework that stores what an agent learns as entities and relationships, so the
context survives across sessions. Current work covers ingestion, entity resolution, updates
over time, pruning old memory, and measuring whether graph retrieval improves answers.

Stack: Python, Neo4j, NetworkX, LLMs. Repository coming soon.

## Data projects

- [RemoteOK job scraper](https://github.com/Divsupport/WEBSCRAPING-REMOTEOK.COM-PROJECT): a Python pipeline that collects, cleans and structures remote tech job listings.
- [Telecom churn analysis](https://github.com/Divsupport/Churn-Analysis-Project-Using-SQL-server-Power-BI): SQL Server analysis and Power BI dashboards on customer churn.
- [AdventureWorks data pipeline](https://github.com/Divsupport/AdventureWorks-Data-Engineering-Pipeline-Project): relational data processing and pipeline work on the AdventureWorks dataset.
- [Call center operations dashboard](https://github.com/Divsupport/Project-Title-Call-Center-Operations-Dashboard-Power-BI-Analysis-for-Service-Spot): a Power BI dashboard for call volumes and staff performance.

## Education

- MSc Marketing Analytics and Data Intelligence, Paris School of Business, France
- BSc Computer Science, Tansian University, Nigeria

## Tools

Python, SQL, PostgreSQL, SQL Server, Power BI, Neo4j, Docker, Git, Linux, Stripe API, OpenAI-compatible LLM APIs

## Contact

- Email: justdatawuld@gmail.com
- LinkedIn: [divine-oguamanam](https://linkedin.com/in/divine-oguamanam-a21765337)
- X: [@syskko](https://twitter.com/syskko)
