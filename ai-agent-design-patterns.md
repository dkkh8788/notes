# 2-Pager Notes: AI Agent Design Patterns for Production

> **Source Video:** [AI Agents: The Most Valuable Skill You Can Learn in 2027 / How to Design AI Agents for Production (8 Patterns Explained)](https://www.youtube.com/watch?v=bGZ5mg6X9cU) by **Aish Reganti** (22:16)  
> **Target Repo:** `https://github.com/dkkh8788/notes.git`

## 1. Core Framework: The Agency-Control Trade-Off [00:01:26]
- **The goal is not maximum autonomy.** It is giving the AI *just enough* agency to do its job while keeping human controls proportional to the stakes [00:02:40].
- **Why:** An autonomous support agent issuing unapproved refunds or a health-insurance agent denying claims without oversight creates severe financial and compliance risk [00:02:01].
- **The 3-Tier Spectrum** [00:02:58]:
  1. **Workflows (High Control):** Developers define steps and branches in code; LLMs make judgments *inside* each step [00:03:54].
  2. **Autonomous Agents (Balanced):** The model runs an **Agent Loop**—choosing which tools to call and what to do next based on what it discovers [00:11:28].
  3. **Multi-Agent Systems (High Agency / Complexity):** Multiple specialized agents coordinate toward **one shared outcome** [00:03:15].

---

## 2. Category A: Workflow Patterns (Start Here) [00:03:35]
*Rule of thumb:* Always start with workflows when business processes, rules, or approvals can be mapped in advance. They are auditable, easy to test, and pinpoint failures cleanly [00:04:07].

### Pattern 1: Prompt Chaining [00:05:26]
- **How it works:** Breaks a large task into sequential LLM calls where output `N` becomes input `N+1`, with deterministic checks between stages [00:05:31].
- **Video example:** Generating a sales proposal—Call 1 extracts requirements from discovery notes, Call 2 matches approved offerings, Call 3 drafts the proposal [00:05:49].
- **Office example:** Post-meeting action tracker—Step 1 extracts decisions, Step 2 maps owners and deadlines against Jira/ADO ticket schema, Step 3 drafts the status email.
- **Use when:** Every request follows the same predictable, multi-stage pipeline.

### Pattern 2: Routing [00:06:18]
- **How it works:** An LLM classifies the incoming request; **application code** picks the branch to execute. Always include a fallback/human-escalation path for low-confidence classifications [00:06:24].
- **Video example:** Customer support triage classifying tickets into *billing*, *shipping*, or *returns*, each routed to its own predefined chain [00:06:47].
- **Office example:** Internal IT/DevOps Slack bot classifying requests as *access request*, *CI/CD failure*, *cloud quota bump*, or *unknown* (routes to on-call human).
- **Use when:** Different input categories require completely different downstream logic or tools.

### Pattern 3: Parallelization [00:07:09]
- **How it works:** Runs independent LLM calls concurrently (each with its own prompt/tools) and aggregates their results in a final step [00:07:16].
- **Video example:** Contract review—3 parallel calls check *financial terms*, *legal obligations*, and *compliance issues*, then merge into one summary [00:07:52].
- **Office example:** Job application screening (*resume*, *cover letter*, and *portfolio* scored independently before a final recommendation) [00:09:31], or PR review running *security scan*, *style check*, and *performance review* in parallel.
- **Use when:** Sub-tasks have no data dependency on each other and sequential execution hurts latency.

### Pattern 4: Evaluator-Optimizer Loop [00:08:25]
- **How it works:** Generator LLM produces output, Evaluator (LLM or deterministic check) scores it against explicit criteria, and the system retries with feedback until it passes or hits a **max-retry cap** (then escalates to human) [00:08:32].
- **Video example:** Drafting a research report, checking for unsupported claims, and revising until grounded [00:09:10].
- **Office example:** Drafting an external RFC/design doc—generator writes the doc; evaluator checks that security, rollback plan, and latency SLAs are explicitly addressed before pinging reviewers.
- **Use when:** Outputs must clear a strict quality/compliance bar and iterative refinement noticeably improves results.

---

## 3. Category B: Autonomous Agent Patterns [00:11:16]
*Powered by the **Agent Loop**:* Action -> Tool Result (added to working context) -> Model decides next step -> Repeat until stopping criteria [00:11:55]. Frameworks (e.g., LangGraph, OpenAI Agents SDK) manage the loop, while *you* still enforce permissions and stop limits [00:12:30].

### Pattern 5: ReAct (Reason and Act) [00:13:03]
- **How it works:** Model explicitly reasons about what to do next, invokes a tool/retrieval, observes the result, and repeats on the fly (from the 2022 Princeton/Google paper) [00:13:08].
- **Video example:** Investigating a production incident—checks logs, sees an error spike, inspects recent deployments, and follows the next clue dynamically [00:13:30].
- **Office example:** On-call debugging assistant chasing a flaky test or latency regression where you don't know which microservice or commit is responsible upfront.
- **Use when:** Short, exploratory tasks where the next step depends entirely on what the previous tool returned. *Limitation:* Can lose track of the goal on long multi-step tasks [00:13:42].

### Pattern 6: Plan and Execute [00:13:54]
- **How it works:** Agent creates an explicit step-by-step plan/to-do list up front, executes steps, and updates the plan as new findings arrive. Often combines with **ReAct** inside individual steps [00:14:00].
- **Video example:** Coding agents (like Claude Code / Codex) building a to-do list before tackling a large refactor [00:14:36].
- **Office example:** Migrating a service's config schema across 15 repositories—first generates a checklist (audit repos -> update templates -> run tests -> open PRs), tracking completion state across steps.
- **Use when:** Longer, dependency-heavy tasks where an agent needs an anchor so it doesn't forget steps or drift off-topic.

---

## 4. Category C: Multi-Agent Systems (Use Last) [00:15:03]
*Key distinction:* **Multiple agents != Multi-agent system.** Five unrelated agents working in silos are just multiple agents; a multi-agent system requires agents coordinating toward a **shared outcome** [00:15:14].

> **Golden rule:** Do *not* build a multi-agent system until you **empirically or operationally prove** a single agent fails (e.g., via evals or context limits) [00:16:24].

### Pattern 7: Hierarchical (Supervisor + Sub-Agents) [00:16:48]
- **How it works:** A supervisor/orchestrator delegates scoped sub-tasks to specialized sub-agents (each with isolated tools and context), then synthesizes their focused findings [00:16:53].
- **Video example:** A coding assistant spawning scoped sub-agents to research a codebase, review code, or investigate a bug—keeping the main agent's context clean [00:17:15].
- **Office example:** Executive quarterly brief builder—Supervisor delegates to *Telemetry Agent*, *Customer Escalations Agent*, and *Roadmap Status Agent*, then merges clean summaries without polluting one massive context window.
- **Use when:** You need context isolation, specialized tool permissions, or parallel exploration under a clear single owner.

### Pattern 8: Peer-to-Peer [00:17:59]
- **How it works:** Flat topology with no supervisor. Agents communicate directly, challenge each other, and iterate based on peer feedback [00:18:06].
- **Video example:** Global market expansion analysis—*Demand*, *Competition*, and *Regulations* agents debate findings across countries without a single controller [00:18:37].
- **Office example:** Architecture review debate simulation—*Security*, *Cost/FinOps*, and *SRE Reliability* agents critique a proposed design from conflicting viewpoints before presenting trade-offs to humans.
- **Use when:** Rarely in production [00:17:59]. Only for open-ended, exploratory problems where diverse perspectives and back-and-forth debate outweigh high token cost and debugging complexity [00:19:42].

---

## 5. Cheat Sheet: What to Use When [00:20:57]

| Situation / Requirement | Best Pattern |
|---|---|
| Steps are known & identical every time | **Prompt Chaining** |
| Different request types need different paths | **Routing** |
| Independent checks causing high latency | **Parallelization** |
| Output must pass a strict quality/compliance bar | **Evaluator-Optimizer** |
| Short investigation; next step depends on discovery | **ReAct** |
| Long task with multiple dependencies | **Plan & Execute** |
| Single agent hits context bloat or needs specialization | **Hierarchical Multi-Agent** |
| Open-ended debate across conflicting perspectives | **Peer-to-Peer** *(rare)* |
