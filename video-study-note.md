# AI Fundamentals: Expanded & Fact-Checked Study Notes

**Source Lecture:** *AI was HARD Until I Learned these Fundamentals | AI System Design Course #1*  
**Instructors:** Aish Reganti and co-founder Kiriti (drawing on 10+ years of experience at AWS, Google, and OpenAI)  
**Video Link:** https://www.youtube.com/watch?v=q3MnMQ8ttLY  
**Course Portal:** https://education.levelup-labs.ai/bootcamp

![Overview of the five ascending eras across 70 years of AI](external/webpage_cOwso0.png)

*Figure 1: The five stages covered in the lecture, progressing from early rule-based systems to modern agentic workflows wrapped in a software harness.*

---

## Page 1 — Foundations, the 70-Year Map, and Era 1 (Rule-Based Systems)

### Why Foundations Come First

Many learners jump straight into modern tooling—AI agents, Retrieval-Augmented Generation (RAG), Model Context Protocol (MCP), and multi-agent systems—without learning the underlying pillars first. Like building a 20-floor house with expensive interiors and no structural columns, the mental model cracks as soon as a new term appears. Studying how each era solved the limits of the one before it turns a fire hose of buzzwords into one connected system.

### The Nested AI Funnel

The lecture frames 70 years of Artificial Intelligence as a narrowing funnel in which each newer wave builds directly on earlier concepts. Parameters, weights, training, and inference still run inside modern models. **Agentic AI** sits outside the foundation-model stack because it is an application-layer orchestration pattern rather than a new model architecture.

```text
+-------------------------------------------------------------------+
| 1. Artificial Intelligence (coined 1956) — Rule-Based Systems     |
|   +-----------------------------------------------------------+   |
|   | 2. Machine Learning (1990s–2010s) — Learn from data       |   |
|   |   +---------------------------------------------------+   |   |
|   |   | 3. Neural Networks & Deep Learning (2012–2018+)   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   |   | 4. Generative AI — LLMs & Multimodal      |   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   +---------------------------------------------------+   |   |
|   +-----------------------------------------------------------+   |
+-------------------------------------------------------------------+
         || wrapped at the application layer by ||
         vv                                     vv
+-------------------------------------------------------------------+
| 5. Agentic AI = Generative Model + Harness (Tools, Memory, Loop)  |
+-------------------------------------------------------------------+
```

### Running Case Study: Airline Customer Support

To keep every concept concrete, the lecture tracks one customer message—*"My flight AI42 was cancelled, what are my options?"*—across four human support steps:

1. **Read the incoming message** to understand what the traveler needs.
2. **Route the ticket** to the right department (refunds, rebooking, or baggage).
3. **Write a natural-language reply** explaining available options.
4. **Execute backend actions**, such as issuing a refund or updating database records.

### Era 1 — Rule-Based Systems

The term **Artificial Intelligence** was coined for the **1956 Dartmouth Summer Research Project on Artificial Intelligence** (proposed in 1955 by John McCarthy, Marvin Minsky, Nathaniel Rochester, and Claude Shannon). Their proposal worked from the conjecture that every aspect of learning or any other feature of intelligence can in principle be described precisely enough for a machine to simulate it. As computers gained wider adoption in the 1970s and 1980s, practical AI systems relied on explicit rules written directly in code.

```text
Customer Message ---> [ Keyword / If-Else Rules ] ---> Department Queue
  "refund"                                         ---> Refunds Team
  "Can I move my flight to Friday?"                ---> Rebooking Team
  "My bag never arrived in Boston."                ---> Baggage Team
```

- **Scope automated:** Narrow routing (Steps 1 and 2) using keyword or condition matching.
- **Core limitation:** Every new phrasing, typo, or edge case requires an engineer to edit and redeploy rules manually.

> **Fact Check & Clarification (Era 1):** Accurate overall. Two helpful refinements for precision: (1) symbolic AI in the 1970s–1980s also included **expert systems** with inference engines (if-then rule chaining over a knowledge base), not just keyword matching; and (2) Arthur Samuel coined the term **machine learning** in **1959**, so ML research began decades before its commercial surge in the 1990s–2010s.

---

## Page 2 — Era 2: Machine Learning

Instead of hand-coding rules, **Machine Learning (ML)** feeds historical inputs paired with known labels (such as *refunds* or *rebooking*) into an algorithm that learns statistical patterns from data. This wave expanded rapidly in the 1990s and 2000s and remained the dominant industry approach through the 2010s.

### Core Vocabulary

- **Model:** A saved file containing learned numbers (rather than human-readable `if/else` code) plus an architecture definition that runs math on new inputs.
- **Parameters:** The internal numeric values the model updates during training (for example, weights and bias terms).
- **Features:** Specific measurable signals extracted from the input—such as whether `"cancelled"` or `"refund"` appears, or whether exclamation marks appear in *"my flight was cancelled and nobody told me it's unbelievable i paid $420 what are my options"*.
- **Feature engineering:** The manual work of selecting, cleaning, and constructing informative input features before training.
- **Weight:** A learned parameter controlling how strongly a given feature pushes the prediction up or down (for example, weighting `"cancelled"` and `"refund"` higher than exclamation marks).

