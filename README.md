# DevilletAi
Build the first runnable MVP of DeVillet AI in this empty repository.

Goal:
Create a private, multi-project AI workspace that can later support engineering, mining, marine, business, legal, and research projects.

Use:
- Python 3.12
- FastAPI
- OpenAI Agents SDK
- PostgreSQL-ready data layer
- Simple server-rendered responsive web interface for the first version
- Dockerfile
- pyproject.toml
- .env.example
- README.md
- health endpoint at /health

Version 0.1 must include:
1. Dashboard
2. Create and list projects
3. Open an individual project
4. Project-specific AI chat
5. Store conversation history
6. Basic project notes and decision log
7. Clean database models that can later use PostgreSQL
8. Local SQLite fallback for development
9. Secure environment-variable handling
10. Basic automated tests

Do not add Gmail, Claude, Grok, authentication, payments, or document vector search yet. Keep the MVP small, secure, testable, and deployable on DigitalOcean App Platform.

Make `uv run python main.py` start the web service.
When PORT is present, bind to 0.0.0.0 using that port.
Create a /health readiness endpoint.

Run the tests and fix errors. Then commit the files to a new branch and prepare a pull request with a clear summary.
