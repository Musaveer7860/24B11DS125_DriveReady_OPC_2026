# 💄 Beauty Parlour AI Assistant: Day 1

A beginner-friendly notebook that sets up an **LLM-powered customer assistant** for a ladies beauty parlour (*Glow Beauty Parlour*). The assistant answers questions about services, prices, and timings, replies in the customer's own language (English or Telugu), and never makes up information.

Day 1 covers the basics: connecting to an LLM API, writing a good system prompt, and running 5 small experiments to understand how LLMs behave.

---

## 📌 What This Project Does

- Connects to an LLM (`openai/gpt-oss-20b`) through the **Groq API** using the OpenAI Python SDK
- Uses a structured **system prompt** (ROLE, FACTS, RULES, FORMAT) so the bot answers only from the parlour's real details
- Sends bridal / party makeup / saree draping questions to the owner instead of guessing prices
- Replies in the **same language** as the customer (Telugu question → Telugu reply)
- Includes experiments on temperature, hallucination, memory, tokens, and out-of-scope questions

---

## 🛠️ Tech Stack

| Part      | Technology                          |
|-----------|-------------------------------------|
| Language  | Python 3                            |
| Notebook  | Google Colab / Jupyter              |
| LLM API   | Groq (OpenAI-compatible endpoint)   |
| Model     | `openai/gpt-oss-20b`                |
| Library   | `openai` Python SDK                 |

---

## 🚀 Getting Started

### 1. Get a Groq API key
Create a free account at [console.groq.com](https://console.groq.com) and generate an API key.

### 2. Open the notebook
Upload `Beauty_Parlour_LLM_Setup.ipynb` to [Google Colab](https://colab.research.google.com), or run it locally in Jupyter.

### 3. Add your API key (never paste it into the code)

- **Google Colab:** open 🔑 *Secrets* in the left sidebar → add a secret named `GROQ_API_KEY` → turn on notebook access.
- **Jupyter:** the notebook will ask you to type the key using `getpass` when you run the cell.

### 4. Run all cells
Run the cells from top to bottom. The first cell installs the `openai` package.

---

## ✏️ Customize for Your Parlour

Change these details in the notebook:

```python
PARLOR_NAME = "Glow Beauty Parlour"
OWNER_NAME  = "Priya"
OWNER_PHONE = "9876543210"
```

Also edit the `FACTS` section inside `PARLOR_SYSTEM` to match your real services, prices, and timings.

---

## 🧠 How the System Prompt Works

The prompt is split into four clear parts:

| Section  | Purpose                                                                         |
|----------|---------------------------------------------------------------------------------|
| `ROLE`   | Tells the model who it is (the parlour's assistant)                             |
| `FACTS`  | The only information the bot is allowed to use (services, prices, timings)      |
| `RULES`  | Don't invent anything, add threading prices correctly, redirect bridal/party makeup to the owner, say "I'll check with the owner." when unsure, reply in the customer's language |
| `FORMAT` | Keep replies under 40 words and friendly                                        |

A small helper function `ask(system, user, temperature)` makes one API call and returns the reply along with token usage.

---

## 🧪 Experiments in the Notebook

| # | Experiment | What it shows |
|---|------------|---------------|
| 1 | **Temperature** (0.2 vs 1.2) | Low temperature gives consistent answers; high temperature gives more varied, creative ones |
| 2 | **Hallucination** (with vs without facts) | Without facts the model may invent prices and services; with facts it stays accurate |
| 3 | **No memory** | The model forgets between separate calls, so chat history must be resent in the `messages` list |
| 4 | **Tokens: English vs Telugu** | Compares `prompt_tokens` for the same request in both languages |
| 5 | **Questions outside the facts** | Checks that the bot says "I'll check with the owner." instead of guessing |

---

## 💬 Sample Questions Tested

- How much for eyebrow and upper lip threading?
- Can I get a facial right now?
- How much do you charge for bridal makeup?
- Do you do saree draping for weddings?
- Do you sell cosmetics and skin care products?
- నాకు కనుబొమ్మల త్రెడ్డింగ్ ఎంత?

---

## 📂 Project Structure

```
beauty-parlour-day1/
├── Beauty_Parlour_LLM_Setup.ipynb
└── README.md
```

---

## 🔑 Key Learnings (Day 1)

1. A **system prompt** controls the bot's role, knowledge, rules, and style.
2. Giving the model **FACTS** and a "use only the facts" rule reduces hallucination.
3. **Temperature** controls how creative or consistent replies are.
4. LLM API calls are **stateless**: you must send the conversation history every time.
5. **Token usage** differs by language, which affects cost and limits.
6. **API keys** must be stored in secrets, never hard-coded in the notebook.

---

## 🔮 Next Steps

- Build a simple chat loop with memory
- Add a web or WhatsApp interface
- Add appointment booking
- Store services and prices in a file or database instead of the prompt

---

## ⚠️ Security Note

Never commit your API key to GitHub. Use Colab Secrets or environment variables.

---

Made with ❤️ as part of the Day 1 LLM learning task.
