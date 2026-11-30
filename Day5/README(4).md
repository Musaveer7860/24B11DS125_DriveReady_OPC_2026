# 💄 Beauty Parlour AI Assistant: Day 5

Day 5 completes the **single agent**. It now **remembers each customer's chat** (one thread per customer) and **searches the parlour's facts with RAG** (ChromaDB) instead of carrying every fact in the prompt.

**Concepts covered:** three kinds of memory, embeddings, ChromaDB, chunking, RAG as a tool (retrieve → augment → generate), checkpointer with `thread_id`, and testing the full agent.

---

## 📌 What This Project Does

- Gives the agent **four tools**: `get_price`, `is_open`, `log_order` (from Day 4) and the new **`search_parlour_info`**
- Stores the parlour's facts from `business_facts.txt` in a **ChromaDB** collection and searches them **by meaning**
- Adds **memory per customer** using `InMemorySaver` and a `thread_id`, so Anitha and Sravani never see each other's chats
- Answers policy questions **only from retrieved facts**, or says "I'll check with the owner."
- Saves confirmed bookings to the **Google Sheet** (same as Day 4)
- Adds Day 5 questions to `tests.csv` and runs the whole suite with a fresh thread per question

---

## 🛠️ Tech Stack

| Part             | Technology                                   |
|------------------|----------------------------------------------|
| Language         | Python 3                                     |
| Notebook         | Google Colab                                 |
| Framework        | LangChain, LangGraph (`InMemorySaver`)       |
| LLM API          | Groq, model `openai/gpt-oss-20b`             |
| Vector database  | ChromaDB (in-memory, built-in embeddings, no extra API key) |
| Validation       | Pydantic                                     |
| Storage          | Google Sheets via `gspread`                  |

---

## 🚀 Getting Started

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Open `Beauty_Parlour_Day5_Memory_RAG.ipynb` in **Google Colab**.
3. Add the key as a Colab secret named `GROQ_API_KEY` (🔑 *Secrets* → enable notebook access).
4. Run Cell 1 and sign in to Google when the pop-up appears.
5. **Knowledge file:** the notebook uses `business_facts.txt` if it exists in Colab (your Day 4 file). If not, it creates a starter file. Add **5 to 8 more true facts** of your own, one fact per line (UPI or cash, how long a facial takes, trial availability, and so on).
6. Run the remaining cells from top to bottom.

---

## ✏️ Customize

- **Facts:** edit `business_facts.txt`. One fact, one line, one idea.
- **Prices and hours:** edit `PRICES` and `HOURS` in Cell 2.
- **Owner details:** set `OWNER_NAME` and `OWNER_PHONE` in the agent cell (the sample number is a placeholder).

---

## 🧠 Three Kinds of Memory

| Kind | What it holds | Parlour example | Built today? |
|------|---------------|-----------------|--------------|
| **Conversation** (short-term) | Messages in this chat | "Anitha asked about a gold facial a minute ago" | ✅ Threads |
| **Customer** (long-term) | Facts saved across chats | "Anitha always books the gold facial" | Idea only (could live in the sheet later) |
| **Knowledge** | The business's documents | "Appointment is preferred for facials and hair spa" | ✅ RAG |

**Which part handles which message?**

| Message | Handled by |
|---------|-----------|
| "How much for 3 haircuts?" | Tool: `get_price` |
| "Are you open on Sunday?" | Tool: `is_open` |
| "Can I walk in for a facial?" | Knowledge: `search_parlour_info` |
| "I'm Anitha, 2 pedicures, urgent" | Tool: `log_order` (after asking for anything missing) |
| "What did I just book?" | Thread memory |

---

## 🧩 Notebook Structure

| Part | What it does |
|------|--------------|
| **1. Three kinds of memory** | The idea, explained in a table |
| **Cell 1: Setup** | Installs packages, loads the Groq key, signs in to Google, opens or creates the sheet |
| **Cell 2: Day 4 tools** | `PRICES`, `HOURS`, `compute_total()`, `Order`, `get_price`, `is_open`, `log_order` |
| **2. Knowledge file** | Loads `business_facts.txt` (or creates a starter file) into the `FACTS` list |
| **3. Why not put everything in the prompt?** | Compares the approximate token cost of all facts vs 3 relevant facts |
| **4. Embeddings and ChromaDB** | Stores each fact as a chunk and searches by meaning, showing distances |
| **5. Chunking** | A `chunk(text, size, overlap)` function and a size comparison |
| **6. RAG as a tool** | The `search_parlour_info` tool |
| **7. Agent with memory** | System prompt, `create_agent(..., checkpointer=InMemorySaver())`, and `chat(thread_id, text)` |
| **Two customers at once** | Anitha and Sravani in separate threads |
| **Test it like a customer** | Policy question, unknown question, follow-up, thread switch |
| **8. Day 5 tests** | Adds rows to `tests.csv` and runs `run_agent_tests()` |
| **9. Sign-off** | Summary table, "break it" questions, final run with an 80% target |

