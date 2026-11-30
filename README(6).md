# 💄 Glow Beauty Parlour: AI Assistant

An AI assistant for a ladies beauty parlour, built step by step over six days. It answers customer questions in **English and Telugu**, gives **exact prices and opening hours**, searches the parlour's **policies**, remembers each customer's chat, and **saves bookings to a Google Sheet**. Every message is first sorted by a **LangGraph router** and handled by a focused agent.

---

## 📌 What the Assistant Can Do

- 💬 Chat in the customer's language (a Telugu question gets a Telugu reply)
- 💰 Give exact prices with tools, never guesses (for example, eyebrow + upper lip threading = Rs 50)
- 🕒 Check opening hours (Monday to Saturday, 10 AM to 8 PM, closed on Sundays)
- 📚 Answer policy questions from the parlour's facts (RAG with ChromaDB)
- 📝 Take bookings, check them with Pydantic, and save them to Google Sheets
- 👰 Send bridal, party makeup and saree draping questions to the owner instead of quoting prices
- 🙋 Say **"I'll check with the owner."** when it does not know, never invents an answer
- 🧠 Remember each customer's conversation (one thread per customer)
- 🔀 Route every message: order, question, or other

---

## 🛠️ Tech Stack

| Part             | Technology                                   |
|------------------|----------------------------------------------|
| Language         | Python 3                                     |
| Notebooks        | Google Colab                                 |
| LLM API          | Groq, model `openai/gpt-oss-20b`             |
| Frameworks       | OpenAI SDK (Days 1 to 2), LangChain (Days 3 to 6), LangGraph (Days 5 to 6) |
| Vector database  | ChromaDB                                     |
| Validation       | Pydantic                                     |
| Storage          | Google Sheets via `gspread`                  |

---

## 🗓️ Six-Day Journey

| Day | Theme | What was built |
|-----|-------|----------------|
| **1** | LLM setup | Connected to the Groq API, wrote the first system prompt (ROLE / FACTS / RULES / FORMAT), and ran 5 experiments: temperature, hallucination, no memory, tokens in English vs Telugu, and questions outside the facts |
| **2** | Chatbot basics | `MENU` dictionary, `get_price()`, a logging decorator, safe API calls with try/except, memory by hand (`MAX_TURNS`), a few-shot classifier, and order-to-JSON extraction |
| **3** | LangChain | Prompt template, chain (`prompt \| llm \| parser`), memory with `MessagesPlaceholder`, a 10-question `tests.csv` with a pass rate, and a first look at agents |
| **4** | Tools + structured output | Tools `get_price`, `is_open`, `log_order`; Pydantic `Order` model; Google Sheets bookings; reading agent traces; testing the agent |
| **5** | Memory + RAG | ChromaDB knowledge base, `search_parlour_info` tool, chunking, checkpointer with `thread_id` per customer, and a single-agent sign-off |
| **6** | Workflows + LangGraph | Router with three intents, two focused agents, `StateGraph` with a conditional edge, drawing and streaming the graph, and plan-and-execute |

Each day has its own folder with a notebook and a detailed README.

---

## 🏗️ Final Architecture

```
Customer message
      │
      ▼
  classify  (structured output → intent)
      │
      ├── order ──► Order agent ──► get_price, log_order ──► Google Sheet
      │
      ├── faq ────► FAQ agent ────► get_price, is_open, search_faq (RAG)
      │
      └── other ──► Fixed greeting (no model call)
```

**Who handles what**

| Customer message | Handled by |
|------------------|-----------|
| "How much for 3 haircuts?" | Tool: `get_price` |
| "Are you open on Sunday?" | Tool: `is_open` |
| "Can I walk in for a facial?" | Knowledge search (RAG) |
| "I'm Anitha, 2 pedicures, urgent" | Tool: `log_order`, after asking for anything missing |
| "What did I just book?" | Thread memory |
| "How much for bridal makeup?" | Owner contact only, no price |

---

## 🚀 Getting Started

1. Create a free account at [console.groq.com](https://console.groq.com) and generate an **API key**.
2. Open any notebook in **Google Colab**.
3. Add the key as a Colab secret named **`GROQ_API_KEY`** (🔑 *Secrets* in the left sidebar → enable notebook access).
4. For Days 4 to 6, sign in to Google when the pop-up appears so the notebook can use the bookings sheet.
5. Run the cells from top to bottom.

---

## ✏️ Customize for Your Parlour

| What | Where |
|------|-------|
| Parlour name | `PARLOR_NAME` / system prompt |
| Owner name and phone | `OWNER_NAME`, `OWNER_PHONE` (the sample phone number is a placeholder) |
| Services and prices | `MENU` (Days 2 to 3) or `PRICES` (Days 4 to 6) |
| Opening hours | `HOURS` |
| Policies and facts | `business_facts.txt` (Day 5) or the `FAQ` list (Day 6) |
| New service | Add it to `PRICES` **and** to the `Literal[...]` list in the `Order` model |

---

## 📂 Project Structure

```
beauty-parlour/
├── README.md                  ← this file
├── day1/   Beauty_Parlour_LLM_Setup.ipynb          + README.md
├── day2/   Beauty_Parlour_Day2_Chatbot.ipynb       + README.md
├── day3/   Beauty_Parlour_Day3_Assistant.ipynb     + README.md
├── day4/   Beauty_Parlour_Day4_Agent_Tools.ipynb   + README.md
├── day5/   Beauty_Parlour_Day5_Memory_RAG.ipynb    + README.md
└── day6/   Beauty_Parlour_Day6_LangGraph.ipynb     + README.md
```

Files created while running the notebooks: `tests.csv` (Days 3 to 5) and `business_facts.txt` (Days 4 to 5).

---

## 🧠 Key Learnings

1. **System prompt structure:** ROLE, FACTS, RULES and FORMAT keep answers accurate.
2. **Facts reduce hallucination:** "use only the facts" plus an honest fallback beats guessing.
3. **LLMs have no memory:** history must be resent, or stored with a thread per customer.
4. **Tools for exact answers:** prices, hours and totals come from code, not from the model.
5. **Validate before saving:** Pydantic stops bad data from reaching the sheet.
6. **RAG for knowledge:** search by meaning and send only the relevant facts.
7. **Workflow outside, agents inside:** rules that must never be skipped belong in the fixed path.
8. **Focused agents:** give each agent only the tools its job needs.
9. **Test, don't hope:** `tests.csv` with expected words gives a measurable pass rate.
10. **Read the trace:** it shows which tools ran and why.

---

## 🔮 What's Next

Day 7 is the first **offline lab day in VS Code**. The plan from the Day 6 notebook:

- Add a **checkpointer** to the graph so it remembers each customer
- Let it **pause for the owner's approval** before sensitive steps such as confirming a bridal or party booking, giving a discount, or accepting a same-day booking when the parlour is busy

---

## ⚠️ Security Note

- Never paste your API key into a notebook or commit it to GitHub. Use Colab Secrets or environment variables.
- The notebooks sign in with **your** Google account and can write to your Google Sheets, so use them only on an account you trust.
- The bookings sheet holds customer names, so share it only with people who need it.
- Put only **true** facts in the knowledge file, because the assistant repeats whatever is in it.

---

Made with ❤️ as a six-day LLM learning project.
