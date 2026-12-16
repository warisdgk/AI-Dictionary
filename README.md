<div align="center">
  <img src="./illustrations/dictionary-icon.gif" alt="Logo" width="100" />
  <h1>Illustrative AI-Dictionary</h1>
  <p>A place that holds all the new sparkling and shiny <b>AI-related<b> terms & Concepts.<br>
  This is not an exhaustive list of all the terms, but rather the ones I found useful during my learning journey.<br><br>
  <i>Note: The terms are intentionally not arranged alphabetically. Instead, they are organized from basic to advanced concepts that are easy to follow.</i></p>
</div>

<br><br><br>

## LLM (Large Language Model)

<img align="right" src="./illustrations/llm.gif" alt="LLM" width="500" />

> LLM stands for Large Language Model. It is a type of Artificial Intelligence (AI) designed to understand, process, and generate human language.

In simple terms, an LLM is an AI system trained on enormous amounts of text and other language data so it can communicate with people, answer questions, write content, summarize information, and even generate computer code.

<ins>MindMap:</ins>

`Large` -> It is trained on huge amounts of data and typically contains billions of parameters (internal numerical values).<br>
`Language` -> It works with human language, such as English, Urdu, Arabic, etc.<br>
`Model` -> It is a mathematical system that learns patterns from data and uses them to produce predictions and responses.

<ins>Examples:</ins> <br>
`GPT` by OpenAI, `Gemini` by Google, `Claude` by Anthropic, `Llama` by Meta and `DeepSeek` by DeepSeek.

## Token

<img align="right" src="./illustrations/llm-tokens.gif" alt="LLM Tokens" width="500" />

> A token is a small unit of information processed by an LLM.

When we provide text as input, the LLM first breaks it down into smaller units called tokens. These tokens can represent whole words, parts of words, or even individual characters. Each token is then assigned a numerical representation that the model can process mathematically.

Using these numerical representations, the LLM identifies relationships and patterns in the input text and relates them to patterns it learned during training on large datasets. Based on these learned patterns and the context of the input, the model predicts the most likely next token, repeating this process to generate a coherent sequence of text.

A token can be: 
- A complete word: `apple`
- Part of a word: `un` + `believable`
- Punctuation: `?`, `!`, `,`
- A `number` or part of a number
- `Spaces` or combinations of characters

>[!NOTE]
>It is important to understand that a token is a unit of processing, not a unit of knowledge or understanding.
Tokens help the model process and generate language, but they do not represent knowledge or meaning on their own.

## Context window

<img align="right" src="./illustrations/context-window.gif" alt="LLM Tokens" width="500" />

> The maximum amount of information (measured in tokens) an AI model can read, hold in working memory, and reference at one time while generating a response.

Imagine you're talking to someone, but they have a very specific kind of memory. They can only remember the last X minutes of a conversation. Everything before that? Gone. Forgotten.

That's a context window.

It's the total amount of text measured in tokens that an AI model can see and consider at one time. This includes everything: your instructions, the conversation history, any documents you've shared, and the model's own replies.

>[!NOTE]
>Most AI Agents now normally can process tokens up to +1 Million

&nbsp;

## Temperature

<img align="right" src="./illustrations/temperature.gif" alt="LLM Temperature" width="500" />

> LLM Setting that decides how random or predictable the output of an LLM will be. You can call it a creative control knob for a particular LLM.

Low temperature (closer to 0) = the AI plays it safe.
High temperature (closer to 1 or beyond) = the AI takes risks.

<ins>Example:</ins> <br>
Ask an AI to "complete the sentence: The cat sat on the…"

At low temperature, it almost always says "mat" or "floor." Predictable. Safe.
At high temperature, it might say "philosophical dilemma" or "crumbling empire of Tuesday."

>[!IMPORTANT]
>If you're using AI for factual tasks such as summarizing, coding, extracting information, you want low temperature. The AI should be precise, not creative.
>If you're using AI for creative tasks such as writing fiction, brainstorming, generating marketing copy, increase the temperature. You want the unexpected.


## Hallucination

<img align="right" src="./illustrations/hallucination.gif" alt="LLM Hallucination" width="500" />