### Training vs. Inference (Grandma's Recipe Analogy)

```text
TRAINING (parameters change)
  [Example Input] ---> [Model] ---> [Prediction]
                          ^              |
                  adjust parameters   compare
                          |              v
                       [Error] <--- [True Label]

INFERENCE (parameters frozen)
  [New Unseen Input] ---> [Trained Model] ---> [Prediction]
```

- **Training** repeats three steps: predict an output on a training example, measure error against the true label (via a loss function), and adjust parameters to reduce that error. In the lecture's analogy, the recipe card is the model; you cook the dish, Grandma tastes it and gives feedback, and you revise the recipe card until it matches.
- **Inference** runs the trained model on unseen production data with parameters frozen—serving the finished dish to guests who cannot tell you whether it matches Grandma's secret recipe.

### Classic Traditional ML Algorithms

- **Linear regression:** Predicts a continuous number using a weighted sum of features plus a bias term: `y = w1*x1 + w2*x2 + ... + b`.
- **Logistic regression:** Computes a weighted sum of features, then passes it through a sigmoid function (for binary outcomes) or softmax function (for multi-class outcomes) to produce probabilities between 0 and 1.
- **Decision trees:** Splits data step by step along feature thresholds (for example, `contains("refund") == true`) into leaf predictions.

> **Fact Check & Clarification (Era 2):** Accurate conceptually, with three exact technical refinements:
> 1. **Linear regression vs. classification:** Linear regression predicts continuous numbers (like delay minutes or ticket price), whereas **logistic regression** is used for classification (like routing to refunds vs. rebooking).
> 2. **Weights vs. parameters:** Every weight is a parameter, but not every parameter is a feature weight—models also learn **bias (intercept) terms** (and decision trees learn split thresholds and leaf values rather than feature weights).
> 3. **Supervised vs. unsupervised/RL:** The lecture's input-plus-label loop specifically describes **supervised learning**; ML also includes unsupervised learning (clustering without labels) and reinforcement learning (learning from reward signals).

---

## Page 3 — Era 3 (Neural Networks & Deep Learning) & Era 4 (Generative AI)

### Era 3 — Neural Networks & Deep Learning

A **neural network** is a family of ML models loosely inspired by connected neurons in the brain. Although early artificial neuron ideas appeared in the 1940s–1950s, neural networks surged starting in 2012 and powered the deep learning wave around 2017–2018.

```text
Inputs (x1, x2, x3) ---> [ w1*x1 + w2*x2 + w3*x3 + b -> activation ] ---> Output
   3 connection weights (+ 1 optional bias term = 4 total parameters)
```

- **Artificial neuron:** Multiplies numeric inputs by weights, adds them together (plus a bias term), and applies a nonlinear **activation function** to decide how strongly to fire.
- **Layers and depth:** A **layer** groups neurons reading the same input vector and passing outputs to the next layer; stacking multiple hidden layers makes the network **deep**.
- **Parameter scale:** OpenAI's **GPT-2** (released in 2019) has **1.5 billion** parameters at its largest size, and **GPT-3** (2020) has **175 billion** parameters across 96 layers (trained on 300 billion tokens). Newer frontier GPT-family models are widely reported to be larger, though exact parameter counts are not publicly disclosed by OpenAI.
- **Workflow shift:** Deep learning greatly reduced hand-crafted feature engineering on raw text, audio, and images by learning hierarchical internal representations directly from data.

#### Major Neural Network Architectures

- **Fully connected (dense) networks:** Every neuron connects to every neuron in the next layer.
- **Convolutional Neural Networks (CNNs):** Widely used for vision; each neuron attends to a small local patch and shares filter weights across spatial positions.
- **Recurrent Neural Networks (RNNs):** Process sequences one step at a time, passing a hidden state from step `t - 1` into step `t`.
- **Transformers:** Introduced by Vaswani et al. (2017) in *Attention Is All You Need*, replacing recurrence and convolutions with multi-head self-attention so tokens can be processed in parallel during training.

> **Fact Check & Clarification (Era 3):** Three subtle points to sharpen so your mental model stays exact:
> 1. **Toy neuron parameter count:** The lecture says 3 inputs = 3 parameters. That counts only the 3 input weights (`w1, w2, w3`); standard neurons also include **1 bias parameter (`b`)**, giving **4 parameters** total.
> 2. **Transformer attention direction (important!):** The lecture loosely describes a Transformer as connecting *"every input to everything after it."* In reality, direction depends on the variant: **encoder** self-attention attends in **both directions** (past and future tokens), while **decoder-only LLMs** (like GPT) apply a **causal mask** so each token attends only to **itself and earlier tokens**—never future tokens (otherwise it would cheat during next-token training).
> 3. **Feature engineering:** Deep learning automated most raw-signal feature extraction (pixels, waveforms, word patterns), though tabular business problems still benefit from domain feature engineering (ratios, rolling windows, calendar flags).

