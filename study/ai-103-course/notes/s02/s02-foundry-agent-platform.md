# S02: Microsoft Foundry – The Agent Development Platform

**Video:** theoretical lecture (Unit 2) · **Status:** ✅ done (2026-12-03)

> **Revise in 60 seconds:**
> - **Foundry** = one Azure platform for **four things: model deployment, agent hosting, identity/security, tracing/debugging**, so you don't stitch together Azure OpenAI, App Service, Cosmos DB and monitoring. **Azure AI Services** = a *different* family: pre-built single-call APIs (Vision, Language, Speech; no tools, memory or orchestration). It is **not** Foundry's old name: that was **Azure AI Studio → Azure AI Foundry → Microsoft Foundry**.
> - **Hierarchy:** subscription (billing) → hub (classic; now the Foundry resource) → project (workspace) → deployment (the running agent). Each level inherits security and policy from the one above.
> - **Agent Service** runs and scales deployed agents for you. **Model catalog** = models you deploy as the agent's brain; one per agent at a time.
> - **Auth:** keys are secrets (Key Vault, never in code, rotate them); **prefer keyless Entra ID** via `DefaultAzureCredential`.
> - **Three security concepts:** **agent identity blueprint** (reusable template for agent identities), **Conditional Access** (allow only under conditions), **access packages** (bundled, time-limited access). Plus the **sponsor**: the human accountable for an agent.

---

## Part 1 (Unit 2 introduction → Foundry Project URL)

> 🔍 = a gap: something you missed on the first recall and added after re-watching.

### Recall (written from memory)

#### 1. Unit 2 introduction

- In Unit 1 we defined **what an agent is**. In Unit 2 we define **what Foundry is**: the platform where you **build and run** agents.
- 🔍 (I forgot this whole section on the first recall.)

#### 2. Microsoft Foundry: introduction

- It is a **cloud platform** that lets you **manage and deploy models** and **create agents** that can access the deployed models.
- 🔍 It gives you **everything you need to create agents**: **model hosting, identity management, tracing and safety, and tool management**.

#### 3. Azure AI Services (the older approach: see the correction below)

- The older Microsoft AI offering, which was replaced because it lacked **multi-model orchestration, memory control** and other functionality that Foundry has by default.
- 🔍 Azure AI Services treated AI as a **single model call**. It lacked **tool-calling services**.

#### 4. Foundry platform (the slide)

- 🔍 (I mixed this up with the unit introduction on the first recall.)
- A **single Azure service** that provides **model deployment, agent hosting, security and debugging tools**.
- **Purpose:** it removes the need to **stitch together** everything an agent needs from separate Azure services. **One place** manages everything an agent runs on.
- What Foundry includes:
  - **Model catalog**: the LLMs etc. you can deploy.
  - **Agent Service**: the runtime environment.
  - **Foundry Tracing**: debugging.
  - **Entra ID**: identity.
- **Without it** you would have to combine Azure OpenAI, Cosmos DB, monitoring and App Service by hand. Foundry **packages them together**.

#### 5. Foundry Hub

- Inside an Azure subscription you can create a **Foundry hub** (or "resource") to **isolate your models and agents in one place**, for example per department or business domain.
- You define **roles, access and rules** on the hub once, and they are **shared with every project inside it**.
- 🔍 It is the **highest-level container**. It holds the **projects, the deployed models and the shared security settings/definitions**. Think of it as a **folder with everything related to your AI team's work**.
- 🔍 **Hub vs Azure subscription:** one subscription can have **multiple hubs**, each with its **own security policy, regional placement and access rules**.
- 🔍 **When to create one:** **per team or per business domain**.

#### 6. Foundry Project

- Inside a hub you can have **one or more projects**, where you deploy models and create agents.
- 🔍 It is the **workspace where you build, deploy and access multiple agents**.
- 🔍 A project contains: the **project definition, agent code, system message, tool definitions, memory configuration and trace logs**.
- 🔍 It **inherits the security policy from the hub** but can have its **own separate configuration**.

#### 7. Foundry Service (Agent Service)

- 🔍 *First recall (wrong):* "the management system that gives you the option to deploy models".
- 🔍 It is the **place where deployed agents actually run** and answer prompts.
- 🔍 It is a **managed hosting environment**: you deploy the code there and Azure **runs it, scales it and monitors its health**.
- 🔍 **Development vs deployment:** you **develop** an agent; when it is ready you **deploy** it to the service, and the deployed version **serves live users**.
- 🔍 **Scaling is built in:** when more users prompt the agent, it gets more compute. **You don't manage this.**

