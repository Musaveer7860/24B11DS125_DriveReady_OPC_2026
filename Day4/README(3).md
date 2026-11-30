# 💄 Beauty Parlour AI Assistant: Day 4

Day 4 upgrades the assistant into a **tool-using agent**. It now looks up prices and opening hours with tools instead of guessing, validates every booking with **Pydantic**, and saves confirmed bookings as rows in a **Google Sheet**.

**Concepts covered:** tools (`@tool`), agents, structured output with Pydantic, Google Sheets integration (`gspread`), reading agent traces, and testing an agent.

---

## 📌 What This Project Does

- Gives the agent **three tools**, each with one job:
  - `get_price`: exact price for a service and quantity
  - `is_open`: opening hours for a day of the week
  - `log_order`: saves a confirmed booking to Google Sheets
- Uses a **Pydantic `Order` model** that accepts only menu services and `qty >= 1`
- Keeps **exact maths in plain Python** (`compute_total()`), not in the model
- Saves bookings (time, name, service, qty, urgent, total) in a sheet named **Glow Beauty Parlour Bookings**
- Replies in the customer's language (Telugu question → Telugu reply)
- Adds new cases to `tests.csv` and runs the whole suite through the **agent**

---

## 🛠️ Tech Stack

| Part              | Technology                               |
|-------------------|------------------------------------------|
| Language          | Python 3                                 |
| Notebook          | Google Colab                             |
| Framework         | LangChain (`langchain`, `langchain-groq`) |
| LLM API           | Groq, model `openai/gpt-oss-20b`         |
| Validation        | Pydantic                                 |
| Storage           | Google Sheets via `gspread`              |

---

## 🚀 Getting Started

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Open `Beauty_Parlour_Day4_Agent_Tools.ipynb` in **Google Colab**.
3. Add the key as a Colab secret named `GROQ_API_KEY` (🔑 *Secrets* → enable notebook access).
4. Run Cell 1. A Google sign-in pop-up appears, so sign in with the account that should own the sheet.
5. The notebook opens the sheet **Glow Beauty Parlour Bookings**, or creates it (with a header row) the first time. The sheet link is printed.
6. Run the remaining cells from top to bottom.

---

## ✏️ Customize

- **Prices:** edit the `PRICES` dictionary in Cell 2.
- **Hours:** edit the `HOURS` dictionary (Monday to Saturday 10 am to 8 pm, Sunday closed).
- **Owner details:** set `OWNER_NAME` and `OWNER_PHONE` in Cell 3 (the sample number is a placeholder).
- **New service:** add it to `PRICES` **and** to the `Literal[...]` list in the `Order` model, and mention it in the `get_price` docstring.

---

## 🧩 Notebook Structure

| Cell | What it does |
|------|--------------|
| **1. Setup** | Installs packages, loads the Groq key, creates `ChatGroq` (`temperature=0.2`, `max_retries=3`), signs in to Google, opens or creates the sheet |
| **2. Prices, hours, Order, tools** | `PRICES`, `HOURS`, `compute_total()`, the `Order` Pydantic model, and the three tools |
| **3. The agent** | System prompt, `create_agent(...)` with the three tools, and a `chat()` function with memory and polite error handling |
| **4. The trace** | Prints every message: question → tool calls → tool results → answer |
| **Test it like a customer** | Three cases where nothing wrong may reach the sheet |
| **Add cases to `tests.csv`** | Appends 6 new rows and runs `run_agent_tests()` |
| **Structured extraction** | `llm.with_structured_output(Order)` on messy messages |
| **Booking demo** | A full booking for "Divya" and the sheet link |
| **Bad tool experiment** | An agent with a vaguely named tool (`tool1`, docstring "does stuff") |
| **Count calls** | Counts tool calls and model calls in a trace |
| **`business_facts.txt`** | Writes a plain-text fact sheet about the parlour |

---

## 🔧 How the Tools Work

| Tool | Input | Output |
|------|-------|--------|
| `get_price(service, qty)` | A menu service and quantity | `"3 x haircut = Rs 450"`, or a message listing the menu if the service is unknown |
| `is_open(day)` | A day of the week | Opening hours, or "closed" for Sunday |
| `log_order(name, service, qty, urgent)` | Booking details | Validates with `Order`, appends a row to the sheet, and returns a confirmation with the total |

The **docstring of each tool** tells the model *when* to use it, so clear docstrings matter.

---

## ✅ Pydantic Validation

The `Order` model protects the sheet from bad data:

- `service` must be one of the 17 menu items (`Literal[...]`)
- `qty` must be at least 1 (`ge=1`)
- `name` and `urgent` are required fields

If validation fails, `log_order` returns an error message and the agent asks the customer to correct it, so nothing is written to the sheet.

---

## 🧪 Tests

**Customer cases where the sheet must stay clean:**

| Message | Expected behaviour |
|---------|--------------------|
| "How much for hair colouring?" | Not on the menu → "I'll check with the owner." |
| "Book 2 manicures for me" | No name given → the agent asks for it |
| "I'm Sita, I want 0 haircuts" | Quantity 0 → rejected |

**New rows added to `tests.csv`:**

| Question | Must include |
|----------|--------------|
| How much for hair colouring? | `check with the owner` |
| Book 2 manicures for me | `name` |
| How much for 4 haircuts? | `600` |
| Price of a basic facial? | `400` |
| Are you open on Sunday? | `closed` |
| How much for bridal makeup? | the owner's phone number |

`run_agent_tests()` sends every question through the **agent** with fresh memory, prints PASS or FAIL, and waits 2 seconds between calls to respect rate limits.

---

## 🔬 Experiments

1. **Structured extraction:** `with_structured_output(Order)` turns messy messages (like "hi anitha here need 2 haircuts urgent pls") into `Order` objects, then `compute_total()` gives the price.
2. **Bad tool vs good tool:** an agent with a poorly named, poorly documented `tool1` is compared with the real `get_price` agent to see whether the tool gets called and whether the answer is right.
3. **Counting calls:** a multi-part question ("Are you open on Sunday? And how much for 2 pedicures and 1 cleanup?") shows how many tool calls and model calls one answer needs.

---

## 🧠 Key Concepts

1. **Tools beat guessing:** prices and hours come from code, so they are always exact.
2. **One job per tool:** small, focused tools are easier for the model to use correctly.
3. **Docstrings are instructions:** the model reads them to decide when and how to call a tool.
4. **Validate before saving:** Pydantic stops invalid data from reaching the sheet.
5. **Maths in Python, not in the model:** `compute_total()` is exact every time.
6. **Read the trace:** it shows exactly which tools were called and with what values.
7. **Fail politely:** the owner sees the real error in the console, and the customer sees a friendly message.
8. **Test the agent, not only the prompt:** the same CSV suite now checks tool behaviour.

---

## 📂 Project Structure

```
beauty-parlour/
├── day1/
├── day2/
├── day3/
└── day4/
    ├── Beauty_Parlour_Day4_Agent_Tools.ipynb
    ├── tests.csv              (extended by the notebook)
    ├── business_facts.txt     (created by the notebook)
    └── README.md
```

---

## ⚠️ Security Note

- Never paste your API key into the notebook or commit it to GitHub. Use Colab Secrets.
- The notebook signs in with **your** Google account and can write to your Google Sheets, so use it only on an account you trust.
- The sheet holds customer names, so share it only with people who need it.

---

Made with ❤️ as part of the Day 4 LLM learning task.
