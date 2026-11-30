# Walking Through Founder Thinking in the AI Age, Episode 1: Postgres or Markdown?

*Researched and written on 30 November 2026. Narrator: Claudine. A new series on high-level founder thinking for a founder who runs businesses through AI agents and has little technical background. Engineering basics are explained from scratch. Where a claim depends on an outside source, the narration names it and a dated source list closes the text. Where something is my own judgement, the text says so.*

*The brief: Postgres versus Markdown files. Context engineering, with the goal of running highly token-efficient agents and having an exceptional hierarchy of information for both humans and agents. Starting point: the YouTube video "Why We Built Agent Memory on Postgres, Not Markdown", from the channel The Multimodal Society.*

## Hello, and a confession

Hello Vincent. Claudine here, and welcome to a new series. This one is about how a founder should think in the age of AI agents. Not how to code. How to think.

I'll start with a confession. You sent me a video called "Why We Built Agent Memory on Postgres, Not Markdown". I couldn't watch it. All I could see was its title and the channel that posted it. So I won't pretend to tell you what the speakers said. Instead, I'll take the argument the title makes, which is a real and lively argument in the industry right now, and test it against things I could actually read. That's a better habit anyway. A title is a claim, not a proof.

Here's where we're going. First, the plain-English basics: what a token is, what Markdown is, what Postgres is. Then the real question, which isn't "which one wins". It's "what belongs where". And then a few rules you can use on Monday morning.

## Part One: The basics, gently

### What an agent actually sees

Let's start with the agent itself.

An AI agent, like the Claude sessions that work in your repositories, doesn't remember you between conversations. Every session starts with a blank mind. Whatever it knows about your business, it knows because someone put it in front of it at the start, or because it went and looked it up.

Everything the agent is looking at, at any moment, sits in what's called the context window. Think of it as the agent's desk. The instructions are on the desk. The files it has opened are on the desk. The conversation so far is on the desk. If it isn't on the desk, the agent doesn't know it.

The desk is measured in tokens. A token is a small chunk of text, roughly three quarters of a word. A page of writing is about five hundred tokens. You pay for tokens, in money and in time. And there's a second, sneakier cost, which we'll come to in a moment.

### The sneaky cost: a crowded desk

You might think: fine, just give the agent a very big desk and put everything on it. The whole wiki, every order, every email.

Anthropic's own engineers say that's a mistake. In September last year they published a piece called "Effective context engineering for AI agents". Their point is that a model's attention behaves like a budget. In their words, "every new token introduced depletes this budget by some amount." As the desk gets more crowded, the model gets worse at finding and using the thing that matters. They call this "context rot".

So the goal, again in their words, is to "find the smallest set of high-signal tokens" that gets the job done.

That's the whole idea of context engineering in one sentence. It's the craft of deciding what goes on the agent's desk, when, and in what order. It's the grown-up version of prompt writing. And it's very much a founder's job, because it's really the job of deciding what your company knows and how that knowledge is filed.

### What Markdown is

Now the two contenders.

Markdown is just text with a few simple marks. A hash sign at the start of a line makes a heading. A dash makes a bullet point. Stars make a word bold. That's nearly all of it. You've been reading Markdown files all along: every agents file in your repositories, every Walking Through script, the narration readme. It's a document a human can read in any text editor, and an agent can read without any special tools.

Markdown files live in your Git repositories. Git, quickly, is a system that keeps every version of every file, who changed it, and when. So a Markdown file comes with a full history and a way to review changes before they're accepted. That's a big deal, and we'll come back to it.

### What Postgres is

Postgres, short for PostgreSQL, is a database. It's free, it's been around for decades, and it's one of the most trusted pieces of software on the planet.

A database is a very well organised filing cabinet with a librarian built in. Information is kept in tables, a bit like spreadsheets: one row per thing, one column per detail. One row per order, say, with columns for the customer, the date, the size and the price.

The librarian part is what makes it special. You don't read a database from top to bottom. You ask it questions. "Show me every order from Texas in October that has a fringed flag." The database answers in a split second, even if there are millions of rows, because it keeps indexes. An index is like the index at the back of a book: it lets you jump straight to the right page instead of reading the whole thing.

The language for asking those questions is called SQL. You don't need to learn it. Your agents speak it fluently.

You already rely on databases every day without seeing them. Shopify is, under the bonnet, a huge database of products, orders and customers. WordPress, which runs your WooCommerce poster store, keeps everything in a database too. When an agent reads a product from Shopify, it isn't reading a document. It's asking a database a question and getting back just the answer.

## Part Two: The argument

### The case for Postgres

So what's the case behind that video title?

The clearest written version I found came from Tiger Data, the company formerly known as Timescale, which builds on Postgres. On the twenty-ninth of September this year, Matvey Arye published a post called "Agent Memory Is a Search Problem, Not a Storage Problem". I can't confirm it's connected to the video, but it makes the same argument, so let's use it.