#### 8. Foundry Model Catalog

- The catalog of all the models Foundry provides. It has **Microsoft, OpenAI, Claude and other models**, including Chinese models.
- When you **deploy** a model you get **your own copy** of it. For example, deploying GPT does not give you a shared hub with OpenAI: the information you send stays **inside your deployment** and does not leave it. There are exceptions, but deployment usually gives you that **isolation**.
- 🔍 It is a list of **pre-trained AI models** that you deploy and use as the **brain (reasoning engine)** of your agent.
- 🔍 An agent can only use a **deployed** model, and **one at a time**, but you can **swap** it between sessions.

#### 9. Foundry Project URL (endpoint)

- The **unique resource location** you get when you deploy a model.
- 🔍 Example (from the slide): `https://your-project.foundry.azure.com/agent`
- 🔍 **Why it matters:** you send prompts to this endpoint. **Without it your code has no way to reach the deployed models.**
- 🔍 Each endpoint has a **key** (a secret password) that lets you reach the endpoint in isolation.

---

### Corrections and nuances (from review)

> [!WARNING]
> **"Azure AI Services = the old AI studio that was retired"**: no, mixing up two things (same trap as in S01). The studio's name history is **Azure AI Studio → Azure AI Foundry → Microsoft Foundry**. **Azure AI Services** is not a studio: it is the family of **pre-built AI APIs** (Vision, Language, Speech, Document Intelligence). Those APIs are still alive, and Foundry can use them as tools. The lecture's point, "one model call, no orchestration, tools or memory", is about **what kind of product it is**, not about it being retired. (Microsoft has been renaming this family "Foundry Tools", so you may see both names.)

> [!WARNING]
> **Hub: the lecture teaches the classic setup, the current one has no hub.** The current Foundry setup is a **Foundry resource** with **projects** under it. The resource now plays the hub's role (shared models, connections, access control). Your `infra/main.bicep` provisions this hub-less shape. Learn the hub vocabulary for the exam, but know the hub-less one is current (same note as S01).

> [!NOTE]
> **Hub holds "agents, projects, models"**: precisely, the hub holds **projects, shared connections and shared security**. **Agents live in projects**, not directly in the hub. Containment, outermost to innermost:
>
> | Level | What it is | What it holds |
> |---|---|---|
> | **Azure subscription** | Billing and top-level scope | One or more hubs |
> | **Hub** (or Foundry resource) | Shared container | Projects, shared models/connections, shared security policy, region |
> | **Project** | The workspace | Agents (instructions, tools, memory config), traces; inherits hub security |
> | **Agent Service** | The runtime | Where the agent **runs** for live users |

> [!NOTE]
> **"Deploying GPT gives you a copy"**: a good mental model, but be precise. What you get is **your own deployment (endpoint) of the model inside your own Azure resource**, not a downloadable copy. Your prompts and outputs are **not shared with OpenAI** and are **not used to train the models**. The "exceptions" are mostly **partner / third-party models** (e.g. Claude, DeepSeek): the provider may process the data under **its own terms**, so check each model's data terms before using it with sensitive data.

> [!NOTE]
> **Foundry Service vs model deployment are two different things.** Model hosting = the **model deployment** (your endpoint on the model, with its quota). The **Agent Service** = hosting of the **agent** that calls that model. Scaling of the agent runtime is managed for you, but **model quota (tokens per minute) is not unlimited**: a 429 means you hit it. That is why this repo has `resilience.py` (retry with backoff, then fail over to a fallback deployment).

> [!NOTE]
> **"One model at a time, swap between sessions"**: an agent is configured with **one model deployment**, and you can change it. An application with **several agents** (multi-agent, later in the course) can use a **different model per agent**. In this repo, `model_router.py` maps each task (categorize, advise) to its own deployment.

> [!WARNING]
> **"Each endpoint has a key"**: keys exist, but the exam and this repo prefer **keyless auth with Microsoft Entra ID** (`DefaultAzureCredential` plus RBAC roles). Keys are shared secrets: they can leak and cannot say *who* called. Use keys only for quick tests, never in code or git.

> [!TIP]
> **Project URL**: the real format is `https://<resource-name>.services.ai.azure.com/api/projects/<project-name>`. It is the endpoint of the **project**, and you pick the **model by deployment name** in the request, not by a separate URL per model. (Your `.env` holds it as `FOUNDRY_*` values. Note from this repo: the project-scoped endpoint does **not** serve `/embeddings`, so `foundry_client.py` builds a separate embeddings client.)

