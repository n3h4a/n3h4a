<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Terminal: Neha Karamchandani, 3rd-year IT undergrad who builds backends and data pipelines. Looking for data engineering, backend and SWE roles and internships.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nehakaramchandani/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8%2BPC9zdmc%2B&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="https://drive.google.com/file/d/1hrcGe6VEofoWcna1qBslu7yrozCAJ2bC/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-FF8FAB?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume"></a>
  <a href="https://medium.com/@nehakaramchandanii"><img src="https://img.shields.io/badge/Medium-14121F?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://leetcode.com/u/n3haaaaaaaaaaa/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=14121F" alt="LeetCode"></a>
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=nehakaramchandani2005@gmail.com"><img src="https://img.shields.io/badge/Email-7EE8C7?style=for-the-badge&logo=gmail&logoColor=14121F" alt="Email"></a>
</p>

## hi, i'm neha 👋

I'm a 3rd-year IT undergrad, graduating in 2028. I pick projects that force me into the parts tutorials skip: data that has to stay private, inputs that arrive messy, work too slow for a web request, and an AI that will sometimes be wrong.

So far that's meant a medical-records app that reads lab reports without ever interpreting them, an exam scheduler that plans a whole university's exams in under 200 ms, a data pipeline that tests its own numbers, a tool that catches fake used-car listings before buyers see them, and a scanner that finds what would fail Salesforce's AppExchange security review. I've also started contributing to open source, beginning with Databricks' migration toolkit. Every project comes with its decision records, its bug log, and a way to re-measure each claim it makes.

Off the clock I'm reading, [writing on Medium](https://medium.com/@nehakaramchandanii), or coding with music on loop. That's probably why one of my projects turned into a study of what makes a hit song last.

**Looking for:** data engineering, backend and software engineering roles and internships.

---

## 🧪 things i've built

<a href="https://github.com/n3h4a/medfold"><img src="assets/medfold-lab-report.svg" width="100%" alt="Medfold lab report: 479 tests passing, 93–97% coverage, p95 under 12 ms, 25/25 routes held, 11 ADRs"></a>

