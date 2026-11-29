# BanoQabil AI Assistant (Assignment 02)

A Retrieval-Augmented Generation (RAG) prototype that collects public BanoQabil website pages, creates Gemini embeddings, stores vectors in Pinecone, retrieves relevant context, and generates grounded answers. It also includes an AI-assisted hallucination evaluation workflow.

## Project files

- `BanoQabil_RAG.ipynb` — Google Colab notebook containing the end-to-end workflow.
- `BanoQabil_Hallucination_Report.csv` — report template; replace with the CSV generated after running the notebook.
- `BanoQabil_Hallucination_Report.xlsx` — report template; replace with the Excel file generated after running the notebook.
- `requirements.txt` — Python dependencies.

## Technologies

- Python
- Google Gemini API (`gemini-embedding-001` for embeddings; chat model configured in notebook)
- Pinecone vector database
- BeautifulSoup and Requests
- Pandas and OpenPyXL

## Run in Google Colab

1. Upload `BanoQabil_RAG.ipynb` to Google Colab.
2. Run cells from top to bottom.
3. Enter your own Gemini and Pinecone API keys when prompted.
4. Confirm the official website URL and page collection results.
5. Confirm the Pinecone index is created and vectors are upserted.
6. Test the chatbot with questions that are both answerable and not answerable from the indexed content.
7. Review the hallucination evaluations manually.
8. Download the executed notebook and generated CSV/XLSX reports, then replace the templates in this repository.

## Important security notes

- Never commit API keys, passwords, `.env` files, or private credentials.
- Do not paste API keys into notebook source cells.
- Use your own API accounts and observe their usage limits and terms.

## Limitations

- Website scraping is limited to a small number of HTML pages and may miss content loaded dynamically or located in PDFs.
- Website structure, availability, and crawl permissions may change. Verify the official site URL and respect its terms and robots guidance.
- Retrieval quality depends on collected content, chunking, embedding model, and similarity threshold.
- AI-generated answers and AI-assisted hallucination evaluations can be wrong. Manually verify every reported result against source pages.
- The chat model name is configurable. If your Google AI account reports that the configured model is unavailable, use a currently supported model listed for your account and update `GEMINI_CHAT_MODEL` in the notebook.

## Submission checklist

- [ ] Notebook runs successfully from top to bottom.
- [ ] Pinecone index contains the expected vectors.
- [ ] Chatbot answers include relevant source URLs.
- [ ] Hallucination report contains actual run results and has been manually reviewed.
- [ ] No secrets or API keys are committed.
