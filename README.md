# Hasnat Ahmed

**Software Engineer · FinTech & BI Systems · Lahore, Pakistan**

**[hasnat-ahmed.vercel.app](https://hasnat-ahmed.vercel.app)** · my portfolio site

Recent work: five [agent projects](#agent-projects), each built around an invented client problem.

I build the reporting, data pipelines and backend services behind payment systems: SQL that stays fast on large financial datasets, ETL and batch jobs for time-sensitive data, and Java and Python services around them.

- Software Engineer at **i2c Inc.**, working on fintech reporting and analytics, ETL and batch scheduling, and Java Spring Boot services.
- Analytics engineering on the side: real-time data pipelines in Python and MongoDB.
- BS Computer Science, University of Engineering and Technology (UET), Lahore.

## Agent projects

Five projects on putting an AI agent to work where a mistake costs something: writes that need approval, citations that get checked, queries that are governed, a coding agent held to an approved spec. Each repo is built around an invented client.

All data is synthetic and every company here is invented. The hosted demos replay recorded model decisions and call no model. Tools and rules run live, and the specgate-dev site runs its gate live on recorded Claude Code runs. Where a project has a Messages API driver, it was only tested against a fake server, never the live API.

### [faultline-rca](https://github.com/hasnaat93/faultline-rca) · [live demo](https://faultline-rca.vercel.app)

An incident investigator for an invented online grocer.

- **Two agents:** one plans and queries evidence, and a second, in a fresh context, tries to knock down its draft.
- **Checked evidence:** a deterministic checker confirms that each cited evidence id exists, was seen in the run and contains the quoted text. A claim presented as confirmed or likely loses that label, or is removed, when too few of its citations hold.
- **Read-only:** the evidence tools run over MCP and cannot change anything. A next step that needs action is marked as needing human approval.

No baseline was measured and none is claimed. The prompt-injection scan misses paraphrased and non-English attacks, and the repo says so.

### [plainquery-bi](https://github.com/hasnaat93/plainquery-bi) · [live demo](https://plainquery-bi.vercel.app)

Natural-language analytics over a synthetic parcel-locker dataset.

- **Governed metrics:** metrics are defined in YAML, and ambiguous words such as "active lockers" trigger a question instead of a guess.
- **Guarded SQL:** compiled queries pass a sqlglot guard (one SELECT, allow-listed tables, columns and functions, a row limit) and run on read-only DuckDB.
- **Bound numbers:** an answer is accepted only if each number in it is tied to a result cell or to a figure the server computes from cells.

Read-only, with no accounts. The gold set is small.

### [specgate-dev](https://github.com/hasnaat93/specgate-dev) · [live demo](https://specgate-dev.vercel.app)

A Claude Code plugin that holds a coding agent to a human-approved spec, with the rules in hooks and not in prompts. It has no MCP server and no Messages API driver.

- **Spec first:** a ticket becomes a spec with open questions and acceptance criteria. Approval is bound to the hash of the text, and tests are written before code.
- **Hooks:** a hook sees every tool call and denies writes to source and tests before approval, edits to protected files, git writes and any shell command outside a few exact shapes. If it hits an error while it runs, it denies.
- **Traceability:** tests are tagged to criteria, and a matrix links each requirement to its criteria and tests, with likely source files listed beside it. The site runs the same gate in the browser.

It is not a sandbox, because a test the agent writes still runs on the host. The stakeholder answers and the approval in the recordings were scripted. I ran it by hand only on Windows; CI also runs the Node tests on Ubuntu.

### [citebase-kb](https://github.com/hasnaat93/citebase-kb) · [live demo](https://citebase-kb.vercel.app)

Permission-aware search over an invented company's PDF, Word, Markdown and text documents, with checked citations.

- **Permissions:** each role is served from an index built only from the documents it may see. The role is fixed outside the model, and no tool accepts one.
- **Retrieval:** a hand-written BM25 compared against vector methods, with the method chosen by a stated rule.
- **Citations:** an answer sentence is kept only if its quote is in a passage the run retrieved and the role may see. The rest are dropped.

The role switch is a demo, not a login, and the citation checker is lexical, so it misses some altered claims, such as a negation or a swapped noun.

### [signoff-ops](https://github.com/hasnaat93/signoff-ops) · [live demo](https://signoff-ops.vercel.app)

An agent drafts a bug triage for an invented freight carrier, and the host decides what it may write.

- **Gated writes:** each write the policy allows stops at an approval slip that shows the exact arguments. The approval is bound to a hash of them, so changing one argument voids it.
- **No doubled effects:** the host derives idempotency keys, so a repeated write returns the stored record. Every step goes into a hash-chained journal.
- **Policy:** a policy file sorts each tool into read or write, and a tool that is not listed is denied. The three services are MCP servers.

The services are simulated and there is one approver role, no accounts.

## Featured projects

### [PayFlow Lab](https://github.com/hasnaat93/payflow-lab)

A simulated card payment operations platform: authorization, capture and refunds, fee assessment, a double-entry ledger, settlement batching, reconciliation and SQL reporting.

- **Backend:** Java 21, Spring Boot, PostgreSQL, Flyway. A payment state machine, idempotent money-moving requests, integer-only money arithmetic.
- **Database:** an append-only ledger whose balance is enforced by PostgreSQL triggers and constraints; settlement that cannot pay a transaction twice, even under concurrent runs.
- **Reporting:** reports written as plain SQL with CTEs and window functions over reporting views, exportable to CSV.
- **Frontend:** React and TypeScript operations dashboard.
- **Tests:** unit and integration tests running against a real PostgreSQL.

It is an educational simulator with synthetic data only. It is not a payment gateway.

### [Riskstream](https://github.com/hasnaat93/riskstream)

Real-time payment risk monitoring on Kafka Streams: the streaming project in the set.

- **Event time:** four stateful rules judged on the time on each payment, looking at windows on both sides of it, so a burst is caught even when its payments arrive out of order.
- **Reliability:** exactly-once processing with state rebuilt from changelog topics. CI runs it against a real Kafka broker, kills it, restarts it, and checks that no alert was written twice.
- **Measured:** a labelled simulator scores every run: 159 of 160 injected incidents caught, but also 64% of the alerts fell on honest payments, so the rules are not tuned. It also exposed a state design that did not scale, which was replaced.

Built on simulated payments. The rules are explainable thresholds, not a fraud model.

### [FinSight Analytics](https://github.com/hasnaat93/finsight-analytics) · [live report preview](https://hasnaat93.github.io/finsight-analytics/)

An end-to-end BI platform for a payment processor, from raw files to report.

- **ETL:** a Python and SQL pipeline with rule-based validation, a quarantine for rejected rows, and source-to-target reconciliation on every load. Incremental and idempotent.
- **Warehouse:** a PostgreSQL star schema with 8 dimensions (type 2 merchant history) and 5 facts, including settlements reconciled against what the warehouse expects.
- **Semantic model:** a Power BI project in TMDL with 50 documented DAX measures, a time-intelligence calculation group, hierarchies and row-level security.
- **SQL:** window functions, CTEs, `GROUPING SETS`, cohort retention, and measured index and materialized view effects.

Built on synthetic data. The web preview is live; the Power BI report pages are specified but not yet built.

### [PayFlow Warehouse](https://github.com/hasnaat93/payflow-warehouse) · [live dashboard](https://hasnaat93.github.io/payflow-warehouse/)

A daily batch ELT pipeline that loads payment data into a dimensional warehouse and serves BI-ready marts.

- **Modeling:** star schema with an accumulating snapshot fact and a type 2 slowly changing merchant dimension.
- **Pipeline:** raw, staging, warehouse and mart layers in plain SQL, orchestrated in Python as a task graph. Loads are idempotent and handle duplicates, late-arriving records and replays.
- **Data quality:** bad rows are quarantined with a reason code, every delivered row is accounted for, and 22 checks gate each load. A failed check rolls the whole day back.
- **BI:** mart views with CTEs and window functions, exported to Parquet and CSV, plus a static dashboard published by CI.

Built on synthetic data from a seeded simulator.

### [Nightshift](https://github.com/hasnaat93/nightshift)

A batch job scheduler built on PostgreSQL, with any number of nodes safely sharing one queue.

- **Scheduling:** time-zone-aware cron, misfire policies, and job dependencies that run a chain in order.
- **Reliability:** retries with exponential backoff, per-attempt timeouts, leases with a reaper for dead workers, and fenced updates so a stalled worker cannot overwrite newer results.
- **Concurrency:** queue claiming with `FOR UPDATE SKIP LOCKED`, unique indexes and advisory locks. SQL is written by hand, without an ORM.
- **Tests:** concurrency tests with real threads on a real PostgreSQL, including a killed worker and simultaneous upstream completions.

The bundled jobs only simulate work.

## What I work with

| | |
|---|---|
| **AI engineering** | Agent loops with tool use, MCP servers and clients, Claude Code hooks, skills and headless runs, approval gates, citation checking, evals, replayable recordings |
| **Backend** | Java, Spring Boot, REST APIs, Python, C#, .NET |
| **Databases** | PostgreSQL, MySQL, Greenplum, Informix, MongoDB |
| **Data engineering** | SQL optimization, ETL/ELT, data warehousing, data modeling, batch scheduling |
| **BI & analytics** | Power BI, Tableau, Metabase, enterprise reporting |
| **Tools** | Git, Docker, AWS |

## Contact

[Portfolio](https://hasnat-ahmed.vercel.app) · [LinkedIn](https://linkedin.com/in/hasnaat93) · hasnaat93@gmail.com
