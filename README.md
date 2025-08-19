# RealEstateIQ – Exploring Dubai’s Real Estate Market with RAG

This project builds an AI-powered real estate analyst for Dubai using **Large Language Models (LLMs)** and **Retrieval-Augmented Generation (RAG)**.  
It allows stakeholders (investors, researchers, residents) to query Dubai property market data in natural language and receive fact-based insights.

---

## 🚀 Project Overview
- **Problem**: Traditional real estate reports lack interactivity and detailed trend analysis.
- **Solution**: Use RAG to combine structured Dubai Land Department (DLD) data with natural language queries.
- **Capabilities**:
  - Query by community, property type, or year range
  - Year-over-year (YoY) trend analysis
  - Avg. price per sqm & transaction volumes
  - Transparent insights grounded in historical data

---

## 📂 Repository Structure
- `data/`
  - `real_estateiq_chunks.csv`: Initial chunked dataset.
  - `final_chunks_realestateiq.csv`: Cleaned and finalized chunk dataset (2015–2025).
- `notebooks/`
  - `EDA2.ipynb`: Exploratory Data Analysis notebook.
- `scripts/`
  - `upload_chunks.py`: Script to upload processed chunks to **Azure Cognitive Search**.
- `docs/`
  - `RealEstateIQ_PresentationFINAL.pdf`: Final project presentation slides.
- `README.md`: Project documentation (this file).

---

## ⚠️ Note on Missing Files
Some files are **not included** in this repository due to:
- **Privacy concerns** (raw datasets may contain sensitive or proprietary information).
- **File size limitations** on GitHub.  

You can still run the project using the provided processed CSVs and scripts. For full datasets, please source directly from the [Dubai Land Department (DLD)](https://dubailand.gov.ae) via DubaiPulse.

---

## ⚙️ Tech Stack
- **Python** (pandas, Azure SDK)
- **Azure Cognitive Search**
- **OpenAI / LLMs** (for natural language responses)
- **RAG pipeline**: CSV → Azure Index → LLM Q&A

---

## ▶️ Usage
1. **Preprocess & Chunk Data**
   - `real_estateiq_chunks.csv` → `final_chunks_realestateiq.csv`
2. **Upload to Azure Search**
   ```bash
   python scripts/upload_chunks.py