### Era 4 — Generative AI

Earlier classification models pick one label from a small fixed set (refunds, rebooking, or baggage). **Generative AI** language models still predict a probability distribution, except the candidate set is the model's entire **token vocabulary** (for example, 50,257 tokens in GPT-2 and GPT-3), generating output **token by token** (subwords, words, or punctuation pieces).

- **LLMs** generate text tokens; **multimodal models** process and/or generate across text, images, audio, and video.
- **Prompt vs. Context:** The **prompt** is the user's direct input (a subset), while **context** is the full payload supplied to the model call—system instructions, conversation history, retrieved documents, tool definitions, customer profile data, and booking metadata.

```text
+---------------------- CONTEXT (sent to model) ----------------------+
| System instructions + tool schemas + history + booking metadata     |
|   +-------------------- PROMPT (user input) --------------------+   |
|   | "My flight AI42 was cancelled, what are my options?"        |   |
|   +-------------------------------------------------------------+   |
+---------------------------------------------------------------------+
```

> **Fact Check & Clarification (Era 4):** Accurate on prompt vs. context. One precision fix: modern LLMs predict **tokens** (subword units), not strictly whole English words. Also, during inference, parameters stay frozen even when a model adapts to examples placed inside the prompt (known as **in-context learning**).

---

## Page 4 — Era 5: Agentic AI, Evolution Matrix, Summary & Key Takeaways

### Era 5 — Agentic AI

Unlike earlier waves, **Agentic AI** is not a new foundation-model architecture—it is an application-layer design built around generative models. It follows **`Agent = Model + Harness`**, wrapping a model inside software that supplies instructions, memory, tool definitions, execution code, and a control loop so the system can pursue a goal across multiple steps until a stopping condition is met.

```text
Customer Goal ---> [ Harness: Instructions + Memory + Code ]
                          |                    ^
                          v                    |
                  [ Generative Model ] ---> [ Tool Calls ]
                          |
                          v (loop until goal met or max steps hit)
               Lookup booking -> Confirm -> Issue refund
```

In the airline workflow, an agent looks up flight `AI42`, replies with rebooking or refund options, asks the customer to confirm, invokes the refund API tool, and confirms completion—covering all four support steps end to end.

> **Fact Check & Clarification (Era 5):** Sound engineering framing. Note one important distinction: the model itself does not execute database writes or API calls directly—it emits a structured tool-call request, and the **harness** validates permissions, executes the code, returns the tool output as new context, and enforces guardrails (idempotency keys so retries cannot double-refund, confirmation gates for irreversible writes, and maximum step limits).

### Cross-Era Comparison Matrix

| Era | Period | Core Mechanism | Human Engineering Focus | Support Steps Automated |
| :--- | :--- | :--- | :--- | :--- |
| **Rule-Based AI** | 1956 origin; 1970s–1980s | Explicit rules and expert-system logic | Hand-written rules | Routing only (Steps 1–2) |
| **Machine Learning** | 1959 coined; 1990s–2010s wave | Learned weights/biases or splits on data | Feature engineering & labeling | Intent classification & routing |
| **Neural Nets / Deep Learning** | 2012–2018+ surge | Stacked layers of artificial neurons | Architecture & data curation | Richer classification & perception |
| **Generative AI** | LLM / multimodal wave | Next-token probability prediction | Prompt & context engineering | Drafting replies (adds Step 3) |
| **Agentic AI** | Current wave | Generative model + software harness loop | Harness, tools, evals & safety gates | End-to-end workflow + actions (Steps 1–4) |

### Summary

Over 70 years, AI moved from explicit rules written in code, to statistical models trained on hand-built features, to deep multi-layer networks that learn internal representations automatically, to generative models predicting token by token across large vocabularies, and finally to agents pairing generative models with tools, memory, and bounded loops to complete real workflows. The next lecture builds directly on this foundation by unpacking tokens, Transformers, context windows, and open-weight versus closed-source models.

### Key Takeaways

1. **Concepts stack rather than vanish:** Parameters, weights, biases, training, and inference still govern LLMs and agents.
2. **Training updates parameters; inference freezes them:** Keep optimization pipelines strictly separate from serving paths.
3. **Know the exact Transformer direction:** Decoder-only LLMs use causal masking to attend to current and *prior* tokens—never future tokens.
4. **Generative AI predicts tokens, not just whole words:** Sampling from a vocabulary distribution turns classification machinery into text generation.
5. **Prompt is a subset of context:** Production quality depends on everything the application supplies around the user's message.
6. **Agent reliability lives in the harness:** `Agent = Model + Harness` delegates tool execution, retries, permissions, and loop limits to deterministic code.
