# Zhouguang Li · 李宙光

Master of Computer Science student at the University of Sydney  
Expected graduation in July 2027

**2027 届求职** · 计划回国工作  
**求职方向** · 后端开发 / AI 应用开发（Agent） / 企业数字化与产品运营

## Selected Projects

My projects cover AI applications, backend APIs and access control.

### AI Operations Assistant

**RAG for shift handoffs** · My prototype uses BM25 to find relevant runbooks the operator can access. An optional local Ollama model drafts shift notes with citations from the retrieved excerpts and monitoring data.

**AI Agent for alert investigation** · In the full application, the agent selects tools to query metrics, review alert history and search runbooks. Operators approve proposed changes before they take effect.

<details>
<summary><strong>Technical Highlight — From Alert to Operator Review</strong></summary>

When memory usage reaches 94% against a 90% threshold, the runbook suggests comparing heap usage before and after the last release. A single reading cannot establish a memory leak.

The operator reviews the evidence before acknowledging the alert. Retrying the same confirmation returns the original receipt. Fresh measurements are needed to verify recovery.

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
