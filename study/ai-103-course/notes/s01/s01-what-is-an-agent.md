# S01: What is an AI agent?

**Video:** ~30 min · **Status:** ✅ done (2026-11-30)

> **Revise in 60 seconds:**
> - An **agent** = software that uses an LLM as its "brain" to reach a goal on its own: **reasoning + tools + memory**. An LLM only predicts tokens; an API call is one prompt, one response.
> - **Tokens** drive cost and the context-window limit. **System instructions** are sent with every request; user messages change.
> - **Tool calling:** the model *asks* (JSON), and code *runs* the tool. **Memory:** short-term (one conversation) vs long-term (across conversations).
> - **Microsoft Foundry** = the platform (not a framework) for models and agents: hosting, identity (**Entra Agent ID** + human sponsor), **tracing**, safety.
> - **Safety:** content filters on input and output (**low threshold = strictest**), **Prompt Shields** against jailbreak (direct) and indirect prompt injection, **red teaming** to find weaknesses first.

---

## Part 1 (0–10 min)

### Recall (written from memory)

#### What is an agent?

- A piece of software that **works on its own to complete a task for the user** (e.g. checking the current weather).
- More than a simple request to GPT: it is a **persistent service** that can perform **multi-step tasks without needing a human at every step**.
- It uses an LLM (e.g. GPT-5) to **reason** about the question you ask.
- It can **call external services** (APIs, web search) and then return an answer.

**Analogy**

| Tool (e.g. a calculator) | Agent (e.g. an employee) |
|---|---|
| Does exactly what you tell it | Receives a goal and figures out the steps to reach it |

**Autonomy:** the agent decides on its own **when to ask for help**, **when to call a tool** for information, and **when to take action** based on what it found.

#### The three core capabilities

1. **Reasoning**: breaks a goal into steps and works toward the conclusion step by step; decides what to do next based on the current situation.
2. **Tool use**: searches the web, queries a database, calls internal APIs, to find the answer or to **perform an action**.
3. **Memory**: remembers past conversations, user preferences and past decisions, so you don't have to repeat them.

#### Simple API call vs agent

| Simple API call | Agent |
|---|---|
| One prompt in, one response out | Orchestrates a whole conversation / multi-step task |
| No tools or memory of its own | Has tools and memory |
| Stateless: to make it stateful you build the state management yourself | State (conversation threads) is managed for you by the agent service |

#### LLM vs agent

- **LLM**: a statistical model trained on large amounts of text to **predict the next token** in a sequence. It understands and generates text.
- **Agent**: software that uses the LLM as its **"brain"** (reasoning engine) to reach the answer you want.
- An LLM **cannot act on its own**: it cannot search the web or query a database by itself.

---

### Corrections and nuances (from review)

