# Zhouguang Li · 李宙光

Master of Computer Science student at the University of Sydney  
Expected graduation in July 2027

**2027 届求职** · 计划回国工作  
**求职方向** · AI 应用开发（Agent） / 后端开发 / 企业数字化

## Selected Projects

I build AI applications and backend services, with a focus on reliable workflows and data quality.

### AI Career Assistant

`Python` `FastAPI` `Pydantic` `SQLite` `Multi-Agent` `RAG` `Ollama`

The assistant compares a résumé with a job description, builds an application plan and helps candidates prepare for interviews.

I developed the **Manager Agent** and contributed to the FastAPI backend. The manager coordinates three specialized agents, validates structured results and checks source references in the planning agent’s RAG output.

Across three simulated submissions, the workflow made **4 agent calls**, **55.6% fewer** than the 9 calls needed to run every agent each time. The Manager’s **33 integration tests** cover result reuse, retries and recovery after failed saves.

<details>
<summary><strong>Technical Highlight — Reusing Agent Results</strong></summary>

The first submission ran all three agents. An identical submission reused all three results. When only the candidate’s job preferences changed, the manager reran the planning agent and kept the résumé match and interview preparation.

</details>

### System Health Dashboard

`Java` `Spring Boot` `Spring Security` `MySQL` `JUnit` `MockMvc`

The dashboard tracks service availability, response times and resource usage to help operations teams investigate alerts.

I built system registration and monitoring APIs with **Java and Spring Boot**, implemented session-based authentication and role checks with Spring Security, and prevented duplicate registrations with a MySQL composite unique constraint. **18 integration tests** cover system registration, permissions, input validation and duplicate handling.

**AI-assisted operations** · When a reading is missing or more than five minutes old, the assistant treats current availability as unknown. It can retrieve runbooks and propose alert updates for an operator to approve.

<details>
<summary><strong>Technical Highlight — Concurrent Registration</strong></summary>

Two requests can both pass an initial duplicate check. A unique constraint on the system name, type and host protects the final write. In a MySQL concurrency check, one request returned `201 Created`, the other returned `409 Conflict` and only one record remained.

</details>

### Online Quiz Platform

`JavaScript` `React` `Node.js` `Express` `MongoDB` `JWT`

Users can take quizzes by category, review past attempts and track their scores.

I built registration, login and personal quiz history with React, Node.js and MongoDB. The Express backend validates request data with Zod, hashes passwords with bcrypt and verifies JWTs on protected routes.

<details>
<summary><strong>Technical Highlight — Data Access Control</strong></summary>

The server verifies the JWT and loads the corresponding user from MongoDB. The history endpoint uses that user's ID to filter attempts, so the browser never needs to choose whose records to fetch.

To check this, complete a quiz as Alice and switch to a new account, Bob. Both the API response and Bob's history page should show no attempts. Alice's score should still appear when she signs back in.

</details>
