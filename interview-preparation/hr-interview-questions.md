# HR / Behavioral Interview Questions (Database Roles)

> Use the **STAR** method: **S**ituation, **T**ask, **A**ction, **R**esult. Keep answers concrete and outcome-focused.

## Common HR Questions

1. **Tell me about yourself.**
   A 60–90s pitch: who you are professionally, key skills (SQL, schema design, optimization), a highlight achievement, and what you're looking for next.

2. **Why do you want this role / company?**
   Tie your database skills to their product/scale; show you researched their stack.

3. **What are your strengths?**
   Pick 2–3 relevant ones (e.g., query optimization, debugging production issues, clear communication) with a quick example each.

4. **What is your biggest weakness?**
   A genuine one + concrete steps you're taking to improve (avoid clichés).

5. **Where do you see yourself in 5 years?**
   Show growth ambition aligned with the role (e.g., senior/DBA/architect path).

## Behavioral (STAR) Prompts

6. **Describe a time you fixed a major performance problem.**
   *Example:* "Our checkout API hit 3s p99 (S/T). I profiled with EXPLAIN ANALYZE, found a missing composite index causing full scans, added it and removed `SELECT *` (A). Latency dropped to 40ms and DB CPU fell 60% (R)."

7. **Tell me about a time you made a mistake with data.**
   Show ownership: what happened, how you contained it (backups/transactions), what you fixed, and the safeguard you added (e.g., always run UPDATE in a transaction after a SELECT preview).

8. **Describe a difficult technical decision and how you made it.**
   E.g., choosing SQL vs NoSQL or whether to shard — explain the trade-offs you weighed and the outcome.

9. **How do you handle disagreement with a teammate on design?**
   Listen, use data/benchmarks, propose a small experiment, and align on shared goals (correctness, performance, maintainability).

10. **Tell me about a time you had to learn something quickly.**
    Pick a tech you ramped on (e.g., PostgreSQL partitioning) and how you applied it under deadline.

11. **How do you prioritize when everything is urgent?**
    Impact vs effort, user/business impact, and communication with stakeholders.

12. **Describe handling a production incident.**
    Calm triage, mitigate first (failover/cache), root-cause later, postmortem with action items.

## Questions to Ask the Interviewer

- What does the data/database stack look like, and what scale?
- What are the biggest data challenges the team faces?
- How are schema migrations and on-call handled?
- What does success look like in the first 90 days?
- How does the team approach testing and code review for SQL/migrations?

## Tips

- ✅ Quantify results (latency, %, cost, scale).
- ✅ Be honest about what you don't know, then show how you'd find out.
- ✅ Keep STAR answers ~2 minutes.
- ✅ Show curiosity and a bias toward measuring before optimizing.
