# Hinglish Text Analyzer & NLP Studio

A comprehensive, production-grade Natural Language Processing (NLP) system designed to analyze **Hindi-English code-mixed (Hinglish) text** written in Roman script (typical of WhatsApp chats, social media posts, reviews, and messaging platforms).

The entire system is **100% database-driven**, powered by a **Supabase PostgreSQL** cloud backend with automatic failover to an HTTPS REST API, in-memory caching for sub-millisecond execution, and zero hardcoded linguistic data in the application code.

---

## Key Features

1. **Tokenization & Language Identification (LID):**
   - Word tokenization with punctuation separation.
   - Word-level classification: Hindi (Romanized), English, and Shared/Unknown.
   - Code-mixing ratio computation (Hindi % vs English %) and category labeling (*Hinglish / Code-Mixed*, *Mostly Hindi*, *Mostly English*).

2. **Rule + Lexicon-Based Part-of-Speech (POS) Tagging:**
   - Universal POS tagger (`NOUN`, `VERB`, `PRON`, `ADJ`, `ADV`, `AUX`, `CONJ`, `ADP`, `INTJ`, `PROPN`).
   - Suffix-based morphological heuristics for unlisted Roman-Hindi verb inflections (`-ega`, `-egi`, `-enge`, `-ta`, `-ti`, `-te`, `-kar`, `-raha`).
   - Backed by an active database lexicon of 320+ POS mappings and a dedicated 125-token POS dataset.

3. **Named Entity Recognition (NER) & Contextual Temporal Disambiguation:**
   - Recognizes entities across `PERSON`, `LOCATION`, `ORGANIZATION`, `FACILITY`, `EVENT`, and `DATE_TIME`.
   - **Context-aware temporal resolution:** Dynamically inspects sentence context and verb tense to determine whether ambiguous temporal indicators like *"kal"* mean **Tomorrow (Future)** or **Yesterday (Past)** (e.g., *"Tejas kal office jayega"* vs *"Tejas kal office gaya tha"*).
   - Backed by an active gazetteer of 168+ entities and a 160-sentence curated NER dataset.

4. **Fine-Grained Sentiment Analysis with Negation Windowing:**
   - Detects **Positive**, **Negative**, or **Neutral** sentiment with normalized polarity scores (-1.0 to +1.0).
   - **3-token backward negation window:** Inverts polarity when negators like *nahi*, *na*, *mat*, or *bina* precede sentiment cues (e.g., *"Khana accha nahi tha"* flips from positive to negative).
   - **Intensifier and diminisher multipliers:** Scales polarity based on adverbs like *bahut*, *bohot*, *ekdum*, *super*, and *thoda*.
   - Supported by 135+ sentiment lexicon entries and a 154-sentence sentiment dataset.

5. **4-Tier Hinglish-to-English Translation Engine:**
   - **Tier 1 (Direct Match, 100% Confidence):** Exact match lookup against 170 curated parallel sentence pairs.
   - **Tier 2 (Idiom Substitution, 90% Confidence):** Multi-word phrase and idiom replacement sorted by phrase length.
   - **Tier 3 (Lexical Dictionary, 80% Confidence):** Bilingual word translation using 184+ database mappings.
   - **Tier 4 (Syntactic Restructuring):** Reorders Hindi SOV (Subject-Object-Verb) patterns into standard English SVO (Subject-Verb-Object) structure with surface capitalization and punctuation polish.

6. **Modern Web Interface:**
   - **Web Studio:** Responsive HTML, CSS, and JavaScript interface featuring interactive entity chips, KPI metric cards, bilingual tokenization breakdown, a **Dataset Explorer**, and a **Dark/Light Mode** theme toggle.

---

## Architecture & Data Flow

