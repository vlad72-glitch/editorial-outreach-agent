# Editorial outreach agent

A durable, human-gated agent for editorial outreach, built on LangGraph.

This repository is the design write-up: what the system does, how it is put together and why. The source code and the campaign data stay private. I'm happy to walk through the code or run the demo live.

## The problem

Win and Swim is an adult swimming school in Amsterdam. Its press comes from Romanian and expat media that treat the founder as a story rather than as an advertiser. That is about forty outlets in three languages, and each one is a conversation that runs for weeks: research the outlet, pick the way in, draft a pitch, get it approved, send it, wait, read the reply, follow up or drop it, and check what was published.

It used to live in a spreadsheet with a free-text status column. The spreadsheet could not answer "what is overdue this week", because the dates were inside sentences.

## Why a durable state machine

Replies arrive days apart and out of order. Two points need a human decision before anything happens. Follow-ups have to stop after a fixed number of tries.

A cron script can't hold that, for a structural reason: the script is not running when the reply arrives. So the state lives outside the process. Every transition is checkpointed, and whichever process is running later resumes a target by name from disk.

The demo shows this by running one target's whole lifecycle across 17 separate OS processes. One process starts the target and exits at the approval gate. A different process loads the pending interrupt from disk to find out what it is approving, then approves it.

## The graph

