## Doug Watson

Lead Software engineer. I write software for CaseReader, the legal AI startup. My background is Go and C on Linux; these days it is mostly TypeScript, postscript, with Rust on the side, working with AI coding agents.

I run the agent like a fast mid-level dev with production access. I provide it a written rulebook, the agent can only act through shell scripts I wrote that enforce the rules, and code ships through the same test-then-production gates a team would use. Every time it gets something wrong, the incident goes into the rulebook, so the same mistake is harder to make twice. I decide what gets built, review the changes, and closely control every schema change and production deploy.

### What the green squares are

Almost all of my activity in the last year is in two private repositories:

- **[CaseReader Pro](https://casereader.pro)** reads a law firm's correspondence and documents for each matter, tracks deadlines and positions, and drafts replies with their sources checked. It is also a connector in Claude's Connectors Directory, so a lawyer can work on a matter from inside Claude.
- **[CaseReader](https://casereader.ai)** turns a law student's syllabus, slides and lecture recordings into case briefs, outlines and quizzes. It is on the web and the [App Store](https://apps.apple.com/us/app/case-reader-law-school-ai/id6757643966). Students at 40 law schools, including Stanford, NYU and the University of Texas, have imported their courses into CaseReader from Canvas, Brightspace or Blackboard. It has been through Google’s CASA Tier 2 security self-assessment.

Both run on Supabase (Postgres with row-level security and pgvector, about 160 Deno edge functions) and Cloudflare, with a React frontend. I write direct Claude Code for most of the writing and review every change.

### Public work

- [http2amqp](https://github.com/dougwatson/http2amqp): a high-throughput HTTP to RabbitMQ gateway in Go, and [http2amqp-rust](https://github.com/dougwatson/http2amqp-rust), the same gateway in Rust.
- [goRunner](https://github.com/adt-automation/goRunner): a load-testing and task automation tool in Go that I wrote at ADT, open-sourced under ADT's account.
- [paillier](https://github.com/dougwatson/paillier): homomorphic encryption in Go.
- [gige](https://github.com/dougwatson/gige): a pure Go implementation of part of the GigE Vision camera protocol.
- [GoCoder](https://gocoder.io): write and run Go in the browser, offline. A Go interpreter that I compiled to WebAssembly on a patched Go toolchain. [Try it](https://gocoder.io/app/); source at [gocoderio](https://github.com/gocoderio).