> [!WARNING]
> **"multi-step tasks *with* the need of a human"**: this is the opposite of the point. Agents run multi-step tasks **without** a human driving each step. (A human may still be asked to *approve* risky actions; that's human-in-the-loop, which you built in Lab 8.)

> [!NOTE]
> **"Agents are inherently stateful, you don't worry about it"**: true *for a managed agent service* like Foundry Agent Service, which stores conversation threads for you. It isn't magic of "agents" in general: someone still stores the state, just not you. Also split memory into two kinds:
> - **Short-term**: the current conversation / thread.
> - **Long-term**: preferences and facts kept across conversations. This usually has to be set up explicitly (a memory store, a database, a search index).

> [!NOTE]
> **"With API calls you don't have tools"**: the model API *does* support **function/tool calling**, but the model only *asks* for a tool to be called. Your code (or the agent service) actually runs it and sends the result back. That's exactly the loop in this repo's `advisor_agent.py`: the model requests a tool, the code executes it locally, up to `MAX_TOOL_ROUNDS`.

> [!TIP]
> **"Predict the next word"**: say **token**, not word. Tokens are word pieces, and the exam (and pricing) talk in tokens.

---

### Gaps (fill after re-watching)

- None recorded for this part.

---

## Part 2 (10–20 min)

> 🔍 = a gap: something you missed on the first recall and added after re-watching.

### Recall (written from memory)

#### Tokens

- A **token** is how an LLM splits text. When it processes a request, the text is split into tokens.
- A token is a small chunk of text: 🔍 a **word, part of a word or a punctuation mark**. 🔍 In English a token is about **4 characters** on average.
- Tokens are what you **pay for** when using a model. The agent tells you how many tokens you used and what that costs.
- 🔍 Every model has a **token limit**: how many tokens it can process in one request.
- 🔍 A **long conversation can exceed the token limit.**

#### System instructions vs user messages

| System instructions | User messages |
|---|---|
| Written by whoever builds and runs the agent | Written by the user of the agent |
| Give the agent its **role and constraints** for every conversation | The user's question or request (the prompt) |
| 🔍 **Persistent**: included in **every** request | 🔍 **Change** with every request |
| 🔍 Not shown to the user | Visible to the user |

#### 🔍 Tool calling (whole topic missed)

- **Tool calling** is the capability to call an external source: an API, a database, anything else.
- A **tool definition** describes one external capability the agent can use.
- **How it works:** the model sends a special JSON request that basically says "I need to call function `x` with parameters `y`". The function is run and the result is sent back to the model (more on this later in the course).
- **Without** tool calling the AI can only **talk**. **With** tool calling it can trigger **real actions** in the world.

#### Memory

- 🔍 Memory is **stored information about the user**.
- **Short-term memory** is kept during a **single conversation**.
- **Long-term memory** is shared **between conversations**, e.g. user preferences (shipping address, Celsius not Fahrenheit).
- 🔍 **Without memory** you have to resend the user's entire context every time. **With memory** the agent stores and retrieves that context for you.

#### Microsoft Foundry

- Azure's platform for **creating and managing agents** in one convenient place. 🔍 It also **deploys AI models**.
- 🔍 It provides everything in one place: **model deployment, identity management, tracing and safety tools**.
- Building blocks:
  - 🔍 **Hub**: a resource container.
  - 🔍 **Project**: the agent's workspace.
  - 🔍 **Agent Service**: the **hosting** for agents (not the tool calling).
- 🔍 It provides a special **Entra ID identity for agents**, different from the identity of other Azure services.

#### 🔍 Foundry tracing (whole topic missed)

- A **trace** is a record of **every step** an agent took while reasoning: each LLM call, each tool call, each memory lookup.
- Tracing is a great **debugging** tool. For example, it shows a **reasoning loop**: when the agent started repeating the same action expecting a different result, and why.

---

### Corrections and nuances (from review)

> [!WARNING]
> **"Foundry used to be called Azure Services"**: no. The name history is **Azure AI Studio → Azure AI Foundry → Microsoft Foundry**. "Azure AI Services" is a *different* thing: the pre-built AI APIs (Vision, Language, Speech, Document Intelligence) that Foundry can *use*. Expect the exam to test this difference.

> [!WARNING]
> **"Foundry is an agent framework"**: it's a **platform** (where you deploy models and host, secure and monitor agents). An **agent framework** is a code library you build agents with, e.g. **Microsoft Agent Framework** (successor to Semantic Kernel and AutoGen). Platform = where it runs, framework = how you write it.

> [!NOTE]
> **Hub → Project:** the **hub** is the older ("classic") setup. The **current** Foundry setup is a **Foundry resource** with **projects** under it, and no hub. That is what your `infra/main.bicep` provisions. Learn both names, but know the hub-less one is current.

> [!NOTE]
> **"System instructions are hidden from the user"**: hidden from the UI, but **not secret**. A user can often trick the model into revealing them (prompt injection), so never put secrets in them. Also, because they're sent with **every** request, long system instructions cost tokens every time.

> [!NOTE]
> **Token limit = context window.** Everything counts towards it: system instructions, the whole conversation history, tool definitions and tool results, **plus** the model's output. When a conversation gets too long, it has to be trimmed or summarized.

> [!TIP]
> **Cost:** the API response reports token usage (input and output separately). **Output tokens cost more than input tokens.** Cost = tokens × the model's price per million tokens. Your `usage.py` records exactly this.

> [!TIP]
> **"The agent sends a JSON request"**: precisely, the **model** emits the tool call as JSON, and the **agent runtime or your code** runs the function. Same point as Part 1. A tool definition is a **name + description + JSON schema of the parameters**. The model picks tools by their **description**, so write it well.

> [!TIP]
> **Tracing** is built on **OpenTelemetry** and the traces land in **Application Insights**, as in your `telemetry.py`. Tracing *shows* where a loop happens; fixing it is up to you (better instructions, a cap on tool rounds like `MAX_TOOL_ROUNDS`).

---

### Gaps (what you missed: revise these first)

- **Whole topics missed:** tool calling, Foundry tracing.
- **Details missed:** what a token can be (~4 characters), token limits, system messages being persistent, Foundry's building blocks (hub, project, Agent Service), Entra ID identity for agents.

---

## Part 3 (20–30 min)

> 🔍 = a gap: something you missed on the first recall and added after re-watching.

### Recall (written from memory)

#### Microsoft Entra Agent ID

- **Before:** an agent took on the 🔍 **identity** (not "persona") of the user who created it.
- **Now:** with Entra Agent ID, every agent gets its **own identity**, with its own **roles (RBAC)**, access and safeguards.
- **Why it matters:** you control exactly what each agent can access, separately from any human.
- A **sponsor** is the **human responsible** for the agent.

#### Content filters

- Azure can filter **both the request (input) and the response (output)** of the agent, which adds safeguards in both directions.
- 🔍 It works by setting a **severity threshold**. Content at or above the threshold is blocked.
- 🔍 **Exam:** expect scenarios that ask you to **choose the right threshold**.

#### Red teaming

- **Red teaming** = deliberately attacking your own agent to find weaknesses **before a real attacker does**. For example, another agent sends it attack prompts.
- **Attacks it tests:**
  - **Jailbreak:** a prompt that makes the agent ignore its instructions. 🔍 It targets the **system message**.
  - **Prompt injection:** a harmful instruction hidden inside a normal user prompt or **inside a web page** the agent reads. 🔍 Example: hidden text telling the agent to send data to an external email address.

#### SDK vs REST API

| SDK | REST API |
|---|---|
| The most common way | The direct way |
| 🔍 **Wraps the REST calls** in prewritten code (Python, C#, …) | 🔍 Call the service with **plain HTTP requests** |
| Ready-made functions to connect to and call agents | You format the request and response yourself |
| Easier | More work, but more freedom and flexibility |

#### Summary of the video

- An **AI agent** enhances an LLM with **reasoning, memory and tool calling**.
- The course groups the content into **5 domains** 🔍:
  1. **Foundry management**: governance
  2. **Generative AI**: grounding
  3. **Orchestration**: multi-agent
  4. **Observability**: tracing
  5. **Enhancement**: multimodal
- **Next chapter:** a lab on Microsoft Foundry.

---

### Corrections and nuances (from review)

> [!WARNING]
> **Content filter thresholds work the opposite way from how people guess.** Each category (**hate, sexual, violence, self-harm**) has the severity levels **safe, low, medium, high**. Setting the filter to **low** blocks low, medium and high, so it is the **strictest**. Setting it to **high** blocks only high, so it is the **most permissive**. The default is **medium**. Exam scenario: "a children's app" → low; "a medical/security research tool that keeps getting blocked" → raise the threshold.

> [!WARNING]
> **"The 5 domains"**: those are the **course's** way of grouping content, **not** the official exam domains. The official AI-103 study guide (see `plans/ai-103-study-plan.md`) has: **Plan and manage (25–30%)**, **Generative AI and agents (30–35%)**, **Computer vision**, **Text analysis**, **Information extraction** (10–15% each). Score reports use the official ones, so learn those.

> [!NOTE]
> **Red teaming isn't only "another agent"**: it's any adversarial testing, done by humans or automated. Foundry's **AI Red Teaming Agent** (built on Microsoft's open-source **PyRIT**) is the automated version. Red teaming **finds** weaknesses; the **defence** for these attacks is **Prompt Shields**, part of the content filters.

> [!NOTE]
> **The two attack names the exam uses:**
> - **Jailbreak = direct attack (user prompt attack)**: the *user* types the attack.
> - **Indirect prompt injection = cross-prompt injection (XPIA)**: the attack is hidden in **content the agent reads** (a document, web page, email, tool result).
>
> Prompt Shields detects both. Indirect injection is the scarier one for agents, because they read external content and have tools to act on it (like the "send data to an email" example).

> [!NOTE]
> **Entra Agent ID, "before"**: agents ran under a **shared identity**, usually the project's **managed identity**, or acted **on behalf of** the calling user. With separate agent identities you can apply **least privilege** per agent, and audit and disable one agent without touching the others.

> [!TIP]
> **SDK vs REST**: the SDK also handles **authentication** (`DefaultAzureCredential`, as in your `foundry_client.py`), retries and serialization for you. Reach for REST when there's no SDK for your language or a preview feature isn't in the SDK yet.

---

### Gaps (what you missed: revise these first)

- **Details missed:** the word "identity" (not persona), how content filter thresholds work, jailbreak targets the system message, the data-exfiltration example of prompt injection, SDK = a wrapper around REST, the course's 5 domains.

---

## Self-test (answer out loud before reading the notes)

1. In one sentence, what makes an agent different from an LLM?
2. Name the three core capabilities of an agent.
3. Tool vs agent analogy: which one decides the steps?
4. When the model "calls a tool", who actually runs it?
5. Short-term vs long-term memory: what's the difference?
6. Why is a plain API call called stateless?
7. Roughly how long is a token in English, and what counts towards the token limit?
8. System instructions vs user messages: who writes each, and which is sent with every request?
9. What does a tool definition contain, and how does the model choose a tool?
10. Foundry vs Azure AI Services vs Microsoft Agent Framework: what is each?
11. What is a trace, and what problem does a reasoning loop show up as?
12. Why give each agent its own Entra identity, and who is the sponsor?
13. Content filter threshold set to **low** vs **high**: which blocks more?
14. Jailbreak vs indirect prompt injection: where does the attack come from, and what defends against both?
15. SDK vs REST API: how are they related, and when would you pick REST?
16. Name the five official AI-103 exam domains.
