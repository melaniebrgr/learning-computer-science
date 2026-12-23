# AI Coding

This all started with generative pretrained transformer (GPT) a type of large language model (LLM) behind AI chatbots and text generators.

- G: Generative as in is creates new content (like text, code, images, or audio) by predicting what comes next rather than just pulling up a stored answer.
- P: Pre-trained as in it learns patterns from huge amounts of data first, before being fine-tuned or used for specific tasks.
- T: Transformer as in it uses a neural network architecture that pays attention to context across an entire sequence, so it tracks how words relate to each other.

## AI adoption trends

>  84% of developers now use or plan to use AI coding tools, up from 76% last year. The market is projected to hit $25 billion by 2030. Cursor crossed $1 billion in annualized revenue. Claude Code went from zero to $400 million in five months. And yet, trust is declining. Nearly half of developers actively distrust AI-generated outputs, which is up from 31% in 2024. Only 3% say they "highly trust" the code.

> I've never felt this much behind as a programmer. The profession is being dramatically refactored as the bits contributed by the programmer are increasingly sparse and between. I have a sense that I could be 10X more powerful if I just properly string together what has become available over the last ~year and a failure to claim the boost feels decidedly like skill issue. There's a new programmable layer of abstraction to master (in addition to the usual layers below) involving agents, subagents, their prompts, contexts, memory, modes, permissions, tools, plugins, skills, hooks, MCP, LSP, slash commands, workflows, IDE integrations, and a need to build an all-encompassing mental model for strengths and pitfalls of fundamentally stochastic, fallible, unintelligible and changing entities suddenly intermingled with what used to be good old fashioned engineering. Clearly some powerful alien tool was handed around except it comes with no manual and everyone has to figure out how to hold it and operate it, while the resulting magnitude 9 earthquake is rocking the profession. Roll up your sleeves to not fall behind. - [Karpathy](https://x.com/karpathy/status/2004607146781278521?s=20])

Teams that "master" AI accelerate productivity gains with the gap widening over time, from 5% in April 2023 to 20% in July 2025 ([Yegor Denis-Blance](https://www.youtube.com/watch?v=JvosMkuNxF8&list=PPSV&t=11s)). However, productivy gains aren't guaranteed. For one example enterprise AI adoption cames with tradeoffs: PR numbers increased over time (+14%), code quality dropped (-9%) and became more erratic, and more refactoring occured (2.5x). The effective output was ruled as negligeable. So the sooner teams normalise _good_ AI coding tool adoption the more ahead of the curve they are. What contributes to AI productivity gains?

- Simple token usage is not correlated, i.e. more tokens spent does not lead to better outcomes.
- Simple access to AI tools does not guarantee usage--what does? Leadership endorsement? Setup support? Training?
- Codebase cleanliness (tests, types, documentation, modularity, static code analysis) is correlated with improved gains. There is a natural tension between AI usage and cleanliness--AI can suggest changes that add a lot of entropy to the system that humans need to counterbalance.

## Concepts

### Models

The thinking engine.
Stateless. Sate is held in the context and anything the agent produces during a session.
Text-production.
A text-producing stateless thing.
The thing that does next token prediction, e.g. "Claude Opus 5.5", "Grok 4.7".
Different models have different outcomes and costs.

Models work by taking a sequence of tokens as input and predicting the next token.
In it's knowledge bank are all the possible candidates for the next token and their training weights.
The candidate tokens are assigned probabilities and fed into the sampler.
The sampler picks the next token from the candidates with some degree of randomness.
The level of randomness of the sampler can be tuned by the temperature: the higher the temperature, the more random the outcome.
This non-determinism is a feature and baked-into the system.
To see which model is currently best for what: https://arena.ai/leaderboard

What models output:

- response text
- tool calls
- reasoning text: Reasoning is chain-of-thought or "a series of intermediate reasoning steps". It improves the ability of LLMs to improve complex reasoning. Basically if you get the model to show it's owkr it does better.

The model effort (amount of reasoning) can be tuned from low to high. Low is fastest and lowest cost, highest/max is slowest and highest cost and often only marginally better in order to game benchmarks. They also fill the token budget faster. Medium is fast for regular work.

### Harness & Environment

On it's own a model isn't very useful.
To make it useful it needs a "harness".
The harness is designed to connect to model with it's **Environment**.
The Environment is the outside world your agent interacts with.
For example, 
- Claude Code is the harness and the file system is its environment.
- ChatGPT is the harness and its environment is the web, MCP and documents it can create.

A harness gives custom instructions right from the start of a MRP:

- It tells the model what tools are available
- It gives high-level instructions for what the model is supposed to do
- It specifies what role the model is supposed to inhabit

This is often called the **System prompt** and is part of the context.
That is, context never starts at 0.

### Agent

The name for the harness and model operating together.
"An agent is a model harnessed in an environment."
To improve the output of an agent you can improve the model, harness or the environment.
For developers, only the environment is reachable.

### Model-provider requests, turns, session

A round trip between the harness and model provider is a **Model Provider Request** (MPR). The request contains metadata, the system prompt and finally the request. For a single prompt there can be multiple MPRs. every time a request is sent to the agent, the entire conversation history is passed along with it. This file gets longer and longer as your conversation grows. To cancel an inflight MPR, hit ESC.

A turn is one or more MPR until control is returned back to the user. The MPR includes:

- previous messages,
- the agent's previous responses, and
- all additional context accumulated so far, e.g. other file contents appended to the MRP.

The harness can also decide what tool can be used and sends tool availability information to the model. The model then decides on the tool usage and responds with data in a format that can be passed to the tool. This is a tool call: the model calls on the harness to execute the tool with the provided data. A turn is a single user message and everything the agent does in response, until it yields back to the user.

A **Session** or conversation is the building up of context over multiple turns.

### Context

The name for all the contents of a MPR is the **Context**.
This contest gets turned into tokens for next token prediction.
The context window is a somewhat arbitrary number. It's picked by the developers based on how much context they think their model and infrastructure can handle.
For users, the bigger the context, the faster your usage or spend limits are met.
For models, the more text that is sent, the more easily thet can get confused and distracted in the same way that humans can.

Getting better can be achieved by managing the limited context window

- Clearing the session (/clear in Claude)
- Breaking the work into smaller pieces
- Compacting the session
- Opting into modes that increase the context window size (for more money)

Keeping context small and keeping context relevant is not only good for the agent, but it's also good for your wallet.

Different Harnesses include different context's by default. For example, Cursor includes the contents of the current file, a list of recently viewed files, results from a semantic codebase search, active linter and compiler errors, and a history of recent edits. When searching files, Cursor reads the first 250 lines of a file.

The model is stateless. All the state it receives comes from the context, which is assembled by the harness.
That context only lives as long as the session.
Store state long term is called the agent's memory.
Some store memory in files in the environment. Others conclude that the best memory is the code itself.

Billing is determined by the number of input tokens (e.g. $10 / Mtok), output tokens (e.g. $50 / Mtok) and cached tokens (e.g. $20 / M tok).
Most providers keep a prefix cache.
When a request begins with the same set of tokens as a recent request, the provider caches them to reuse the work on the subsequent request.
It then bills them as cached input tokens.
It's the harness's job to make sure that information is organized in the context window so that you get the best out of your cache.

### Attention

When predicting each token, the model factors in every other token in the context depending on their pairings or "attention relationships".
The pairings are where the model's apparent understanding lives.
For example, some pairs like "her" and "Sarah" are more meaningful pairs.
Not only are attention relationships are computed fresh with each MPR, but models have multiple attention heads, say 50 - 100, and each head computes its own version of every relationship as well.

Each pair of tokens has a relationship, so 𝑅 is the number of distinct pairs you can pick from 𝑛 tokens.
The relationships 𝑅 between 𝑛 tokens follow this equation: 𝑅 = (𝑛(𝑛 - 1))/2
That is, a context of N tokens has on the order of N² relationships.
As context grows, relationships that matter get too thin a share.
That is, you get attention degradation: the more text you send to a model, the worse it performs.

Therefore we can consider agents a having two zones.

Smart Zone: Early in the context window, the agent performs complex tasks well

- Planning
- Building complex software
- Strategic decisions

Dumb Zone: As context fills up, the agent struggles as attention degradation kicks in

- Simple file writes
- Closing issues
- Writing basic specs

Also very request sent into the dumb zone involves sending more massive amounts of tokens at once, costing you more.
The consensus for state-of-the-art models is that the dumb zone starts around 150K tokens.

Use the 150k token mark as a signal.
When your session reaches that point, start thinking about how to bail out. 
How can you hand off the work? How can you change your approach to get back into the smart zone?

What are the dumb things? Hallucinations have two flavours:

1. Factual hallucinations: The information needed is after the models parametric knowledge cuttoff date, or is within the cutoff date but compression has reduced the factual precision. Solve by adding context.
2. Faithulness hallucinations: Usually because you're "in the dumb zone", the response drifts, is strange and context is ignore. Solve by getting out of the dumb zone.

### Rules

Don't start from scratch, use examples snippets or files. For example, in a **rules file**, describe command to run everytime a specific task is requested, e.g. run `nx crud ...` and example code with expected changes indicated, whenever an endpoint is created. Rules can be set per project or across all projects. XML syntax can also help organise the prompt and help the LLM understand intent. Using templates with [Hygen](https://github.com/jondot/hygen) can also provide good results, it uses EJS.

### MCP

**MCPs** can also be installed and indicated in rules files to tune the response additionally, e.g. Context7, Puppeteer. MCPs are a way for your IDE to use external tools that do actions outside of the IDE. The LLM will not always pick up that the MCP is available, which is why it is useful to add to a rules file. In the prompt, tag the rules you want used.

One idea is to create a "company" MCP that has generic rules snippets for common tasks, like creating a new endpoint, or adding a new feature. This way, the LLM can use the MCP to generate code that follows the company's coding standards and practices. **Context is king**. Using TypeScript, and eslint, docs all will improve the quality of the generated code.

## Coding Tools

> The market has split into scaffolders, autonomous agents, repo-native visual tools, and agentic IDEs.

### Claude

Some useful terminal typings:

- Check limits: Run `/usage` to see your remaining allowance
- Inspect context: Run `/context` to visualize what's filling your context window
- Reset: Run `/clear` to start with a fresh context
- Interrupt: Press `ESC` to stop the agent mid-run, then redirect it
- Prompt stash: CTRL + s
- Attach file: @
- Images can be copy and pasted in

### Cursor / Grok Build

Context clues can be added manually to context in various harnesses with `@` symbols, e.g.

- @Files & Folders: explicitely includibg relevant files and directories is much more precise than having AI guess.
- @Docs: point Cursor to official documentation or provide a custom URL.
- @Web: instruct Cursor to do a results and add the results to the query

### Component/UI scaffolding

> Tools like Replit Agent or Lovable are your “0 to 1" sprinters. They handle the messy setup—database (Supabase), auth, and deployment—before you’ve even finished your coffee.

- [Bit](https://bit.dev/blog/building-software-in-the-ai-era): Help AI avoid creating a new component every time by "registering" and reusing components with Bit MCP.
- v0
- Bolt
- Replit
- Lovable

### Headless and autonomous refactorer/solvers

- Devin
- OpenHands: An open-source, model-agnostic version of Devin
- Manus
- Claude Code: a terminal application

### Agentic IDEs

> The future isn't just a coder, and they aren't just a prompt writer. They're an Orchestrator managing a team of specialized agents.

- Cursor: A fork of VS Code that provides a superset of each features.
- Kiro
- Windsurf
- Tidewave
- Antigravity

## Code prompting

**Vibe coding** is useful for exploring possibilities and generating ideas. Development of production applications with AI, or **AI engineering** is more methodical, where the developer provides technical direction. It combines traditional coding practises with AI to get better results more efficiently. In brief, run the AI software development loop: **prepare → spec → onboard → verify**.

1. Prepare the codebase for patterns for the AI to follow and maintain them
2. Spec the highest leveraged work to build/fix (impact > effort)
3. Onboard the agent like it is a new intern
4. Verify

### 1. How to prepare the codebase

### 2. How to spec work (few shot prompt)

Zero-shot prompting is requesting a task or question without any examples or context. The model uses its pre-trained knowledge to generate a response based on the input. One-shot prompting provides a single example or context to tune the model's response. 

Few-shot prompting provides multiple examples. Rules files can be used when add few-shot example becomes repetitive. Cursor uses these by default. Limited, sequential scope requests typically work a lot better.

- Break into a small, verifiable slice (one PR-sized unit)
- Each slice should clearly define the deliverable (“open a PR,” “include tests,” “add screenshots,” “note tradeoffs in the description”)
- Write acceptance criteria (inputs/outputs, edge cases, UX constraints)
- Call out risks (perf hotspots, security boundaries, migration concerns)
- Defining constraints (what not to touch, what must stay backward compatible, e.g. “don’t change API shape,” “keep this behavior,” “no new deps”)
- Provide examples

### 3. How to onboard an agent

Point it to

- repo conventions (CONTRIBUTING.md, lint rules, test commands)
- component system (e.g. shadcn/ui), design tokens, and patterns

### 4. How to review the generated code

Review agent output like junior engineer’s, but with extra paranoia:

- correctness (edge cases, race conditions, error handling)
- performance (N+1 queries, unnecessary re-renders, overfetching)
- security (auth boundaries, injection, secrets, SSRF)
- tests (new coverage for the changed behavior, not just snapshots)

Each PR can be viewed from the lens of each core architecture characteristic as well, e.g. usability, performance, installability, etc.

## References

- [ ] <https://frontendmasters.com/courses/pro-ai/introduction/>
  - [x] Introduction
  - [ ] Cursor
  - [ ] Agents & MCPs
- [ ] <https://cursor.com/learn>
  - [ ] Get started
  - [ ] Core
  - [ ] Context
  - [ ] Integrations
- <https://www.builder.io/blog/ai-software-engineer>
- <https://sankalp.bearblog.dev/my-experience-with-claude-code-20-and-how-to-get-better-at-using-coding-agents>