**[Medfold](https://github.com/n3h4a/medfold)** turns a folder of paper medical reports into a private record you can search and take to any doctor. Uploads go through a Postgres job queue (`FOR UPDATE SKIP LOCKED`), OCR, and then an LLM whose output schema has no field for advice. The "above range" flag is plain arithmetic in Java. A test also attacks every API route as a second user to make sure nobody can read someone else's records.
<br><sub>Java 21 · Spring Boot 4 · FastAPI · Tesseract · Claude API · PostgreSQL 16 · React 19 · Docker · <a href="https://github.com/n3h4a/medfold/blob/main/docs/05-testing/bug-log.md">bug log</a> · <a href="https://github.com/n3h4a/medfold/tree/main/docs/03-design/adr">ADRs</a></sub>

<br>

<a href="https://github.com/n3h4a/ExamGrid"><img src="assets/examgrid-hall-ticket.svg" width="100%" alt="ExamGrid hall ticket: 6,500 students and 65,000 enrolments scheduled in 181 ms"></a>

**[ExamGrid](https://github.com/n3h4a/ExamGrid)** figures out when every exam happens, where every student sits and who invigilates each room. Then it publishes the hall tickets. Under the hood: graph colouring, simulated annealing, min-cost max-flow and a seating constraint solver, all hand-written in plain Java. It runs behind an async API with live progress (SSE). On result day, finding your seat takes one Redis `GET`.
<br><sub>Java 21 · Spring Boot 4 · PostgreSQL · Redis · Flyway · Testcontainers · JMH · jqwik · <a href="https://github.com/n3h4a/ExamGrid/blob/main/docs/benchmarks/README.md">benchmarks</a> · <a href="https://github.com/n3h4a/ExamGrid/tree/main/docs/adr">ADRs</a></sub>

<br>

<a href="https://github.com/n3h4a/spotify-powerbi-dashboard"><img src="assets/charts-now-playing.svg" width="100%" alt="Now playing: What Makes a Global Top 50 Hit Last? ROC-AUC 0.91"></a>

**[What Makes a Global Top 50 Hit Last?](https://github.com/n3h4a/spotify-powerbi-dashboard)** takes 18 months of daily charts through a bronze → silver → gold pipeline into a star schema. It answers nine business questions with significance tests, and its model predicts a song's chart life from the first week. A leakage test rebuilds the warehouse with future days added to prove that no feature peeks ahead. There's a [**live dashboard**](https://n3h4a.github.io/spotify-powerbi-dashboard/) too.
<br><sub>Python · DuckDB · SQL · scikit-learn · statsmodels · Power BI (TMDL, 40 DAX measures) · GitHub Actions</sub>

<br>

<a href="https://github.com/n3h4a/nostro-recon"><img src="assets/nostro-recon-statement.svg" width="100%" alt="Nostro Recon reconciliation slip: statement minus ledger equals the open breaks, 0.00 unexplained; 100% precision on 183,608 held-out matches; 20,000 payments in 0.7 seconds"></a>

**[Nostro Recon](https://github.com/n3h4a/nostro-recon)** reconciles a correspondent bank's statement (ISO 20022 camt.053 or SWIFT MT940) against the bank's own ledger. It matches entries in five passes, from exact references down to typo'd references, deducted bank charges and bulk settlements. Whatever is left becomes a break with an owner, an age and a next step. Then it proves the open breaks account for the whole difference, to the cent. I scored it against generated days with known answers and kept the final seeds untouched until the end: **100%** precision and recall on 405,928 held-out entries, and a 20,000-payment day in 0.7 s. It runs as an end-of-day CLI and as a [**live dashboard**](https://n3h4a.github.io/nostro-recon/) in the browser.
<br><sub>Java 21 · zero runtime dependencies · ISO 20022 · SWIFT MT940 · TeaVM · GitHub Actions · <a href="https://github.com/n3h4a/nostro-recon/blob/main/docs/EVALUATION.md">evaluation</a> · <a href="https://github.com/n3h4a/nostro-recon/blob/main/docs/DOMAIN.md">reconciliation explained</a></sub>

<br>

<a href="https://github.com/n3h4a/java-upgrade-radar"><img src="assets/java-upgrade-radar-plan.svg" width="100%" alt="Java Upgrade Radar upgrade plan for Apache Fineract: Java 17, Boot 2.7, Boot 3 and Java 21 phases, 34-79 person-days; 97.3% precision and 96.4% recall against four held-out real migrations"></a>

**[Java Upgrade Radar](https://github.com/n3h4a/java-upgrade-radar)** reads a Java / Spring codebase and says what breaks on the way to Java 17/21 and Spring Boot 3, how long that will take, and in what order to do it: phase by phase, libraries before the services that use them. It covers `javax` to `jakarta`, Spring Security 6, Hibernate 6, removed Boot properties, third-party libraries with no Boot 3 line, removed JDK APIs, Dockerfiles and CI. To check it, I ran it on nine open-source projects just before their real Boot 3 migrations and compared its list with the files they actually changed: **97.3%** precision and **96.4%** recall on the four I held out. Try it on a real project or your own in the [**live demo**](https://n3h4a.github.io/java-upgrade-radar/); the analyser runs in the browser, so no code is uploaded.
<br><sub>Java 21 · zero runtime dependencies · Maven & Gradle · OpenRewrite recipes · SARIF · TeaVM · GitHub Actions · <a href="https://github.com/n3h4a/java-upgrade-radar/blob/main/docs/EVALUATION.md">evaluation</a> · <a href="https://github.com/n3h4a/java-upgrade-radar/blob/main/docs/RULES.md">rules</a></sub>

<br>

<a href="https://n3h4a.github.io/listing-trust-score/"><img src="assets/trust-score-certificate.svg" width="100%" alt="Listing inspection certificate: trained on 4,340 CarDekho listings, 15.2% median price error, R² 0.895, 65 tests; a clean listing scores 100, a phantom listing 0"></a>

**[Listing Trust Score](https://github.com/n3h4a/listing-trust-score)** gives every used-car listing a score out of 100 the moment it's posted, and says why. It checks the asking price against a fair-price model trained on 4,340 real CarDekho listings, whether the odometer fits the car's age, whether another dealer already lists the same registration, and whether the RC is there. Across the dataset, Trustmark dealers' listings were flagged **0%** of the time, against **6.1%** for individual sellers. Try it in the [**live demo**](https://n3h4a.github.io/listing-trust-score/): the browser version runs the same model as the Java service, and a build check fails if the two ever price a car differently.
<br><sub>Java 21 · Spring Boot 3.5 · PostgreSQL · Flyway · Apache Commons Math · Testcontainers · GitHub Pages · <a href="https://github.com/n3h4a/listing-trust-score#the-fair-price-model">model card</a></sub>

<br>

<a href="https://github.com/n3h4a/appexchange-preflight"><img src="assets/preflight-boarding-pass.svg" width="100%" alt="AppExchange Preflight boarding pass: 11 checks, tested on 350,298 lines of Apex, 54 of 54 sampled findings correct, NPSP scanned in under a second"></a>

**[AppExchange Preflight](https://github.com/n3h4a/appexchange-preflight)** finds the Apex code that fails Salesforce's AppExchange security review, before you submit. It catches SOQL injection by following user input from method parameters into dynamic queries. It also catches classes that ignore sharing, code that skips the user's permissions, secrets in code, and queries or DML inside loops, and explains each fix in plain words. It runs as a CLI, as a GitHub Action that annotates pull requests through SARIF, and in a [**live demo**](https://n3h4a.github.io/appexchange-preflight/): the same Java code compiled to JavaScript with TeaVM, checked byte-for-byte against the JVM build. I tested it on 350,000 lines of open-source Apex, including NPSP, then fixed the 11 false-alarm patterns that showed up. 54 of 54 sampled findings are now correct.
<br><sub>Java 21 · zero runtime dependencies · TeaVM · SARIF · GitHub Actions · <a href="https://github.com/n3h4a/appexchange-preflight/blob/main/docs/EVALUATION.md">evaluation</a> · <a href="https://github.com/n3h4a/appexchange-preflight/blob/main/docs/DESIGN.md">design decisions</a></sub>

---

## 🔧 open source

**[databrickslabs/lakebridge#2713](https://github.com/databrickslabs/lakebridge/pull/2713)**: a fix for Databricks' migration toolkit (Lakebridge). When it checked that a migrated table matched its Azure Synapse or SQL Server source, it cast text keys to `NVARCHAR` with no length, which T-SQL reads as 30 characters. Every longer value was cut off and reported as a mismatch, even when the data had migrated correctly. The fix gives these types an explicit length that still works on Synapse columnstore tables, with tests that reproduce the bug. *Open, under review.*

### 💿 b-sides

<p align="center">
  <a href="https://github.com/n3h4a/sql-data-warehouse-project"><img src="assets/warehouse-podium.svg" width="49%" alt="SQL data warehouse: bronze, silver and gold layers drawn as a medal podium"></a>
</p>

**[SQL Data Warehouse](https://github.com/n3h4a/sql-data-warehouse-project)**: ERP and CRM data moves bronze → silver → gold into a star schema in SQL Server, with ETL procedures, quality checks and 13 analytics reports.

**[LeetCode Practice](https://github.com/n3h4a/leetcode-practice)**: a fresh start on DSA in Java. Each solution is grouped by pattern and opens with my own note on the key idea, its complexity and what tripped me up.

---

## 🧰 toolbox

| | |
|---|---|
| **backend** | <img src="https://skillicons.dev/icons?i=java,spring,py,fastapi" height="36" alt="Java, Spring, Python, FastAPI"> &nbsp; REST · JWT + RBAC · Flyway · OpenAPI · SSE |
| **data** | <img src="https://skillicons.dev/icons?i=postgres,redis" height="36" alt="PostgreSQL, Redis"> &nbsp; DuckDB · SQL Server · Parquet · star schemas · medallion layers |
| **analytics & ml** | pandas · scikit-learn · statsmodels · SciPy · Power BI (DAX, TMDL) |
| **ai** | Claude API · Tesseract OCR · schema-constrained extraction |
| **frontend** | <img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind" height="36" alt="React, TypeScript, Vite, Tailwind"> |
| **testing** | JUnit · Testcontainers · jqwik · JMH · pytest · Vitest |
| **shipping** | <img src="https://skillicons.dev/icons?i=docker,githubactions,nginx" height="36" alt="Docker, GitHub Actions, nginx"> |

---

## 🎧 my year on github, wrapped

<p align="center">
  <img src="https://raw.githubusercontent.com/n3h4a/n3h4a/output/wrapped.svg" width="100%" alt="Wrapped: contributions, streaks, top languages and most-committed repos over the last 12 months">
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/n3h4a/n3h4a/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/n3h4a/n3h4a/output/snake-light.svg" width="100%" alt="A snake eating my contribution graph">
  </picture>
</p>

---

<details>
<summary><b>🐛 bug diaries</b></summary>
<br>

- **Every test passed and every document failed.** Java's HTTP client sent an HTTP/2 upgrade header, and the Python service rejected every upload. The test doubles didn't care. Now CI boots the whole Docker stack on every push.
- **A bug you'd never see in a demo.** With two backend instances running, one could "rescue" a job the other was still working on. A row lock and an ownership check fixed it.
- **I once quoted a coverage number measured on the wrong machine.** That's why Medfold has a script that re-checks every number in its README.
- **Thirty characters.** In T-SQL, `CAST(x AS NVARCHAR)` quietly means `NVARCHAR(30)`. That one default made Databricks' migration checker report correct Synapse data as mismatched. [My first open-source PR](https://github.com/databrickslabs/lakebridge/pull/2713) fixes it.
- **Unrelated, but SQL found it:** on 21 Apr 2024, Taylor Swift held **30 of the 50** spots on the Global Top 50.

</details>

<br>

<p align="center">
  <sub><code>neha@n3h4a:~$ exit</code></sub><br>
  <sub>Every number on this page is measured in the repo it links to. The README itself isn't unit-tested… yet.</sub><br><br>
  <a href="https://www.linkedin.com/in/nehakaramchandani/">LinkedIn</a> ·
  <a href="https://drive.google.com/file/d/1hrcGe6VEofoWcna1qBslu7yrozCAJ2bC/view?usp=sharing">Resume</a> ·
  <a href="https://medium.com/@nehakaramchandanii">Medium</a><br>
  <sub>class of 2028 · open to data, backend &amp; SWE roles</sub>
</p>
