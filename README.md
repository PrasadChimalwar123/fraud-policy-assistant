# fraud-policy-assistant
RAG assistant that answers fraud-investigator questions from public guidance (FinCEN, CFPB), with citations and evals.

# Fraud Policy & Case Assistant

A retrieval-augmented generation (RAG) assistant that answers fraud-investigator
questions using public guidance (FinCEN advisories, CFPB materials, Reg E),
and cites the exact source passage for every answer.

> 🚧 **Status:** in progress (target: January 2027)

## Why
Fraud investigators spend time searching long regulatory and advisory documents.
This project tests whether a RAG system can answer those questions accurately,
with citations, and measures how accurate it actually is.

## Planned architecture
1. **Ingest:** collect public documents, split them into sections
2. **Embed & store:** vector embeddings in Chroma
3. **Retrieve:** find the most relevant sections for a question
4. **Answer:** Claude writes an answer citing the sections it used
5. **Evaluate:** 30+ questions with known answers; measure retrieval hit rate and answer accuracy

## Results
*Coming soon:* evaluation results will be published here.

## Tech
Python · Claude API · Chroma · Streamlit

## Data
Only public documents are used. No proprietary or employer data.
