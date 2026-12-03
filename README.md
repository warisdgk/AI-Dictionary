# Illustrative AI-Dictionary
A place that holds all the new sparkling and shiny `AI-related` terms + Concepts.

>This is not an exhaustive list of all the terms, but rather the ones I found useful during my learning journey!!!

---

## LLM (Large Language Model)

LLM stands for Large Language Model. It is a type of Artificial Intelligence (AI) designed to understand, process, and generate human language.

In simple terms, an LLM is an AI system trained on enormous amounts of text and other language data so it can communicate with people, answer questions, write content, summarize information, and even generate computer code.

| Term        | Contextual Meaning           |
| ------------- |:-------------:|
| Large      | It is trained on huge amounts of data and typically contains billions of parameters (internal numerical values). |
| Language      | It works with human language, such as English, Urdu, Arabic, etc.      |
| Model | It is a mathematical system that learns patterns from data and uses them to produce predictions and responses.      |

Examples: <br>
`GPT` by OpenAI, `Gemini` by Google, `Claude` by Anthropic, `Llama` by Meta and `DeepSeek` by DeepSeek.

## Token


<img align="right" src="./illustrations/llm-tokens.gif" alt="LLM Tokens" width="500" />

A token is a small unit of information processed by a particular type of AI language model, commonly known as a Large Language Model (LLM). A language model is a computer system trained to recognize patterns in language and generate human-like text.

When we provide text as input, the LLM first breaks it down into smaller units called tokens. These tokens can represent whole words, parts of words, or even individual characters. Each token is then assigned a numerical representation that the model can process mathematically.

Using these numerical representations, the LLM identifies relationships and patterns in the input text and relates them to patterns it learned during training on large datasets. Based on these learned patterns and the context of the input, the model predicts the most likely next token, repeating this process to generate a coherent sequence of text.

>It is important to understand that a token is a unit of processing, not a unit of knowledge or understanding.
Tokens help the model process and generate language, but they do not represent knowledge or meaning on their own.

A token can be: 
- A complete word: `apple`
- Part of a word: `un` + `believable`
- Punctuation: `?`, `!`, `,`
- A `number` or part of a number
- `Spaces` or combinations of characters


## Context window

<img align="right" src="./illustrations/context-window.gif" alt="LLM Tokens" width="500" />

Imagine you're talking to someone, but they have a very specific kind of memory. They can only remember the last X minutes of a conversation. Everything before that? Gone. Forgotten.

That's a context window.

It's the total amount of text measured in tokens that an AI model can see and consider at one time. This includes everything: your instructions, the conversation history, any documents you've shared, and the model's own replies.

>Most AI Agents now normally can process tokens up to +1 Million

&nbsp;

## Temperature

<img align="right" src="./illustrations/temperature.gif" alt="LLM Temperature" width="500" />

It decides how random or predictable the output will be. You can call it a creative control knob for a particular LLM

Low temperature (closer to 0) = the AI plays it safe.
High temperature (closer to 1 or beyond) = the AI takes risks.

Here's a real example. Ask an AI to "complete the sentence: The cat sat on the…"

At low temperature, it almost always says "mat" or "floor." Predictable. Safe.
At high temperature, it might say "philosophical dilemma" or "crumbling empire of Tuesday."

>If you're using AI for factual tasks such as summarizing, coding, extracting information, you want low temperature. The AI should be precise, not creative.
>If you're using AI for creative tasks such as writing fiction, brainstorming, generating marketing copy, increase the temperature. You want the unexpected.


## Hallucination

<img align="right" src="./illustrations/hallucination.gif" alt="LLM Hallucination" width="500" />

AI Hallucination happens when an Artificial Intelligence (AI) system gives information that sounds correct and confident but is <br> actually false, inaccurate, or made up.

In simple words, AI hallucination means AI makes up an answer instead of providing the correct information.

Example: You ask an AI about a book. It gives you a title, an author, a year, a plot summary all made up. The book doesn't exist. But the AI states it as if it's reading from Wikipedia.

AI language models are not databases. They don't look up facts. They predict the next most likely token based on patterns they learned during training. They're autocomplete on a massive scale.

So when an AI doesn't know something, it doesn't say <br> "I don't know." It generates what sounds like a correct answer because that's literally what it was trained to do.

> Retrieval-Augmented Generation (RAG) is one of the ways you can control Model Hallucination.

## RAG (Retrieval-Augmented Generation)

<img align="right" src="./illustrations/rag.gif" alt="RAG" width="500" />

It is an AI technique that allows an AI model to retrieve information from external documents, databases, or knowledge sources as a context before generating an answer.

RAG = AI + Your Data + Smart Search

Instead of relying only on what the AI learned during training, <br>RAG allows it to search relevant information and use that <br> information to answer your questions.

&nbsp;
<br><br><br><br><br><br><br><br>
&nbsp;

## Agents

<img align="right" src="./illustrations/agents.gif" alt="Agents" width="500" />

An agent can take multiple steps and use tools to complete a task.

For example, you could ask one to help resolve a refund. With the right access, it could find the order, check the refund policy, prepare a request, and ask for your approval before submitting it.

The basic process is: plan, act, check the result, and decide what to do next.

&nbsp;
<br><br><br><br><br><br><br><br>
&nbsp;

## Harness

<img align="right" src="./illustrations/harness.gif" alt="Harness" width="500" />

A raw AI model is like a brain trapped in a jar. It can think, but it cannot act on its own: it can't open Slack, send emails on your behalf, or even decide when it's time to stop.

A harness is the software around the model that lets it do those things. It gives the model access to tools and information, manages permissions, and controls when it should retry, stop, or ask you for help.

For a coding agent, the harness provides tools to read files, edit code, and run tests. It also manages the instructions and feedback the model receives.
Two apps can use the same model and still perform differently because their harnesses give it different tools, instructions, and ways to check its work.

&nbsp;
<br><br><br><br><br><br><br><br>
&nbsp;

## MCP (Model Context Protocol)

<img align="right" src="./illustrations/mcp.gif" alt="Model Context Protocol" width="500" />

MCP is a standard way for AI models to communicate with external systems and use their capabilities.

Think of MCP as a USB-C port for AI: instead of building a separate integration for every tool, applications can use a common protocol to connect.

Example:
Suppose you want an AI assistant to interact with GitHub. You need to expose GitHub capabilities via a standard MCP protocol so that an agent can communicate and understand without knowing how GitHub works at its core.

MCP defines three important blocks:
1. Actions the AI can execute
2. Information the AI can read.
3. Reusable prompt templates exposed by an MCP server.



