```mermaid
graph TD;
	__start__([start]):::first
	screen(screen)
	enrich(enrich)
	score_target(score_target)
	retrieve_facts(retrieve_facts)
	generate_draft(generate_draft)
	validate_draft(validate_draft)
	human_approval(human_approval)
	send(send)
	await_event(await_event)
	classify_event(classify_event)
	followup(followup)
	conversation(conversation)
	verify_link(verify_link)
	close(close)
	__end__([end]):::last
	__start__ --> screen;
	screen -.-> enrich;
	screen -.-> close;
	enrich --> score_target;
	score_target -.-> retrieve_facts;
	score_target -.-> close;
	retrieve_facts --> generate_draft;
	generate_draft --> validate_draft;
	validate_draft -.-> generate_draft;
	validate_draft -.-> human_approval;
	human_approval -.-> send;
	human_approval -.-> retrieve_facts;
	human_approval -.-> close;
	send --> await_event;
	await_event --> classify_event;
	classify_event -.-> await_event;
	classify_event -.-> followup;
	classify_event -.-> conversation;
	classify_event -.-> verify_link;
	classify_event -.-> close;
	followup -.-> retrieve_facts;
	followup -.-> close;
	conversation -.-> await_event;
	conversation -.-> verify_link;
	conversation -.-> close;
	verify_link -.-> await_event;
	verify_link -.-> close;
	close --> __end__;
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

Fourteen nodes. Three of them pause the graph with `interrupt()` and wait for something outside it:

| Gate | Waits for |
| --- | --- |
| `human_approval` | a person to approve, revise or drop the draft |
| `await_event` | a reply, a timeout or a publication |
| `conversation` | what happened on a thread a person now owns |

Every cycle is bounded: revisions, follow-ups and validation retries each have a cap, and the out-of-office loop needs a fresh outside event each time round, so nothing can spin on its own.

## Design decisions

### Nothing is ever sent

There is no SMTP in the system. Approving a draft writes a file marked NOT SENT, and a person sends it. Mail access is read-only, so that guarantee is enforced by Google as well as by the code. A daily job turns overdue targets into follow-up drafts waiting for approval, and a test asserts it never sends, because that is the property the unattended job rests on.

### Once someone replies, the thread belongs to a person

The agent stops drafting and only keeps state: the stage, the deadline, what was agreed. It does not write in the founder's voice to someone who has already answered.

### The model only sees facts it may cite, and has to cite them

Everything the system may say about the business comes from one grounding file of about a hundred atomic facts. Each fact sits in a tier that says how it may be used: confirmed by a third party, stated on the website, stated by the owner, held back until an outside event happens (an interview being published), or forbidden (wrong prices, unsupported claims, banned phrases).

Retrieval hands the generator only the facts it may use. The generator has to return every factual sentence together with the id of the fact behind it.

### A validator that rejects its own generator

The validator checks each cited id against what was actually offered, how much of the claim the cited fact covers, the policy rules, known-wrong prices and the names of coaches who have left. Objective errors send the draft back to the generator, a bounded number of times. Judgement calls, such as a paraphrase or a long body, go to the approval gate as warnings a person can accept in one click.

Romanian and Dutch drafts share almost no words with English facts, so a word-overlap check can't work there. For those, one batched cross-language entailment call checks every claim in the draft. If that call can't run, the gate says attribution is unverified instead of staying quiet.

### Fix it in retrieval, not in the prompt

Early drafts quoted the school's own prices, because a price is the easiest claim to support. To an editor that reads as a request for free advertising. Telling the model not to do it would be the wrong layer. The generator can only use what retrieval hands it, so prices are no longer handed to it, and the approval gate says what was held back and why.

### Wrong facts are loaded on purpose

A retriever that only knows true things can't catch a draft that repeats an old price. So the known-wrong facts are loaded too and passed to the validator on a separate channel.

### Policy is data, checked before any work

Some decisions were already made and paid for once: domains never to contact, outlets reachable only through someone already known, subjects that never appear in copy, and claims that wait on an outside event. A screening node blocks on these before any research runs, and every draft is checked against them. They are judgements about real third parties and about private life, so they live in a local file outside version control, and the tests run on an invented copy.

### Offline returns "unknown", never a guess

With no network, lookups report unknown and the target goes back into the queue instead of being closed. With no model key, drafting falls back to a template with explicit gaps instead of invented claims. The graph, the gates and the validator still run, and the whole test suite runs with no credentials.

### Rules first, model second

Reply classification runs keyword rules first. They are free, deterministic and right on most replies. A model is called only when the rules say "unclear".

### The checkpointer is the source of truth, but it can't be queried

Checkpoints are opaque snapshots per thread, so they can't answer "which targets are due this week". A flat projection answers that, and it can be rebuilt from the checkpoints at any time.

### Every audit entry names what wrote it

Each entry records the front end (command line, app or scheduler) and the process id. It was added after eight targets were redrafted in one session and the trail could say what happened, but not what had done it.

## Reading an outlet before pitching it

The most expensive mistake is spending weeks on an outlet whose editorial never mentions businesses by link. A small crawler reads a handful of recent articles, respects robots.txt and waits between requests. It counts a link only if it sits inside an article paragraph and points at something that looks like a business. Its first run counted citations of Reuters and The Times as a linking habit, which is why newsrooms are now classified out, and everything discarded stays in the report with its reason.

The crawler does not overrule the person. Where the research notes and the crawl disagree, the notes stand and the target is flagged. On routes where any link would come from a directory listing or a member profile, an article crawl is not evidence either way, so it doesn't move the verdict.

## Finding new outlets: lexical for facts, vector for discovery

Retrieval is lexical for the grounding facts and vector-based for discovery, on purpose. The facts are about a hundred short statements where a bad match becomes a false claim to a journalist, so a plain scan that stays explainable is the right tool. Discovery searches hundreds of outlet descriptions in three languages, where the question is similarity and a bad match only costs a candidate someone skips.

Discovery runs on PostgreSQL with pgvector and an HNSW index, using local `multilingual-e5-small` embeddings, so it needs no paid vector service and the no-credentials guarantee holds. Measured on this model and this language mix:

| Compared with "adult swimming lessons" | cosine |
| --- | --- |
| "zwemles voor volwassenen in Amsterdam" (Dutch) | 0.866 |
| "lectii de inot pentru adulti in Amsterdam" (Romanian) | 0.837 |
| "tractor parts wholesale catalogue" (unrelated) | 0.759 |

Matching across languages works: an English query finds Romanian outlets that share none of its words. But an unrelated text still scores 0.759, so a fixed cut-off like "above 0.8" would mean nothing. The system ranks and never thresholds.

The index embeds only how an outlet describes itself: title, meta description, homepage and about page. Research notes used to be mixed in for the tracked outlets, so similarity partly measured which rows happened to have notes. Nothing in the output looked wrong, which is what made it worth fixing.

New candidates come from the crawler's leftovers. The newsroom links it throws away are publications that the campaign's own outlets cite, which is a better list than any guess.

## Not built yet

- Recommending "outlets like the ones that said yes" needs outlets that said yes. Until there are some, it says so instead of averaging nothing.
- There is no offline retrieval evaluation (recall at k on a labelled query set) yet.

## In numbers

- About 10,000 lines of Python and 180 tests: 174 run with no credentials, 6 need Postgres.
- 14 nodes, 3 human gates, a 17-process demo.
- Python, LangGraph with SQLite checkpoints (Postgres optional), Claude API with structured output, PostgreSQL with pgvector, sentence-transformers, BeautifulSoup, read-only Gmail API, Streamlit, Typer.

Built by [Vlad Paturca](https://www.linkedin.com/in/vladpaturca), with Claude Code as a pair programmer.
