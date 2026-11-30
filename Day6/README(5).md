# 💄 Beauty Parlour AI Assistant: Day 6

Day 6 turns the single agent into a **workflow**. A **router** first sorts every customer message (order, question, or other) and then sends it down the right path to a focused agent. We build it first in plain Python, then as a **LangGraph** graph that you can draw and stream.

**Concepts covered:** workflows vs agents, planning techniques, plain-Python router, LangGraph state, nodes and edges, conditional edges, drawing and streaming the graph, and agents inside a workflow.

---

## 📌 What This Project Does

- Sorts each message into an intent: **`order`**, **`faq`** or **`other`** (structured output with Pydantic)
- Sends it to the right path:
  - `order` → **order agent** (`get_price`, `log_order`)
  - `faq` → **FAQ agent** (`search_faq`, `get_price`, `is_open`)
  - `other` → a fixed greeting, with no model call
- Builds the same flow as a **LangGraph `StateGraph`** with one conditional edge
- **Draws** the graph and **streams** each step so you can see which node ran
- Demonstrates **Plan-and-Execute** on a big multi-part request

---

## 🛠️ Tech Stack

| Part       | Technology                                |
|------------|-------------------------------------------|
| Language   | Python 3                                  |
| Notebook   | Google Colab                              |
| Framework  | LangChain + **LangGraph**                 |
| LLM API    | Groq, model `openai/gpt-oss-20b`          |
| Validation | Pydantic                                  |
| Storage    | Google Sheets via `gspread`               |

---

## 🚀 Getting Started

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Open `Beauty_Parlour_Day6_LangGraph.ipynb` in **Google Colab**.
3. Add the key as a Colab secret named `GROQ_API_KEY` (🔑 *Secrets* → enable notebook access).
4. Run Cell 1 and sign in to Google when the pop-up appears.
5. Run the remaining cells from top to bottom.

> ⚠️ The streaming demo includes a booking message ("I'm Anitha, book 2 pedicures"), so **one row will be added to your sheet**.

> The graph picture needs internet, because Colab draws it with an online service.

---

## ✏️ Customize

- **Owner details:** set `OWNER_NAME` and `OWNER_PHONE` in Cell 2 (the sample number is a placeholder).
- **Prices and hours:** edit `PRICES` and `HOURS`.
- **Policies:** edit the `FAQ` list. `search_faq` is a simple keyword search, a stand-in for the Day 5 RAG search. Swap in your ChromaDB search if you like.

---

## ⚖️ Workflows vs Agents

| | Workflow | Agent |
|---|---|---|
| **Who decides the path?** | You, in code | The model, at run time |
| **Predictable?** | Yes: same input, same steps | Less: it may take different steps |
| **Good for** | Known process: order → check → save → confirm | Open questions |
| **In this project** | Every message is first sorted: order, question or other | Inside each path, the agent picks its tools |

**Pattern:** workflow on the outside (fixed big steps), agents on the inside (judgement). A rule that must never be skipped belongs in the fixed path, not in the model's choices.

---

## 🗺️ Planning Techniques

| Technique | How it works | Good for |
|-----------|--------------|----------|
| **Chain-of-Thought** | Reason step by step before answering | Maths or logic in one reply, no tools |
| **ReAct** | Think → act with a tool → observe → repeat | Each step depends on the last result |
| **Plan-and-Execute** | Write a numbered plan first, then do each step, then check | Bigger tasks with several parts |

**Demo:** the notebook asks the model for a numbered plan (without doing it), then an agent carries the plan out with tools for this request:

> "I'm coming with 2 friends on Saturday: 3 basic facials, 3 pedicures and eyebrow threading for all three. What's the total, and do you take walk-ins?"

Compare the plan with what the agent actually does.

---

## 🧩 Notebook Structure

| Part | What it does |
|------|--------------|
| **Cell 1: Setup** | Installs packages (including `langgraph`), loads the Groq key, signs in to Google, opens or creates the sheet |
| **Cell 2: Tools** | `get_price`, `is_open`, `search_faq`, `log_order`, plus `Order` and `compute_total()` |
| **Topic 1: Workflows vs agents** | Comparison table |
| **Topic 2: Planning** | Techniques table and the plan-then-execute demo |
| **Cell 3: Two focused agents** | `faq_agent` and `order_agent`, each with only the tools it needs |
| **Topic 3: Plain-Python router** | `Intent` model, `classifier`, and `handle()` with if/else |
| **Topic 4: State** | `ParlourState` with `message`, `intent`, `reply` |
| **Topics 5 and 6: Nodes and edges** | `classify`, `answer_faq`, `take_order`, `other`, `route`, and the compiled graph |
| **Topic 7: Draw the graph** | Shows the graph as a picture |
| **Topic 8: Run and stream** | Streams updates for 5 test messages |
| **Test like a customer** | Hard-to-sort messages |
| **Your 50%** | Build your own workflow |
| **Before Day 7** | Preparation for the offline lab |
| **Summary** | One-table recap |

