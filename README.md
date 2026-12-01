# Ceylon2US 🇱🇰➡️🇺🇸

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval--Augmented%20Generation-8B5CF6)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-FF6B6B)
![Groq](https://img.shields.io/badge/Groq-LLM%20API-F55036)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**An AI-powered search assistant that answers questions about relocating from Sri Lanka to the United States, using official US government sources only, with citations.**

Built to make official relocation information easier to find and trust: instead of guessing, it answers only from real government documents and shows exactly where every answer came from.

![Ceylon2US demo](screenshots/demo.png)

---

## ✨ Features

- 💬 **Chat interface** built with Streamlit
- 📚 **Grounded answers** from official sources only (USCIS, SSA, U.S. Department of State)
- 🔖 **Citations on every answer**, with page numbers and "last checked" dates
- 🛡️ **Confidence threshold:** says *"I don't know"* instead of guessing when no relevant source is found
- 🕷️ **Web scraper + PDF loader** to build the knowledge base

---

## 🧠 How It Works (RAG Pipeline)

```mermaid
flowchart LR
    A[📄 Official PDFs<br/>& web pages] --> B[✂️ Chunk<br/>200 words, 40 overlap]
    B --> C[🔢 Embed<br/>all-MiniLM-L6-v2]
    C --> D[(🗄️ ChromaDB)]
    Q[❓ User question] --> E[🔢 Embed question]
    E --> F[🔍 Retrieve top 4<br/>cosine similarity]
    D --> F
    F --> G{Similarity<br/>≥ 0.45?}
    G -- Yes --> H[🤖 LLM answers<br/>with citations]
    G -- No --> I[🙅 'I don't know']
```

1. **Ingest:** official PDFs and web pages are split into 200-word chunks with a 40-word overlap, so no answer gets cut in half at a boundary
2. **Embed:** each chunk becomes a 384-dimension vector using `all-MiniLM-L6-v2`
3. **Store:** vectors and metadata (source, page, date checked) are saved in ChromaDB
4. **Retrieve:** the user's question is embedded and the **top 4** most similar chunks are found using cosine similarity
5. **Filter:** chunks below a **0.45** similarity threshold are dropped
6. **Generate:** an LLM (`gpt-oss-120b` via Groq) answers using *only* those chunks, citing each source

---

## 🛠️ Tech Stack

Python · sentence-transformers · ChromaDB · Groq API · Streamlit · BeautifulSoup · pypdf · python-dotenv

---

## 🚀 Run It Locally

**1. Clone the repo and create a virtual environment**

```bash
git clone https://github.com/rishikaevenjalin-bit/ceylon2us.git
cd ceylon2us
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

**2. Add your API key**

Get a free key at [console.groq.com](https://console.groq.com/) and create a `.env` file in the project root:

```
GROQ_API_KEY=your_key_here
```

**3. Build the search index and start the app**

```bash
python src/build_index.py
streamlit run src/app.py
```

---

## 📁 Project Structure

```
ceylon2us/
├── data/                 # Official source documents
├── screenshots/          # Demo images
├── src/
│   ├── scrape.py         # Downloads official web pages
│   ├── ingest.py         # Loads and chunks documents
│   ├── build_index.py    # Creates embeddings and stores them in ChromaDB
│   ├── search.py         # Test retrieval from the command line
│   ├── answer.py         # RAG pipeline: retrieve, filter, generate
│   ├── app.py            # Streamlit chat interface
│   └── config.py         # Shared settings (model, top-k, threshold)
├── requirements.txt
└── README.md
```

---

## 🐛 Lessons Learned

- **Silent data bugs are real.** I found and fixed 5 of them (a 404 page saved as a source, image-only PDFs with no extractable text, and duplicate files) by adding a per-source validation summary to the ingest step.
- **Government sites often block scrapers** (HTTP 403), so the pipeline also supports manually saved PDFs and text files.
- **Similarity scores reveal coverage gaps.** Consistently low scores on a topic mean the knowledge base is missing it, which tells me what to add next.
- **"I don't know" is a feature.** For legal and visa topics, a refusal is safer than a confident wrong answer.

---

## 🗺️ Roadmap

- [x] **v1:** Visa & documents RAG chatbot
- [ ] **v2:** Degree equivalency check
- [ ] **v3:** Live job finder (Adzuna and USAJOBS APIs)
- [ ] **v4:** Skill gap analysis + free certification suggestions
- [ ] **v5:** Who to contact (local offices, embassy, community groups)
- [ ] **v6:** Deploy online

---

## ⚠️ Disclaimer

For general guidance only. Always verify visa and legal information on official government websites.

---

## 👩‍💻 Author

**Rishika Evenjalin Silva**, final-year BSc (Hons) Data Science, London Metropolitan University

🌐 [Portfolio](https://rishikasilva.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/rishika-evenjalin-silva-9352ab320/) · 💻 [GitHub](https://github.com/rishikaevenjalin-bit)

## 📄 License

MIT