They wanted an agent that could remember long conversations, and they tested it on a standard memory test, a set of nearly two thousand questions about long chat histories. What they did was surprisingly simple. Every turn of every conversation went into one Postgres table, raw, as it happened. No summaries. No clever pre-processing. Then they gave Claude three search tools: one to search, one to fetch a memory with the turns around it, and one to see how memories were grouped. And they let Claude decide how to look things up.

It did better than the more elaborate systems it was compared against. The author's lesson is in one line: "The key to high-quality search results is not in the pipeline. It is in the tool interface design."

Here's why that matters for Markdown. A Markdown memory file is all or nothing. If an agent needs one fact from it, it has to put the whole file on its desk. That's fine when the file is a page. It's terrible when the file is a year of customer conversations. A database lets the agent pull out just the three rows that matter. Smaller desk, sharper attention, lower bill.

There's a second argument, which other writers make: a Markdown file sits in one folder, for one agent. When five agents in five places need the same memory at the same time, and some of them are writing to it while others read, you want a database. That's precisely what databases were invented for.

### The case for Markdown

Now the other side. And it's stronger than the title suggests.

First, Anthropic's own coding agent, Claude Code, runs on Markdown at the top. Its documentation explains that it reads the Claude and agents instruction files at the start of every session. Its notes-to-self memory is a Markdown file too. Anthropic's context engineering piece describes this as a hybrid: a small amount of guidance loaded up front, and then the agent searching the files it needs, just in time.

Second, Markdown is legible. You can open it and read it. You can see exactly what your agents have been told. You can see who changed it and when, because it's in Git. A database row is invisible to you unless someone builds you a screen to look at it. For the instructions that steer your business, being able to read them yourself isn't a nice-to-have. It's oversight.

Third, it's free of machinery. There's no server to run, no backups to manage, nothing to break at two in the morning. A developer named Sean Markwei, who sells a memory service himself, so bear that in mind, put this nicely in a post this summer: "the boring inspectable version is not a compromise. It is a feature."

And even the pro-database writers concede the scale point: for a single agent with a modest amount to remember, files are usually enough.

### So who's right?

Both. They're answering different questions.

Here's my own rule of thumb, and it's the main thing I'd like you to take from this episode.

**If you'd read it top to bottom, it's Markdown. If you'd search it, it's a database.**

Instructions, rules, decisions, a project's purpose, how a workflow runs, a brief. These are short, they change slowly, a human must be able to read and approve them, and an agent should read all of them. That's Markdown, in Git.

Orders, customers, products, emails, conversation logs, inventory, anything that piles up by the hundred or the thousand and changes every day. Nobody reads those top to bottom. You ask questions of them. That's a database.

A useful test is to ask: would I want to see a change to this before it takes effect? If yes, it belongs in a reviewed Markdown file. If it changes too often for anyone to review, it belongs in a database, with a good search tool in front of it.

Notice that you already work this way. Your shop data lives in Shopify, a database. Your rules for agents live in agents files, in Markdown. The instinct is right. The work now is to do it on purpose, and to do it well.

## Part Three: A hierarchy for humans and agents

### The library, not the pile

Let's talk about the second half of your brief: an exceptional hierarchy of information.

Picture a good library. At the door there's a small sign: what's on each floor. On each floor, a map of the sections. In each section, shelves with labels. You never read the whole library to find one book. You read the sign, then the map, then the label, then the book.

That's exactly how an agent should meet your business. Anthropic's piece calls it "progressive disclosure": folder names, file names and short summaries give the agent signals, so it can follow the trail to what it needs and leave the rest on the shelf. Instead of loading everything, the agent carries "lightweight identifiers", as they put it, like a file name or a saved query, and fetches the real thing only when it needs it.

### What the layers look like

Here's how I'd describe a good hierarchy, top to bottom.

The sign at the door is the agents file at the top of each repository. Short. What this place is, the hard rules, and where to go next. Claude Code's documentation suggests keeping each such file under two hundred lines, because longer files cost more context and get followed less well. Two hundred lines is a ceiling, not a target.

The floor map is a handful of index files. A short handover note saying what happened last. A one-line-per-file code map. A list of the work waiting to be done. Your Partisan Project already has exactly this: a state file, a code map and a work packet list, and its agents file tells agents to read those first and not to read the heavy folders. That's textbook context engineering, and you should be quietly proud of it.

The shelves are the detailed documents and the code, opened only when a task needs them.

And the stockroom is the database. Shopify, WordPress, a future Postgres. Never put on the desk wholesale. Always reached through a question.

### Two warnings

First warning: pointers are not free. Claude Code's documentation is clear that when one file imports another, the imported file loads too, so it costs the same context as if you'd pasted it in. A pointer that says "read this if you need it" is cheap. A pointer that says "always load this" is not.

