# 💄 Beauty Parlour AI Assistant: Day 3

Day 3 moves the chatbot from the plain OpenAI SDK to **LangChain**. The assistant now uses a prompt template, a chain, and built-in memory. We also add an **automated test suite** to measure how reliable the prompt is, and a first look at **agents**.

**Concepts covered:** LangChain, prompt templates, chains (LCEL), message history, automated testing, temperature vs reliability, and a sneak peek at agents.

---

## 📌 What This Project Does

- Builds the assistant as a LangChain **chain**: `prompt | llm | StrOutputParser()`
- Keeps **conversation memory** using `MessagesPlaceholder`
- Runs **10 automated tests** from a CSV file and reports a pass rate
- Compares **temperature 0.3 vs 1.0** to see how it affects reliability
- Creates the same assistant as an **agent** (tools will be added on Day 4)
- Adds plain Python helpers `get_price()` and `is_open()`

---

## 🛠️ Tech Stack

| Part       | Technology                         |
|------------|------------------------------------|
| Language   | Python 3                           |
| Notebook   | Google Colab                       |
| Framework  | LangChain (`langchain`, `langchain-groq`) |
| LLM API    | Groq                               |
| Model      | `openai/gpt-oss-20b`               |

---

## 🚀 Getting Started

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Open `Beauty_Parlour_Day3_Assistant.ipynb` in **Google Colab**.
3. Add the key as a Colab secret named `GROQ_API_KEY` (🔑 *Secrets* in the left sidebar → enable notebook access).
4. Run the cells from top to bottom.

> This notebook reads the key with `google.colab.userdata`, so it is meant to run in Colab.

---

## ✏️ Customize

Edit these in Cell 2:

```python
PARLOR_NAME = "Glow Beauty Parlour"
OWNER_NAME  = "Priya"
OWNER_PHONE = "9876543210"
```

The `MENU` dictionary holds all services and prices. The system prompt reads from it automatically.

---

## 🧩 Notebook Structure

| Cell | What it does |
|------|--------------|
| **1. Setup** | Installs LangChain, loads the API key, creates `ChatGroq` (`temperature=0.3`) |
| **2. Business details + `MENU`** | Parlour info and the price dictionary |
| **3. Assistant** | System prompt, `ChatPromptTemplate`, `MessagesPlaceholder("history")`, the chain, and an `ask()` function with memory |
| **4. Tests** | `tests.csv` with 10 questions, plus `run_tests()` that prints PASS/FAIL and the pass rate |
| **5. Agent sneak peek** | `create_agent(model=llm, tools=[], system_prompt=SYSTEM)` |
| **Test like a customer** | Four sample questions through `ask()` |
| **Temperature experiment** | Runs the test suite at temperature 1.0 (twice), then resets to 0.3 |
| **Helper functions** | `get_price(service, qty)` and `is_open(day, hour)` |

---

## 🔗 How the Chain Works

```
prompt  →  llm  →  StrOutputParser
```

1. `ChatPromptTemplate` builds the message list: system prompt, chat history, and the new question.
2. `ChatGroq` sends it to the model.
3. `StrOutputParser` returns the reply as plain text.

**Memory:** `ask()` passes `history` into the chain, then appends the new question and answer to it. The `_esc()` helper doubles the curly braces in the system prompt (the menu JSON contains `{}`) so the template does not treat them as blanks.

---

## 🧪 Automated Tests

`tests.csv` has two columns: a real customer question and a word that the answer **must include**.

| Question | Must include |
|----------|--------------|
| Eyebrow and upper lip threading? | `50` |
| Basic facial? | `400` |
| Haircut for 3 kids? | `450` |
| Hair spa for medium hair? | `800` |
| Open on Sundays? | `closed` |
| Timings? | `10` |
| Bridal makeup price? | `9876543210` (owner's number) |
| How early to book bridal makeup? | `3 days` |
| Hair colouring? | `check with the owner` |
| Appointment for hair spa? | `appointment` |

These cover the rules that would cost money or customers if wrong: threading totals, bridal enquiries, Sundays, and services that are not on the menu.

`run_tests()` prints PASS or FAIL for each row and returns the pass rate. Results from each run are stored in a `results` dictionary so different settings can be compared.

---

## 🌡️ Temperature Experiment

| Run | Setting |
|-----|---------|
| `v1 prompt, temp 0.3` | Normal setting |
| `temp 1.0, run 1` | High temperature |
| `temp 1.0, run 2` | High temperature, repeated |

Running the same test suite at a higher temperature (twice) shows how much the pass rate changes between runs. For a business bot that must be accurate, lower temperature is usually the safer choice.

---

## 🧠 Key Concepts

1. **LangChain chains:** the `|` operator connects prompt, model, and parser into one pipeline.
2. **Prompt templates:** the system prompt stays fixed while history and the question change.
3. **Memory:** the model is stateless, so the history list is passed on every call.
4. **Automated testing:** a CSV of questions with expected words gives a measurable pass rate.
5. **Temperature:** higher values give more variety but less consistency.
6. **Agents:** an agent can use tools (added in Day 4); here it has none yet.
7. **Plain Python still matters:** `get_price()` and `is_open()` give exact answers that don't depend on the model.

---

## 📂 Project Structure

```
beauty-parlour/
├── day1/
│   ├── Beauty_Parlour_LLM_Setup.ipynb
│   └── README.md
├── day2/
│   ├── Beauty_Parlour_Day2_Chatbot.ipynb
│   └── README.md
└── day3/
    ├── Beauty_Parlour_Day3_Assistant.ipynb
    ├── tests.csv        (created when you run Cell 4)
    └── README.md
```

---

## 🔮 Next Steps (Day 4)

- Give the agent **tools**: `get_price()` and `is_open()`
- Let the agent decide when to call a tool instead of guessing
- Re-run the test suite and compare the pass rate

---

## ⚠️ Security Note

Never paste your API key into the notebook or commit it to GitHub. Use Colab Secrets or environment variables.

---

Made with ❤️ as part of the Day 3 LLM learning task.
