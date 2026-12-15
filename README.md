# Andreja Matović

I am a third-year Software Engineering student at the Faculty of Computing (RAF) in Belgrade. I am interested in software reliability, automated testing, software security and AI systems, and I like work where a rule is written down, enforced in code and then tested.

Portfolio and case studies: [andrejamatovic.tech](https://andrejamatovic.tech)

## Selected work

**University Exam and Assessment Platform** (Java 21, Spring Boot, JPA, MySQL, JWT)
Backend for programming colloquia: task download inside a time window, ZIP submission, grading with line comments, result publishing. Built jointly with Jakov Nedeljković for the Software Development course. 519 automated tests pass on H2, including a test where eight concurrent submissions give exactly one 201 and seven 409 responses, enforced by a unique constraint with file cleanup on rollback. MySQL behaviour is not verified. The source is private for now.

**Outreach Pro** (TypeScript, TanStack Start, React, Supabase and PostgreSQL, Gemini)
A private internal tool that separates what was observed on a business's website from what is only assumed, and enforces that rule in TypeScript, on the server and in PostgreSQL (row-level security, constraint triggers, SECURITY DEFINER functions). Model output is checked against the evidence before a person sees it. Built with AI assistance. 393 unit tests, 143 database integration tests and 13 SQL test files pass at the verified commit. The repository is private; the design is described in the [case study](https://andrejamatovic.tech/work/outreach-pro).

**RAG retrieval evaluation** (Python, sentence-transformers, FAISS)
Coursework for Advanced Databases, written alone: fixed-size versus paragraph chunking over 30 Serbian Wikipedia articles, with an exact FAISS index. A later 41-question offline evaluation, prepared with AI assistance, includes questions the corpus cannot answer and reports confidence intervals. The two chunkings are not distinguishable on that set, a similarity threshold does not reliably separate unanswerable questions, and answer generation was not evaluated. [Repository](https://github.com/MatovicA/rag-retrieval-evaluation)

**Interactive portfolio** (Next.js, React, Three.js, React Three Fiber)
Case studies told through one WebGL scene, with a complete static version for phones, reduced motion and browsers without WebGL. 76 tests pass. [andrejamatovic.tech](https://andrejamatovic.tech) | [source](https://github.com/MatovicA/portfolio-site)

Also live: [Digitalni unuk](https://www.digitalniunuk.app), a guide to phones and online services for older people, and [Studio Sajtova](https://studiosajtova.com), a web design service I founded.

## Skills

- Languages: Java, TypeScript, Python, SQL
- Backend: Spring Boot, Spring Security, JPA and Hibernate, PostgreSQL, Supabase
- Frontend: React, Next.js, TanStack Start, Tailwind CSS, Three.js
- Testing: JUnit, MockMvc, Vitest, SQL-level tests
- Tools: Git, Maven, Docker

## Contact

[studiosajtova@gmail.com](mailto:studiosajtova@gmail.com), [LinkedIn](https://www.linkedin.com/in/andrejamatovic), [Portfolio](https://andrejamatovic.tech)