> When an Artificial Intelligence (AI) system gives information that sounds correct and confident but is actually false, inaccurate, or made up. This phenomenon is called Hallucination.

In simple words, AI hallucination means AI makes up an answer instead of providing the correct information.

AI language models are not databases. They don't look up facts. They predict the next most likely token based on patterns they learned during training. They're autocomplete on a massive scale.

So when an AI doesn't know something, it doesn't say "I don't know." It generates what sounds like a correct answer because that's literally what it was trained to do.

<ins>Example:</ins><br>
You ask an AI about a book. It gives you a title, an author, a year, a plot summary all made up. The book doesn't exist. But the AI states it as if it's reading from Wikipedia.

>[!TIP]
> Retrieval-Augmented Generation (RAG) is one of the ways you can control Model Hallucination.

## RAG (Retrieval-Augmented Generation)

<img align="right" src="./illustrations/rag.gif" alt="RAG" width="500" />

> It is an AI technique that allows an AI model to retrieve information from external documents, databases, or knowledge sources as a context before generating an >answer.

RAG = AI + Your Data + Smart Search

Instead of relying only on what the AI learned during training, RAG allows it to search relevant information and use that information to answer your questions.

 <ins>RAG Related Terms</ins>
 
`Knowledge Base:` -> This is where the external information is stored. Examples: PDFs, Databases, Research Papers or Pilicy Documents.<br>
`Chunking` -> Large documents are divided into smaller pieces called chunks.<br>
`Embeddings` -> Embeddings convert text into numerical representations (vectors) that capture aspects of its meaning.<br>
`Vector Database` -> A vector database stores and searches these numerical representations.<br>


## Agents

<img align="right" src="./illustrations/agents.gif" alt="Agents" width="500" />

> AI Agents (Artificial Intelligence Agents) are AI-powered systems that can understand a goal, make decisions, plan steps, use tools, and take actions to >accomplish a task with some degree of autonomy.

<ins>Example:</ins><br>

Imagine you ask an AI:

"Plan a business trip from Karachi to Dubai next week."

A traditional LLM might:
- Suggest airlines.
- Recommend hotels.
- Provide a travel itinerary.

An AI Agent could potentially do much more:

1. Search for available flights.
2. Compare prices.
3. Search for suitable hotels.
4. Check your calendar.
5. Prepare a travel itinerary.
6. Ask for your approval before booking.
7. Complete permitted bookings after approval.

The key difference is that the agent can interact with external systems and perform multiple steps rather than simply generating text.

## Harness

<img align="right" src="./illustrations/harness.gif" alt="Harness" width="500" />

> Harness (or Agent Harness) is the framework or surrounding infrastructure that controls, manages, and supports an AI Agent while it performs tasks.

A raw AI model is like a brain trapped in a jar. It can think, but it cannot act on its own: it can't open Slack, send emails on your behalf, or even decide when it's time to stop.

For a coding agent, the harness provides tools to read files, edit code, and run tests. It also manages the instructions and feedback the model receives.
Two apps can use the same model and still perform differently because their harnesses give it different tools, instructions, and ways to check its work.

An AI Agent is the worker, while the Harness is the environment that manages how the worker operates.

> [!IMPORTANT]
> `Harness Engineering` -> It refers to designing, developing, testing, and improving the environment around an AI model so that agents can perform tasks reliably.

## MCP (Model Context Protocol)

<img align="right" src="./illustrations/mcp.gif" alt="Model Context Protocol" width="500" />

> MCP is a standard way for AI models to communicate with external systems and use their capabilities.

Think of MCP as a USB-C port for AI: instead of building a separate integration for every tool, applications can use a common protocol to connect.

MCP defines three important blocks:
1. Actions the AI can execute
2. Information the AI can read.
3. Reusable prompt templates exposed by an MCP server.

<ins>Example:</ins><br>

Suppose you want an AI assistant to interact with GitHub. You need to expose GitHub capabilities via a standard MCP protocol so that an agent can communicate and understand without knowing how GitHub works at its core.

## Prompt

<img align="right" src="./illustrations/prompt.gif" alt="Prompt" width="500" />

