# LLM Long-Term Memory

Early 2025 I wanted better LLM support for long running activities, and used the text adventure [Anchorhead](https://dwheeler.com/anchorhead/) as a test environment. There were a lot of such systems already, but the ones I looked at were simplistic and disappointing, with problems such as ballooning over time in a way that retrieval would eventually not keep up with. They also gave more work to the LLM, which for the LLMs of the day could cause a noticeable performance hit.


I wanted to make a memory system the LLM would never need to be aware of, with memories automatically prioritizing based on contextual similarity and repeated past relevance. A periodic background "archivist" call maintains a knowledge base of facts, entities, and summaries. Before each reply, the most relevant items are ranked and assembled into the assistant's context, if not already present.

Over time the recorded memories are further curated, updated, and merged. Previous recollections are rated for whether they were actually used by the model when provided, to deprioritize unhelpful context. 


## How it works

* **Knowledge base.** Facts (one-sentence statements about the world), entities ("anything that could get a wiki page," with aliases and a short brief), and message summaries that are merged and compressed further as they age. Every item carries a usefulness score.
* **Context assembly.** Each turn, items are ranked by relevance, usefulness, importance, and recency, then ordered as entity briefs, long-range summaries, the most relevant facts, and the recent message history.
* **Consolidation.** Every ten or so messages, archivists run in the background, in parallel with the chat. They extract new facts, merge duplicate facts and entities, update facts that went out of date, compress old summaries, and judge whether each item recently shown to the assistant was actually used, which moves its usefulness score up or down.

The full design, including ideas that weren't built (theories, questions, objectives, regeneration when the assistant drifts off-context), is in [docs/design.md](docs/design.md).



The memory-agent was evaluated based on what milestones, in game score, and total novel content it could find in Anchorhead despite having chat-context regularly pruned. Without the added memory system the agent would regularly walk in circles, not improving its score.



## Stack

Python, Pydantic AI agents (OpenAI-compatible providers, including reasoning models through an architect/formatter pair), SQLAlchemy with SQLite, embeddings for retrieval, and Plotly for the evaluation charts.



## Issues and future work

This was developed from November 2024 to March 2025. Work was largely finished, but I didn't actually need the tool for anything, and long-running experiments were expensive.


Temporal facts, facts which go out of date, like "I'm in the grocery store" were not totally solved. Some can be handled as attributes with overwritten value, but you still risk getting a confused state if something isn't updated. The farther back that memory can be relevant, and can't be cheaply verified externally, the more common and costly this issue is.



With Anchorhead specifically I found it improved score significantly just by periodically prompting the agent to check if it's actually working towards its goal, to reduce rabbitholing, though that isn't a memory issue.


If I update this in future it will likely use a cheap decision model for part of the storing and retrieval work.


