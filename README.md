# Andreja Matović

Third-year Software Engineering student at the Faculty of Computing (RAF) in Belgrade, working on software reliability, backend development, AI systems, automated testing and cybersecurity. I like work where a rule is written down, enforced in code and then tested.

Portfolio and case studies: [andrejamatovic.tech](https://andrejamatovic.tech)

## Selected Projects

### RAG Retrieval Evaluation

A retrieval pipeline over 30 Serbian Wikipedia articles that compares fixed-size chunking with paragraph chunking. Written alone as coursework for Advanced Databases. The 3-question coursework evaluation was later extended with a 41-question offline evaluation, prepared with AI assistance, that includes questions the corpus cannot answer.

- **Stack:** Python, Sentence Transformers (multilingual-e5-small), FAISS
- **Results:** the relevant passage was in the top 5 for 94% of questions with fixed-size chunks and 97% with paragraph chunks (Hit@5 0.94 and 0.97, MRR 0.81 and 0.82)
- **Limits:** the confidence intervals overlap, so no difference between the two chunkings is established. Similarity scores do not reliably separate unanswerable questions from answerable ones, and multi-passage questions are only half covered. Answer generation was not evaluated.
- **Links:** [repository](https://github.com/MatovicA/rag-retrieval-evaluation)

### University Exam and Assessment Platform

Backend for programming colloquia: task download inside a time window, ZIP submission, grading with line comments and result publishing. Built jointly with Jakov Nedeljković for the Software Development course.

- **Stack:** Java 21, Spring Boot, JPA, MySQL, JWT
- **Evidence:** 519 automated tests pass on H2. One of them sends eight concurrent submissions and expects exactly one 201 and seven 409 responses. A unique constraint decides the race, uploaded files are cleaned up on rollback, and grading uses pessimistic locking.
- **Limits:** tests run on H2 only, so MySQL behaviour is not verified.
- **Source:** private for now

### Outreach Pro

An internal tool that separates what was observed on a business's website from what is only assumed, and enforces that rule in TypeScript, on the server and in PostgreSQL. Model output is validated against the evidence before a person sees it. Built with AI assistance.

- **Stack:** TypeScript, React, TanStack Start, Supabase, PostgreSQL, Gemini
- **Evidence:** at the verified commit, 393 unit tests, 143 database integration tests and 13 SQL test files pass. The database layer uses row-level security, constraint triggers and SECURITY DEFINER functions.
- **Source:** private
- **Links:** [technical case study](https://andrejamatovic.tech/work/outreach-pro)

### Interactive Portfolio

Case studies told through one interactive WebGL scene, with a complete static version for phones, reduced motion and browsers without WebGL.

- **Stack:** Next.js, React, TypeScript, Three.js, React Three Fiber
- **Evidence:** 76 automated tests pass. Responsive layout with a static fallback.
- **Links:** [live site](https://andrejamatovic.tech), [source](https://github.com/MatovicA/portfolio-site)

## Additional Projects

- [Digitalni unuk](https://www.digitalniunuk.app): a guide to phones and online services for older people.
- [Studio Sajtova](https://studiosajtova.com): a web design service I founded.

## Technical Skills

| Area | Technologies |
| --- | --- |
| Programming languages | Java, TypeScript, JavaScript, Python, C, SQL |
| Backend | Spring Boot, Spring Security, JPA and Hibernate, JWT |
| Frontend | React, Next.js, TanStack Start, Tailwind CSS, Three.js, React Three Fiber |
| Databases | MySQL, PostgreSQL, Supabase |
| Testing | JUnit, MockMvc, Vitest, SQL-level tests |
| Developer tools | Git, GitHub, Maven, Docker |

## Contact

- [LinkedIn](https://www.linkedin.com/in/andrejamatovic)
- [Portfolio](https://andrejamatovic.tech)
- [studiosajtova@gmail.com](mailto:studiosajtova@gmail.com)