> [!TIP]
> **Two slides, two lists: don't merge them.**
>
> | Slide | The list |
> |---|---|
> | **Foundry platform** (point 4, the "four things" answer) | model deployment, agent hosting, identity/security, tracing/debugging |
> | **Introduction** (point 2, "what you need to create agents") | model hosting, identity management, tracing and safety, tool management |
>
> The difference: the platform slide has **agent hosting**, the introduction has **tool management** and names **safety**.

> [!TIP]
> **Wording:** "claude platform" → **cloud** platform. "Foundry Service" in the slides = **Foundry Agent Service**. Use the full name in the exam so you don't mix it up with the model deployment.

---

### Gaps (what you missed: revise these first)

- **Whole sections missed:** the Unit 2 introduction (Unit 1 = what an agent is, Unit 2 = what Foundry is).
- **Details missed:** the introduction slide's list (model hosting, identity, tracing and safety, tool management), Azure AI Services being a single model call without tool calling, hub = highest-level container (subscription vs hub, per team or domain), what a project contains and that it inherits hub security, **the Agent Service is where agents run** (not where models are deployed) and scales automatically, the catalog models are pre-trained "brains", one model at a time per agent, the endpoint needs a key.
- **Mixed up:** the Foundry platform slide and the unit introduction.

---

## Part 2 (Azure security in Foundry, end of the lecture)

> 🔍 = a gap: something you missed on the first recall and added after re-watching.

### Recall (written from memory)

#### 1. API keys

- An **API key** is a **secret password** that protects the endpoint from being reached from outside.
- Keep it in an **environment variable** or in a **secure vault** (Azure Key Vault). **Never in your code, never in a shared space.**
- 🔍 If you use keys, **rotate them periodically** (**key rotation**): swap the old key for a new one on a schedule.

#### 2. The four levels of hierarchy

1. **Azure subscription**
2. **Hub** (old name; now the Foundry **resource**)
3. **Foundry project**
4. **Deployment**

- Each level has its own configuration, and **policies are shared down from the levels above**.
- 🔍 The **subscription is the billing account**.
- 🔍 Level 4 is the **Agent Service deployment**: the **running instance of your agent**.

#### 3. 🔍 Agent identity blueprint (whole section missed)

- A way to define **security policy as code** and share it easily with agents.
- It is the **permission template**, **not the identity itself**.
- You **create it once and apply it later**. It is a **reusable configuration** that can change via **parameters**.

#### 4. Conditional Access

- Gives access **only if conditions are met**: for example the user is **logged in**, or the agent is called **during working hours**.
- A powerful way to **constrain access under specific conditions**.

#### 5. Access packages

- You **bundle different accesses** and hand them out **as one package**.
- You can set **limits**: for example **24 hours** for specific sensitive data, or only for specific requests.

#### 6. Sponsor

- The sponsor must **always be reachable and respond** if the agent can't do the job or does something harmful.
- When the sponsor **leaves the company**, the agent that acted under them **stops until a new sponsor is assigned**.

#### 7. Code: accessing the endpoint

- A full **code walkthrough section comes later** in the course.
- Key point: **`DefaultAzureCredential`**, the preferred **Entra ID keyless** credential. With one line of code you can **swap credentials**, because it supports them all.
- The lecture described Entra ID **as an identity only**. It didn't mention that it is **also a keyless way to authenticate**, and the **method Microsoft recommends**.

#### 8. Summary

- The video recapped everything from the Foundry platform to security, hubs and the hierarchy. The lecturer **still said "hub"**, not the new "resource".
- The **three security concepts:** **agent identity blueprint**, **Conditional Access**, **access packages**.

---

### Corrections and nuances (from review)

> [!NOTE]
> **API keys don't just "block the outside world"**: a key only proves "whoever holds this string". It can't tell *who* called, can't be limited to certain actions, and works from anywhere if leaked. Foundry gives you **two keys** so you can **rotate without downtime**: switch the app to key 2, regenerate key 1, and so on. Store them in **Key Vault**, and better still use **keyless Entra ID** (point 7) so there's nothing to leak.

> [!WARNING]
> **"Deployment" means two things in Foundry.** In this lecture, level 4 is the **agent deployment** (the running agent). Everywhere else (portal, SDK, `FOUNDRY_*` env vars) a **deployment** usually means a **model deployment** (e.g. `gpt-4o` under a name you chose). Read the context, and check which one a question means.

