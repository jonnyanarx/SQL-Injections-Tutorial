# SQL Injection Tutorial: the boolean-blind false positive

An interactive, step-by-step lesson on SQL injection. It's built around a real case where a DAST scanner reported a critical boolean-based blind SQL injection that turned out to be a false positive. The case is anonymized: names and identifiers are changed.

The whole lesson is one HTML file with no dependencies. Open `index.html` in a browser to use it.

## What's inside

15 steps, from "what is a database query" to "how to prove the scanner wrong":

1. The case in plain words
2. How an app talks to a database
3. What SQL injection is
4. **Game 1: Injection lab.** A mini SQL Server database you attack in 4 missions: dump every row, break the query, leak the version through an error, read a hidden table with UNION. Each mission has a hint and a "Show me the answer" button.
5. How protection works, with a **protection lab**: replay the attacks against parameterized queries and see why escaping quotes is a weak fix
6. How a scanner finds SQLi (boolean, error, UNION, stacked, time-based)
7. Boolean-blind detection in depth
8. What the scanner did in this case
9. The evidence
10. **Game 2: Detective and scanner simulator.** Tell a real SQL backend apart from a fuzzy search engine, and see why a naive boolean check gets fooled.
11. Why the scanner was fooled
12. A reusable checklist for triaging SQLi findings
13. Quiz
14. **Bonus: advanced lab (optional).** Stacked queries that change the database, and a time-based blind attack
15. Glossary

## Note

The database and the search engine in the games are small simulations written in JavaScript, built for teaching. They don't connect to anything. Use the techniques only on systems you're authorized to test.
