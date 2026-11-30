# 💄 Beauty Parlour AI Chatbot: Day 2

Day 2 turns the Day 1 setup into a **working chatbot** for *Glow Beauty Parlour*. The bot now remembers the conversation, classifies customer messages, converts orders into structured data, calculates prices with a Python function, and handles API errors without crashing.

**Concepts covered:** prompts, memory, dicts / JSON, functions, decorators, and try / except.

---

## 📌 What This Project Does

- Holds a **live chat** with a customer, with memory of recent messages
- Stores the price list as a Python **dictionary** (`MENU`) and feeds it to the model
- Calculates totals with a **`get_price()`** function (with type hints and a docstring)
- Logs every function call using a **decorator**
- Handles API failures with **try / except**, so the bot never crashes
- Classifies messages (order, question, bridal enquiry, complaint) using **few-shot prompting**
- Extracts an order from free text into **JSON**, then into a Python dict

---

## 🛠️ Tech Stack

| Part      | Technology                        |
|-----------|-----------------------------------|
| Language  | Python 3                          |
| Notebook  | Google Colab / Jupyter            |
| LLM API   | Groq (OpenAI-compatible endpoint) |
| Model     | `openai/gpt-oss-20b`              |
| Library   | `openai` Python SDK               |

---

## 🚀 Getting Started

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Open `Beauty_Parlour_Day2_Chatbot.ipynb` in Google Colab (or Jupyter).
3. Add the key as a secret named `GROQ_API_KEY`:
   - **Colab:** 🔑 *Secrets* in the left sidebar → add secret → enable notebook access.
   - **Jupyter:** the notebook asks you to type the key with `getpass`.
4. Run all cells from top to bottom.

> If you already ran the Day 1 notebook in the same session, Day 2 reuses its `client` and `MODEL`. Otherwise it creates them automatically.

---

## ✏️ Customize

Edit these in the business details cell:

```python
PARLOR_NAME = "Glow Beauty Parlour"
OWNER_NAME  = "Priya"
OWNER_PHONE = "9876543210"
```

The `MENU` dictionary holds all services and prices in rupees. Change a price there and the system prompt updates automatically.

---

## 🧩 Notebook Structure

| Section | What it does |
|---------|--------------|
| **Setup** | Installs `openai`, loads the API key, builds the client |
| **Business details + `MENU`** | Parlour info and the price dictionary |
| **System prompt** | ROLE / FACTS / RULES / FORMAT, with the menu inserted using `json.dumps(MENU)` |
| **`log_call` decorator** | Prints every function call and its result |
| **`get_price(service, qty)`** | Returns menu price × quantity, or `-1` if the service is not on the menu |
| **`ask_model()`** | One safe API call that catches `RateLimitError`, `AuthenticationError`, `APIConnectionError` |
| **`chat()` + memory** | Keeps the system message plus the last `MAX_TURNS` messages |
| **`classify()`** | Few-shot classifier with 4 labelled examples |
| **`extract_order()`** | Turns a customer message into JSON, then a dict |
| **Demos** | Price tests, rules test, classifier test, JSON order test |
| **Live chat** | Interactive loop with commands |

---

## ✅ Day 2 Tasks

| Task | Topic | What to do |
|------|-------|------------|
| **1** | Prompt rules | Delete the `RULES:` block in the system prompt, re-run, and compare the answers (for example bridal makeup pricing) |
| **2** | Few-shot prompting | Run the classifier on new messages and check the labels |
| **3** | JSON output | Extract an order into JSON, parse it with `json.loads`, and compute the price |
| **4** | Memory | Set `MAX_TURNS = 2`, chat for a few turns, and see what the bot forgets |
| **5** | Dictionaries | Store the menu as a `dict` (service → price) and use it in the prompt and in `get_price()` |

---

## 💬 Live Chat Commands

Run the last cell and type your messages. Type `bye`, `exit` or `quit` to stop.

| Command | Action |
|---------|--------|
| `/order <text>` | Extract an order as a dict from the text |
| `/classify <text>` | Show the label for the text |
| `/history` | Show how many messages are in memory |
| anything else | Normal chat with the bot |

**Example:**

```
You: /order hi Anitha here, need haircut for 2 kids, urgent pls
You: /classify do you work on sundays?
You: నాకు ఫేషియల్ కావాలి, ధర ఎంత?
```

---

## 🧠 Key Concepts

1. **Prompt structure:** ROLE, FACTS, RULES and FORMAT keep answers accurate and consistent.
2. **Memory is manual:** the model has no memory, so the code resends recent history on every call.
3. **Few-shot prompting:** showing a few labelled examples teaches the model the task without any training.
4. **Structured output:** asking for JSON-only output lets Python code use the model's answer directly.
5. **Dictionaries:** a single `MENU` dict is the one source of truth for prices.
6. **Functions + type hints:** `get_price(service: str, qty: int = 1) -> int` is clear and easy to test.
7. **Decorators:** `@log_call` adds logging without changing the function itself.
8. **try / except:** friendly fallback messages instead of crashes when the API fails.

---

## 📂 Project Structure

```
beauty-parlour/
├── day1/
│   ├── Beauty_Parlour_LLM_Setup.ipynb
│   └── README.md
└── day2/
    ├── Beauty_Parlour_Day2_Chatbot.ipynb
    └── README.md
```

---

## 🔮 Next Steps

- Connect the classifier to the chat (route bridal enquiries straight to the owner)
- Save confirmed orders to a file or database
- Build a web or WhatsApp interface
- Add appointment booking and slot checking

---

## ⚠️ Security Note

Never paste your API key into the notebook or commit it to GitHub. Always use Colab Secrets or environment variables.

---

Made with ❤️ as part of the Day 2 LLM learning task.