> [!NOTE]
> **Inheritance flows downward**: access roles (RBAC) and Azure Policy set at the subscription apply to everything beneath it. A lower level can add **stricter** rules but shouldn't be relied on to loosen what's set above. This is why you assign roles at the narrowest level that works (least privilege), usually the project.

> [!WARNING]
> **Blueprint = template, but a *template for identities*.** Your key point is right: the blueprint is **not** the identity. In Entra Agent ID, the **agent identity blueprint** defines the shared setup (credentials, permissions, ownership) and **each agent identity is created from it**, so every agent still gets **its own identity** (S01). The benefit: set it once, create many agents consistently. "Security policy as code" is the lecture's framing; think of it as a **reusable security baseline**. Don't confuse it with **Bicep**, which provisions *resources*.

> [!NOTE]
> **Conditional Access is an Entra feature**: an **if-then rule** ("if these signals, then allow / block / require MFA"). Typical signals are **who** (user or group), **where** (location / IP), **which device** (compliant?), **which app** and **sign-in risk**. The lecture's "working hours" is an *example of the idea*; don't assume time of day is a built-in signal. For the exam, remember: **Conditional Access = allow only under conditions.**

> [!NOTE]
> **Access packages (Entra ID Governance, entitlement management)** bundle roles and resources so people or agents can **request** them. The packages can be **time-limited** (expire automatically), need an **approval**, and get **access reviews**. Exam shape: "grant temporary access to sensitive data that expires, with approval" → **access package**.
>
> | Concept | Question it answers |
> |---|---|
> | **Agent identity blueprint** | *What* does this kind of agent look like and what can it do? (template) |
> | **Conditional Access** | *Under which conditions* is access allowed? |
> | **Access package** | *What bundle of access, for how long, approved by whom?* |

> [!NOTE]
> **Sponsor vs owner**: the **sponsor** is the human **accountable** for the agent (business responsibility, approves access, decides its lifecycle, gets called when it misbehaves). An **owner** manages the **technical** configuration. The agent is tied to its sponsor so it can't become an **orphan** nobody is responsible for. That's why it stops when the sponsor leaves, until a new one is assigned.

> [!WARNING]
> **`DefaultAzureCredential` doesn't "support them all"**: it tries a **fixed chain** of credentials in order (environment variables, workload identity, managed identity, then developer tools like Azure CLI and VS Code) and uses the **first that works**. That is why the *same line* works on your laptop (Azure CLI login) and in Azure (managed identity), with no code change. In production, prefer a **specific credential** (e.g. managed identity) over the whole chain: it's more predictable and faster to debug. Keyless still needs a **role assignment** for the identity (e.g. an *Azure AI User*-type role on the project); no role means a 401/403 error even though the credential works.

> [!TIP]
> **You already noticed the real point**: Entra ID is both **the identity** and **the keyless way to authenticate**, and keyless is the **recommended** way. Exam shape: "avoid secrets in code" → **managed identity / Entra ID + RBAC**, not "store the key in an environment variable". This repo does exactly that in `foundry_client.py`.

> [!TIP]
> **Hub vs resource, one last time**: the lecture says "hub", and the exam may too. Learn **both**: hub = classic, **Foundry resource** = current (your Bicep).

---

### Gaps (what you missed: revise these first)

- **Whole section missed:** the agent identity blueprint.
- **Details missed:** key rotation, the subscription is the billing account, level 4 = the agent's running deployment.

---

## Self-test (answer out loud before reading the notes)

1. Unit 1 vs Unit 2: what does each define?
2. Foundry platform slide: name what Foundry provides in one place (four things), and what you would otherwise stitch together.
3. Why did Azure AI Services fall short for agents? And what is it really (not a studio)?
4. Subscription → hub → project: what does each hold, and what does a project inherit from its hub?
5. When would you create a separate hub?
6. What does a project contain?
7. Foundry Agent Service vs a model deployment: which one *runs the agent* and which one *hosts the model*? Who handles scaling?
8. What does "deploy a model" give you, and what happens to the data you send?
9. How many models can one agent use at a time? Can you swap it?
10. What is the project URL for, and why is Entra ID auth better than a key?
11. Where do API keys belong, and what is key rotation?
12. Name the four hierarchy levels. What does level 4 mean in this lecture, and what else can "deployment" mean?
13. Agent identity blueprint: is it the identity or the template? Why does it help?
14. Conditional Access vs access package: which one answers "under which conditions" and which one "what bundle, for how long"?
15. Who is the sponsor, and what happens to the agent when they leave?
16. What does `DefaultAzureCredential` do, and what must you still set up for keyless auth to work?
17. Name the three security concepts from the summary.