> A prompt is the instruction, question, or information you give to an AI system to tell it what you want it to do.

In simple words:
A prompt is what you ask AI; the AI's response is what it generates based on your prompt.

<ins>Type of Prompts:</ins>

`Question prompt` -> Asking AI a question. Example: "What is machine learning?"<br>
`Instruction prompt` -> Asking AI a question. Example: "What is machine learning?"<br>
`Role-based prompt` -> Assigning AI a particular role. Example: "Act as an experienced English teacher and teach me grammar."<br>
`Contextual prompt` -> Providing background information before asking a question. Example: "I am a beginner in programming. Explain Python in simple language."

>[!TIP]
>The quality of your prompt can significantly influence the quality of AI's response.

## Skills

<img align="right" src="./illustrations/skills.gif" alt="Skills" width="500" />

> Reusable set of instructions, knowledge, and workflows that extends what the AI can accomplish.

Think of a Skill as a specialized ability that makes an AI agent better at doing a particular job.

In modern AI agent platforms, such as Claude, ChatGPT, and other agent frameworks, Skills can also refer to reusable packages of instructions and resources.

An AI Skill typically combines several things:
- Instructions: Teach the AI how to perform a task.
- Knowledge: Provide relevant information, rules, or expertise.
- Tools: Give the AI access to external capabilities when needed.
- Workflow: Define the steps to complete a task.

>[!TIP]
>Think of an AI model as an employee, and Skills as that employee's job-specific operating manuals.

## Software Factories

<img align="right" src="./illustrations/software-factories.gif" alt="Software Factories" width="500" />

> Software Factories are systems or environments designed to produce software repeatedly, efficiently, and with a high degree of automation.

The concept comes from traditional manufacturing factories, where raw materials enter a production line and finished products come out.

In AI engineering, the raw material is an idea or software requirement, and the finished product is working software. The objective is to move from writing software manually toward engineering a repeatable software production system.

<ins>Related Terms:</ins><br>

`Dark Factory` -> A system or an environment where software is produced via automation without human involvement.<br>
`Light Factory` -> A system or an environment where software is produced via automation with adequate human involvement in terms of accountability.

>[!IMPORTANT]
> Dark does not mean there are no humans involved at all. Humans still define objectives, policies, security requirements and acceptable risk. Dark factories require strong automated testing, security controls, monitoring, rollback mechanisms and reliable verification. Otherwise, AI can produce and deploy incorrect software very quickly.

## Evals

<img align="right" src="./illustrations/evals.gif" alt="Evals" width="500" />

> Evals (Evaluations) are tests used to measure how well an AI model, AI agent, or AI application performs a particular task.

Think of Evals as the Quality Control (QC) department of AI.

Just as software developers test traditional applications to find bugs, AI engineers use Evals to determine whether an AI system produces accurate, reliable, and useful results.

<ins>Types of Evals:</ins><br><br>
`Model Evals` -> Evaluate the performance of an AI model.
Example: Which model answers business questions more accurately? <br>

`Agent Evals` -> Evaluate an AI agent's ability to complete tasks.
Example: Can an AI agent successfully book a meeting, send an email and update a calendar?<br>

`System Evals` -> Evaluate the entire AI application, including the model, skills, tools, data and workflows.
Example: Does your complete customer-support AI system resolve customer queries correctly?<br>

`Regression Evals` -> Check whether a new update has broken something that previously worked.
Example: You improve your AI assistant's email-writing skill. Regression tests check whether its customer-support answers still work correctly.

## AI Slop

<img align="right" src="./illustrations/ai-slop.gif" alt="Evals" width="500" />

> AI Slop is a term used to describe low-quality, mass-produced, or poorly thought-out content generated by Artificial Intelligence (AI).

The word slop refers to something carelessly produced or of poor quality.

AI Slop is not limited to images, videos, and articles. It is also a concern in AI-assisted software development.

<ins>Example:</ins><br>

A developer asks an AI coding agent to build an application.

The AI produces:
- Unnecessary code.
- Duplicate functions.
- Poor software architecture.
- Insecure code.
- Unnecessary dependencies.
- Code that looks correct but doesn't work properly.

This is sometimes called AI-generated code slop.







