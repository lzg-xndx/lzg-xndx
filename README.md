# Zhouguang Li · 李宙光

Master of Computer Science student at the University of Sydney  
Expected graduation in July 2027

**2027 届求职** · 计划回国工作  
**求职方向** · 后端开发 / AI 应用开发（Agent） / 企业数字化与产品运营

## Selected Projects

Across these team projects, I worked on backend APIs, authentication and AI agent orchestration.

### System Health Dashboard

The dashboard helps operations teams track service health and identify outdated monitoring data.

I built service registration APIs in Java with Spring Boot and implemented session-based login with Spring Security. I used JUnit and MockMvc to verify that logging out invalidates the session.

<details>
<summary><strong>Technical Highlight — Concurrent Registration</strong></summary>

When two operators register the same service at once, both requests can pass the initial duplicate check. I added a MySQL unique constraint on the combination of service name, type and host to prevent a second record from being created.

In the team's concurrency test, one request returned `201 Created` and the other returned `409 Conflict`. Only one record remained in the test database.

</details>

### AI Career Assistant

The assistant compares a résumé with a job description and helps applicants prepare for interviews.

I developed the Manager Agent in Python and helped build the backend APIs with FastAPI. The manager checks prerequisites, coordinates specialist agents and tracks each task through completion.

<details>
<summary><strong>Technical Highlight — Failure Recovery</strong></summary>

A save can succeed even if the manager never receives confirmation. Before calling the agent again, the manager checks for a saved result and reuses it if available.

An integration test simulates a lost confirmation after a successful SQLite write. It checks that the task completes with a single call to the simulated interview agent.

</details>

### Online Quiz Platform

Users can take quizzes by category, review past attempts and track their scores.

I built registration, login and personal quiz history with React, Node.js and MongoDB. The Express backend validates request data with Zod, hashes passwords with bcrypt and verifies JWTs on protected routes.

<details>
<summary><strong>Technical Highlight — Data Access Control</strong></summary>

The server verifies the JWT and loads the corresponding user from MongoDB. The history endpoint uses that user's ID to filter attempts, so the browser never needs to choose whose records to fetch.

To check this, complete a quiz as Alice and switch to a new account, Bob. Both the API response and Bob's history page should show no attempts. Alice's score should still appear when she signs back in.

</details>
