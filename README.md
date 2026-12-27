# SAP Document Assistant

A small web app that answers questions about SAP documents. It finds the notes closest in meaning to the question, and can use Azure OpenAI to write the answer.

The repository includes 5 short sample notes on SAP topics such as pricing, posting and order processing. It is a demo and does not connect to a live SAP system.

## How it works

1. The notes in `data/sap_documents.csv` are turned into embeddings with `all-MiniLM-L6-v2`.
2. FAISS finds the 3 notes closest to the question.
3. If Azure OpenAI is set up, it writes an answer from those notes. If not, the app returns the notes themselves.

A request can also ask for one of three simple rule-based actions: `summarize`, `extract_financial_lines` or `run_report_simulation`.

## Built with

Python, Flask, FAISS, sentence-transformers and Azure OpenAI (optional)

## Run it

```bash
git clone https://github.com/Krishnakr21/SAP-AI-RAG-Assistant.git
cd SAP-AI-RAG-Assistant/SAP_RAG_Assistant
pip install -r requirements.txt
python app.py
```

Then open http://localhost:5001. The first start downloads the embedding model.

To use Azure OpenAI, create a `.env` file in `SAP_RAG_Assistant`:

```
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_KEY=
AZURE_OPENAI_DEPLOYMENT=
```

## API

`POST /ask`

```json
{
  "question": "What does FI posting need?",
  "agent_action": "summarize"
}
```

`agent_action` is optional.
