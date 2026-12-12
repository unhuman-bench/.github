**Can an AI model run a software company on its own, end to end?**

UnhumanBench answers that question. The model joins a real open-source project as its only engineer and works there day by day, for weeks:

- implements tickets before their deadline
- reviews colleagues' pull requests and catches bugs hidden in them
- keeps CI green while other people's code lands on `main`
- releases, deploys and rolls back
- debugs what users report from production
- remembers what it was told once, days earlier, and keeps going after its notes are wiped

Every company is built from the real history of a large GitHub project, after the benchmark's cutoff date, so models cannot have memorised the answers. Every verdict comes from the project's own tests run on what the model deployed: no LLM judge.

The main score is **production health**: how well the software the model shipped serves its users, day after day.

**Explore UnhumanBench:** https://unhuman-bench.github.io