```text
User Hinglish Input
   │
   ▼
Flask API / HTML-CSS-JS Web Studio
   │
   ▼
DatabaseCache (In-Memory, populated from Supabase)
   │
   ├─► 1. Regex Tokenizer
   ├─► 2. Language Identification (Hindi / English / Code-Mix %)
   ├─► 3. POS Tagger (Lexicon + Suffix Heuristics)
   ├─► 4. NER Engine (Gazetteer + Contextual Temporal Rules)
   ├─► 5. Sentiment Engine (Keyword Lexicon + 3-Token Negation Window)
   └─► 6. 4-Tier Translation Engine (Direct Match -> Idioms -> Lexicon -> SVO)
   │
   ▼
Consolidated JSON Response / Visual Dashboard
```

> **For complete architecture flowcharts, database-to-cache maps, and LLM diagram prompts, see [WORKFLOW_DIAGRAMS_AND_PROMPTS.md](WORKFLOW_DIAGRAMS_AND_PROMPTS.md).**

---

## Database Architecture (Supabase PostgreSQL)

All datasets, lexicons, gazetteers, rules, and example queries reside in **Supabase PostgreSQL**. The application loads all rules into a high-performance in-memory cache upon startup, with automatic fallback from the PostgreSQL IPv4 pooler (port 5432) to the HTTPS REST API (port 443) if direct SQL is restricted.

### Database Tables (14 Tables, 2,055 Total Records):

| Table Name | Record Count | Description / Role |
| :--- | :--- | :--- |
| `datasets_ner` | 160 records | Annotated Hinglish sentences with token spans and entity summaries |
| `datasets_sentiment` | 154 records | Sentences labeled with polarity scores and cue keywords |
| `datasets_translation` | 170 records | Parallel Hinglish-to-English pairs across tech, college, travel, and daily life |
| `datasets_sample` | 90 records | Diverse code-mixed Hinglish sentences categorized by domain |
| `datasets_pos` | 125 records | Dedicated token-level POS tags and contextual example sentences |
| `nlp_vocabulary` | 372 records | Bilingual Hindi and English vocabulary for Language Identification |
| `nlp_pos_lexicon` | 320 records | Lexicon mapping words to Universal POS tags |
| `nlp_sentiment_lexicon` | 135 records | Sentiment terms with polarity scores (-1.0 to +1.0) and emojis |
| `nlp_sentiment_modifiers` | 34 records | Negators, intensifiers, and diminishers with dynamic weights |
| `nlp_entities_gazetteer` | 168 records | Gazetteers for PERSON, LOCATION, ORGANIZATION, FACILITY, and EVENT |
| `nlp_temporal_indicators` | 81 records | Temporal indicators, past markers, and future markers for context resolution |
| `nlp_phrase_translations` | 55 records | Multi-word colloquial Hinglish idioms mapped to English |
| `nlp_word_translations` | 184 records | Lexical Hindi-to-English word-by-word mappings |
| `nlp_preset_examples` | 7 records | Quick preset examples for demonstration in the UI |

---

## Project Structure

```text
Hinglish_text_analyzer/
├── .env                                # Supabase / PostgreSQL credentials (not committed)
├── run.py                              # Central application launcher (Web Studio, Tests, DB)
├── WORKFLOW_DIAGRAMS_AND_PROMPTS.md    # Complete Mermaid workflow diagrams & LLM prompts
├── requirements.txt                    # Python dependencies (Flask, psycopg2, pandas, requests)
├── README.md                           # Documentation & setup guide
│
├── frontend/                           # Developer Workbench UI (HTML, CSS, JS)
│   ├── index.html                      # Layout with Dark/Light theme switch
│   ├── style.css                       # Carbon-Zinc Dark & Syntactic Slate Light themes
│   └── app.js                          # Dynamic API client (supports Flask & Live Server)
│
├── backend/                            # 100% Database-Powered NLP Architecture
│   ├── __init__.py                     # Package initialization
│   ├── db.py                           # Supabase/PostgreSQL connection manager & cache layer
│   ├── server.py                       # Flask REST API server with CORS support
│   ├── analyzer.py                     # Pipeline orchestrator
│   ├── ner_engine.py                   # Named Entity Recognition engine
│   ├── sentiment_engine.py             # Keyword & rule-based sentiment engine
│   ├── translation_engine.py           # 4-Tier Hinglish-to-English translation engine
│   └── test_analyzer.py                # CLI test suite
│
├── scripts/                            # Database & Dataset Automation Scripts
│   ├── migrate_to_supabase.py          # Creates initial tables & seeds base NLP data
│   ├── generate_expanded_datasets.py   # Generates/expands CSV datasets in data/
│   └── insert_expanded_data.py         # Inserts expanded datasets into DB tables
│
├── Datasets/                           # Full CSV Exports of all 14 Supabase Tables
│   ├── datasets_*_rows.csv             # Exported NER, Sentiment, Translation, Sample, POS tables
│   └── nlp_*_rows.csv                  # Exported Vocabulary, Lexicons, Gazetteers & Rules
│
└── data/                               # Curated Benchmark CSV Datasets
    ├── hinglish_ner_dataset.csv         # 160 annotated NER sentences
    ├── hinglish_sentiment_dataset.csv   # 154 sentiment sentences with keywords
    ├── hinglish_translation_dataset.csv # 170 parallel translation pairs
    ├── sample_hinglish.csv              # 90 diverse sample Hinglish sentences
    └── hinglish_pos_dataset.csv         # 125 token-level POS records
```