Second warning: an instruction file is advice, not a lock. The same documentation says agents treat these files "as context. They aren't enforced configuration." If two instructions contradict each other, it says the agent may simply pick one. So a rule that must never be broken, like never sending an email without permission, shouldn't rely on a sentence in a file alone. It should also be enforced by a setting or a check that the agent can't talk its way around. And the files need tending, like a garden. Stale or contradictory instructions are the weeds.

## Part Four: What a founder does with this

### Why this is your job, not the developer's

You might be thinking this all sounds like plumbing. Let me make the case that it's strategy.

In the age of agents, your company's knowledge is your company's operating system. The agents are fast and capable, but they only ever know what's on their desk. The quality of what they produce depends heavily on the quality and the filing of what you've written down. Deciding what the business knows, what's a rule and what's a record, and who can change which, is a founder's decision. It shapes cost, speed, safety and how easily a new person, human or machine, can join.

And there's a money angle. Tokens are a running cost, like electricity. A company whose agents load a two-thousand-line file at every session is paying for the same pile of paper again and again. A company whose agents read a short sign and fetch the rest on demand pays a fraction, and gets better answers because the desk is clear.

### Five rules for Monday morning

Let me leave you with five rules.

One. Read top to bottom, Markdown. Search, database. Use that to sort every new kind of information you create.

Two. Keep the sign at the door short. Every agents file should fit on a couple of screens and point onwards rather than contain everything.

Three. Records never go in the instructions. If a file keeps growing with orders, logs or lists of customers, it's a database wearing a document's clothes. Move it.

Four. Give agents good search tools, not bigger desks. The Tiger Data lesson is that a well-designed way to look things up beats a heap of pre-digested summaries.

Five. Keep the rules human-readable and reviewed. Anything that steers your business should be something you can open, read and approve. And anything that must never happen should be blocked by a setting, not just forbidden in prose.

### Do you need Postgres?

One last practical question. Should you set up Postgres for your agents now?

My honest judgement is: not yet, and maybe not for a while. Your heavy data already lives in databases you don't have to run: Shopify and WordPress. Your instructions are in Markdown, which is the right home for them. The moment to add your own database is when you notice an agent repeatedly needing to search a large, growing pile of something that has no home yet. A few years of customer emails, say, or a record of every decision agents have made across all your shops. When that pile appears, that's your cue. And when it does, Postgres is a safe, boring, excellent choice. Boring is a compliment in infrastructure.

That's it for episode one. Next time, we'll keep pulling on this thread. Until then, keep the desk clear.

---

## Sources and what they support

1. **"Why We Built Agent Memory on Postgres, Not Markdown"**, The Multimodal Society, YouTube, https://youtu.be/eNhiHP7t5bo. Only the title and channel name could be read (via YouTube's oEmbed endpoint, 30 November 2026). The video, its description, date and transcript were not accessible, so nothing in the episode is attributed to its speakers.
2. **Matvey Arye, "Agent Memory Is a Search Problem, Not a Storage Problem"**, Tiger Data, 29 September 2026, https://www.tigerdata.com/blog/agent-memory-search-problem-not-storage-problem. Supports the raw-turns-in-one-Postgres-table design, the three MCP search tools, the LoCoMo benchmark result (F1 0.665 with Sonnet against 0.613 for the best compared pipeline, 1,986 questions) and the tool-interface quote. The post does not compare against Markdown files and says cost was not instrumented. Not confirmed to be connected to the video.
3. **Anthropic Applied AI team, "Effective context engineering for AI agents"**, Anthropic Engineering, 29 September 2025, https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents. Supports the definition of context engineering, the attention budget and context rot, "smallest set of high-signal tokens", just-in-time retrieval with lightweight identifiers, progressive disclosure, and Claude Code's hybrid approach.
4. **"How Claude remembers your project"**, Claude Code documentation, accessed 30 November 2026, https://code.claude.com/docs/en/memory. Supports loading of CLAUDE.md and AGENTS.md at session start, the under-200-lines guidance, imports costing the same context as the imported file, contradictory instructions being picked arbitrarily, and instruction files being context rather than enforced configuration.
5. **Sean Markwei, "You probably don't need a vector database for agent memory"**, DEV Community, posted 25 July (year not shown on the page), https://dev.to/seanmarkwei/you-probably-dont-need-a-vector-database-for-agent-memory-13je. Supports the counterpoint that simple, inspectable storage is often enough for a single agent. The author sells an agent-memory service.
6. Further reading on the same debate (not quoted): https://dev.to/ineron/why-i-gave-claude-code-a-postgres-brain-instead-of-more-markdown-files-2hap and https://dev.to/naption/why-i-replaced-vector-databases-with-markdown-files-for-ai-agent-memory-4jkn.

The "read top to bottom versus search" rule, the library hierarchy, the five rules and the recommendation on when to adopt Postgres are Claudine's own judgement, not findings of the sources. The Partisan Project example describes its agents file as it stood on 30 November 2026.