---

## 🔎 How RAG Works Here

```
Customer question
      ↓
Agent decides it is a policy / fact question
      ↓
search_parlour_info → ChromaDB returns the 3 closest facts (Retrieve)
      ↓
Facts are added to the model's context (Augment)
      ↓
Model answers ONLY from those facts (Generate)
```

- **Embeddings:** text turned into numbers, where similar meaning means nearby numbers. ChromaDB creates them for you.
- **Distance:** a smaller distance means a closer meaning.
- **Why not the prompt?** You pay for every input token on every call, and an agent makes several calls per question. With 300 facts, sending only the relevant ones is much cheaper.
- **Tool routing:** exact prices go to `get_price`, hours go to `is_open`, and everything else about policies goes to `search_parlour_info`.

---

## ✂️ Chunking

For short facts, **one fact = one chunk**. For a long document, `chunk()` cuts it into pieces of a given size with a small overlap, so a sentence at the cut isn't lost.

- **Too small:** sentences get cut in half.
- **Too big:** many topics are mixed in one chunk.
- **Goal:** one idea per chunk.

---

## 🧵 Memory with Threads

`InMemorySaver` keeps one history per `thread_id`, so you send only the **new** message.

```python
chat("anitha",  "Hi, I'm Anitha. Can I walk in for a facial?")
chat("sravani", "Hello! How much is a pedicure?")
chat("anitha",  "What's my name?")     # remembers Anitha
chat("sravani", "What's my name?")     # must NOT know Anitha
```

> Memory is lost when the Colab runtime restarts.

---

## 🧪 Tests

**Customer checks:**

1. Ask a policy question in your own words.
2. Ask something that isn't in the facts.
3. Ask a follow-up that depends on your previous message.
4. Switch `thread_id` and check that the agent doesn't remember the other customer.

**Rows added to `tests.csv`** (none of them saves a booking):

| Question | Must include |
|----------|--------------|
| Can I just walk in for a haircut? | `walk` |
| Why does the hair spa price change? | `length` |
| How early must I inform you about a bridal booking? | `3 days` |
| Do you sell lipsticks? | `check with the owner` |
| Who should I contact about bridal makeup? | `Priya` |

`run_agent_tests()` uses a fresh thread per question, so tests stay independent, and waits 2 seconds between calls for the rate limit. The final sign-off target is **at least 80%**.

**"Break it" questions** (things the facts do not cover): student discount, hair colouring, home service. The agent should reply "I'll check with the owner." and not invent an answer.

---

## ✅ Single-Agent Sign-Off

| Part | What you built | Day |
|------|----------------|-----|
| Brain | `ChatGroq`, low temperature | 3 |
| Instructions | System prompt: Role · Facts · Rules · Format | 2 to 3 |
| Tools | `get_price`, `is_open`, `log_order`, `search_parlour_info` | 4 to 5 |
| Memory | Checkpointer + `thread_id` per customer | 5 |
| Knowledge | ChromaDB of the parlour's facts (RAG) | 5 |
| Checks | Pydantic inside `log_order`; `tests.csv` with a pass rate | 3 to 4 |

---

## 🧠 Key Concepts

1. **Search by meaning:** embeddings find the right fact even when the words differ.
2. **RAG as a tool:** the agent decides when to look things up and answers only from what comes back.
3. **Right job, right part:** exact numbers go to tools, policies go to RAG, earlier messages go to memory.
4. **Thread per customer:** one `thread_id` keeps each customer's chat separate.
5. **Honest fallback:** when the facts don't cover a question, the agent says it will check with the owner.
6. **Chunking matters:** one idea per chunk gives the best search results.
7. **Test everything:** a fresh thread per test keeps the pass rate trustworthy.

---

## 📂 Project Structure

```
beauty-parlour/
├── day1/
├── day2/
├── day3/
├── day4/
└── day5/
    ├── Beauty_Parlour_Day5_Memory_RAG.ipynb
    ├── business_facts.txt     (your knowledge file)
    ├── tests.csv              (extended by the notebook)
    └── README.md
```

---

## ⚠️ Security Note

- Never paste your API key into the notebook or commit it to GitHub. Use Colab Secrets.
- The notebook signs in with **your** Google account and can write to your Google Sheets, so use it only on an account you trust.
- The sheet holds customer names, so share it only with people who need it.
- Put only **true** facts in `business_facts.txt`. The agent will repeat whatever is in it.

---

Made with ❤️ as part of the Day 5 LLM learning task.