---

## Installation & Setup

### Prerequisites
- Python 3.8 or higher installed on your machine.
- Git (optional, for cloning).

### Step 1: Clone or Navigate to the Project Directory
```bash
cd Hinglish_text_analyzer
```

### Step 2: Create and Activate a Virtual Environment

**On Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

*(If you encounter an execution policy restriction, run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` and re-run the activate command.)*

**On Windows (Command Prompt `cmd.exe`):**
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**On macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Required Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure `.env` & Database (Supabase or Local PostgreSQL)

> **Important Note:** This codebase is built specifically around **Supabase PostgreSQL integration** ([`backend/db.py`](backend/db.py)), with zero linguistic data hardcoded in Python. To run your own instance of this project, either:
> 1. **Create a new Supabase project** (recommended) and import/seed the 14 tables using the CSV files in the **`Datasets/`** (or **`data/`**) folder, **or**
> 2. **Create a local PostgreSQL database** with the same 14 tables and populate them using the exact same **`Datasets/`** (or **`data/`**) folder.

Create a `.env` file in the project root directory using the template below:

#### `.env` Example (Supabase Integration)
```env
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_your_publishable_key
SUPABASE_SECRET_KEY=sb_secret_your_secret_key
SUPABASE_JWKS_URL=https://your-project-ref.supabase.co/auth/v1/.well-known/jwks.json

# Supabase IPv4 Session/Transaction Pooler URL (recommended for networks without IPv6)
DATABASE_URL=postgresql://postgres.your-project-ref:your-db-password@aws-0-region.pooler.supabase.com:5432/postgres

# Direct Supabase Connection URL (optional, requires IPv6 support)
DIRECT_URL=postgresql://postgres:your-db-password@db.your-project-ref.supabase.co:5432/postgres
```

#### `.env` Example (Local PostgreSQL Alternative)
If you prefer running PostgreSQL locally instead of Supabase:
```env
DATABASE_URL=postgresql://postgres:your_local_password@localhost:5432/hinglish_nlp
```
*(Note: [`backend/db.py`](backend/db.py) connects with `sslmode="require"` by default for Supabase; if your local PostgreSQL instance does not use SSL, update `sslmode="prefer"` or `sslmode="disable"` in `get_connection()`.)*

#### Preparing & Inserting Datasets from `Datasets/` or `data/`
You can populate your Supabase or local PostgreSQL tables in two ways:
- **Direct CSV Import (`Datasets/`):** Import the 14 `*_rows.csv` files inside [`Datasets/`](Datasets/) directly into your Supabase Table Editor or local PostgreSQL tables.
- **Via Python Scripts (`scripts/` + `data/`):**
  ```bash
  # 1. Create initial tables & seed base records
  python scripts/migrate_to_supabase.py

  # 2. Generate/expand CSV datasets in data/ (if not already present)
  python scripts/generate_expanded_datasets.py

  # 3. Insert expanded records into your PostgreSQL / Supabase tables
  python scripts/insert_expanded_data.py
  ```

---

## How to Run the Project

You can run the application in any of the following modes using `run.py`:

### 1. Modern Web Studio
Starts the Flask server and serves the HTML, CSS, and JavaScript web interface:
```bash
python run.py
```
- Open your browser at **[http://localhost:8000](http://localhost:8000)**.
- *(Optional)* You can also open `frontend/index.html` with VS Code **Live Server** (`:5500`) while `python run.py` is running in the background — cross-origin requests are automatically routed to `http://127.0.0.1:8000`.
- To specify a custom port:
  ```bash
  python run.py 8080
  ```

### 2. Check Database Connectivity & Metrics
Inspect live Supabase connection status and row counts across all 14 tables:
```bash
python run.py --db-status
```

### 3. Run Automated CLI Test Suite
Executes sanity checks across Tokenization, Language ID, POS Tagging, NER, Sentiment, and Translation:
```bash
python run.py --test
```

---

## REST API Endpoints

When running `python run.py`, the backend exposes the following REST API:

| Endpoint | Method | Payload / Parameters | Description |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | None | Serves the Modern Web Studio UI |
| `/api/analyze` | `POST` | `{"text": "Tejas kal Delhi office jayega"}` | Unified NLP analysis (LID, POS, NER, Sentiment, Translation) |
| `/api/ner` | `POST` | `{"text": "Rahul kal Delhi office jayega"}` | Named Entity Recognition only |
| `/api/sentiment` | `POST` | `{"text": "Khana bilkul accha nahi tha"}` | Sentiment analysis with polarity and keywords |
| `/api/translate` | `POST` | `{"text": "Mujhe kal college jaana hai bro"}` | Hinglish-to-English translation |
| `/api/datasets` | `GET` | `?name=ner` \| `sentiment` \| `translation` \| `sample` \| `pos` | Returns full dataset records from Supabase |
| `/api/db/status` | `GET` | None | Live Supabase connection status and table row counts |
| `/api/db/refresh`| `POST`| None | Reloads the in-memory cache directly from Supabase |

---

## Verification & Benchmark Examples

| Feature | Input Sentence | Expected Output Highlights |
| :--- | :--- | :--- |
| **Language ID** | `Mujhe kal college jaana hai bro` | `Hinglish / Code-Mixed` (Hindi: 66.7%, English: 33.3%) |
| **Temporal NER (Future)** | `Tejas kal Delhi office jayega` | `Tejas` (PERSON), `kal` (DATE_TIME - Future/Tomorrow), `Delhi` (LOCATION), `office` (FACILITY) |
| **Temporal NER (Past)** | `Tejas kal Delhi office gaya tha` | `Tejas` (PERSON), `kal` (DATE_TIME - Past/Yesterday), `Delhi` (LOCATION), `office` (FACILITY) |
| **Negated Sentiment** | `Khana bilkul accha nahi tha` | `Negative` (Polarity: -0.75, Negation Inversion triggered by *nahi*) |
| **Intensified Sentiment** | `Tejas ka presentation sach me kamaal aur shandar tha` | `Positive` (Polarity: +1.0, Signals: *kamaal*, *shandar*) |
| **Direct Translation** | `Mujhe kal college jaana hai bro` | *"I have to go to college tomorrow, bro."* (Database Direct Match, 100%) |
| **Composed Translation** | `Tejas kal Delhi office me naya project present karega` | *"Tejas tomorrow delhi office in new project present karega."* (Phrase & Lexical Composition) |

---

## Troubleshooting

- **`Name or service not known` or connection timeout:**
  The database uses Supabase's IPv4 pooler (`aws-0-eu-west-1.pooler.supabase.com`) with automatic fallback to HTTPS REST (`cyzlijjwsjqwruywmtzh.supabase.co:443`). Ensure your device has an active internet connection to contact Supabase.
- **Port 8000 already in use:**
  Run the server on a different port:
  ```bash
  python run.py 8080
  ```
- **Virtual environment package not found:**
  Ensure the virtual environment is activated before running commands (`(venv)` will appear in your prompt). If dependencies are missing, re-run:
  ```bash
  pip install -r requirements.txt
  ```