---

## 🔀 The Workflow

```
START → classify ─┬─ order → order agent ─┐
                  ├─ faq   → FAQ agent  ──┼→ END
                  └─ other → greeting ────┘
```

- **State:** one shared dictionary that travels through the graph. Each node returns **only the keys it changes**, for example `{"intent": "faq"}`.
- **Node:** a step (a Python function). **Edge:** an arrow to the next step.
- **Conditional edge:** `route()` reads `state["intent"]` and picks the next node.
- **Compile:** the graph must be compiled with `builder.compile()` before it runs.
- **Streaming:** `graph.stream(..., stream_mode="updates")` prints one line per node, so if a message goes the wrong way, the first line (the intent) tells you why.

---

## 🎯 Why Two Focused Agents?

Each agent gets **only the tools its job needs**.

| Agent | Tools | Cannot do |
|-------|-------|-----------|
| FAQ agent | `search_faq`, `get_price`, `is_open` | Save a booking, even by mistake |
| Order agent | `get_price`, `log_order` | Answer policy questions |

---

## 🧪 Test It Like a Customer

**Streaming test messages:**

| Message | Intended path |
|---------|---------------|
| Do you do eyebrow threading, and how much? | `faq` |
| I'm Anitha, book 2 pedicures | `order` (saves a row) |
| Good morning! | `other` |
| How much is a hair spa for long hair? | `faq` |
| How much for bridal makeup? | `faq` (owner contact only) |

**Hard-to-sort messages** (none of these saves a booking):

- "I want to know if you can do a facial by tomorrow" (question or booking?)
- "hi"
- "nenu eyebrow threading ki entha?" (Telugu-English mix)

If a message is routed wrongly, improve the `Field(description=...)` of the `Intent` model or add a few-shot example (Day 2).

---

## 🛠️ Your 50%: Build Your Own Workflow

1. **Draw first:** on paper, draw your workflow and mark every decision as a diamond.
2. **Your state:** write a `TypedDict` with the keys your workflow needs.
3. **Your router:** a classifier with `Literal` intents and a graph with at least **3 nodes and 1 conditional edge**.
4. **See it:** draw the graph in Colab and compare it with your paper drawing.
5. **Test every path:** send at least one real message down each branch and save the streamed output.

**Ideas:** add a `bridal` intent (a node that only gives the owner's contact) or a `complaint` intent (apologise and ask the customer to call the owner). Add the new label to **both** the `Literal` and the mapping in `add_conditional_edges`.

---

## 🧠 Key Concepts

| Idea | One line |
|------|----------|
| Workflow vs agent | You fix the path vs the model chooses it |
| Planning | CoT, ReAct, Plan-and-Execute |
| Plain router | Classify once, then if/else |
| State | One shared dict; nodes return only what they change |
| Nodes and edges | Steps and arrows, START to END, then `compile()` |
| Conditional edges | A function picks the next node |
| Draw and stream | Picture of the graph; one update per step |
| Agents in a workflow | Workflow routes, focused agents handle |

---

## ⚠️ Current Limitation

This graph has **no conversation memory yet**: each message is handled on its own. On Day 7, a checkpointer is added so it remembers each customer and can pause for the owner's approval.

---

## 🔮 Before Day 7

Day 7 is the first **offline lab day, in VS Code**.

- Install Python and VS Code on your laptop (or check the lab PC).
- Make sure you can open your GitHub repository there.
- List the steps in the parlour where the **owner must say yes before anything happens**. Ideas: confirming a bridal or party booking, giving any discount, or accepting a same-day booking when the parlour is busy.

---

## 📂 Project Structure

```
beauty-parlour/
├── day1/
├── day2/
├── day3/
├── day4/
├── day5/
└── day6/
    ├── Beauty_Parlour_Day6_LangGraph.ipynb
    └── README.md
```

---

## ⚠️ Security Note

- Never paste your API key into the notebook or commit it to GitHub. Use Colab Secrets.
- The notebook signs in with **your** Google account and can write to your Google Sheets, so use it only on an account you trust.
- The sheet holds customer names, so share it only with people who need it.

---

Made with ❤️ as part of the Day 6 LLM learning task.
